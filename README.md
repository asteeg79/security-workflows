# security-workflows

Gemeinsame GitHub-Workflows des Security-Agenten für die Repos von asteeg79.
Das Repo ist öffentlich, damit auch öffentliche Repos die Workflows aufrufen können
(Workflows aus privaten Repos dürfen nur private Repos nutzen). Es enthält keine
Secrets und keine Funde; die liegen in SecCo.

## `pr-pruefung.yml`: Security-Review für PRs

gitleaks (Secrets in den Commits des PRs), Semgrep (nur neue Funde der Schwere ERROR)
und ein Claude-Review, das den PR kommentiert. Die Prüfanleitung liest es aus
`security/review-instructions.md` des aufrufenden Repos. PRs aus Forks werden nicht
geprüft, Renovate- und Dependabot-PRs nur von den Scannern.

Aufruf, mit festem Commit statt Branch:

```yaml
name: Security-Review (PR)
on:
  pull_request:
    paths-ignore:
      - "docs/**"
      - "**.md"
concurrency:
  group: security-pr-${{ github.event.pull_request.number }}
  cancel-in-progress: true
permissions:
  contents: read
jobs:
  review:
    if: github.event.pull_request.head.repo.full_name == github.repository
    uses: asteeg79/security-workflows/.github/workflows/pr-pruefung.yml@<commit> # main am <Datum>
    permissions:
      contents: read
      pull-requests: write
    with:
      ausschliessen: data,public
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

- `ausschliessen`: Ordner, die Semgrep und Claude auslassen, durch Kommas getrennt.
- `ANTHROPIC_API_KEY`: als Secret im aufrufenden Repo. Fehlt er, laufen nur die Scanner.

## `wochenscan.yml`: Security-Wochenscan

gitleaks über die ganze Historie, Semgrep über das ganze Repo und, wenn `live_url`
gesetzt ist, ZAP Baseline (passiv) gegen die Live-App. Das Ergebnis kommt als Issue
„Security-Wochenbericht“ (Label `security-report`) ins aufrufende Repo; der Bericht der
Vorwoche wird geschlossen. In einem PR läuft der Scan nur zur Probe und schreibt den
Bericht in die Job-Zusammenfassung.

```yaml
name: Security-Wochenscan
on:
  schedule:
    - cron: "7 5 * * 1"
  workflow_dispatch:
  pull_request:
    paths:
      - .github/workflows/security-weekly-scan.yml
concurrency:
  group: security-weekly
  cancel-in-progress: false
permissions:
  contents: read
jobs:
  scan:
    if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository
    uses: asteeg79/security-workflows/.github/workflows/wochenscan.yml@<commit> # main am <Datum>
    permissions:
      contents: read
      issues: write
    with:
      live_url: https://<projekt>-git-main-<team>.vercel.app
      ausschliessen: data,public
    secrets:
      VERCEL_AUTOMATION_BYPASS_SECRET: ${{ secrets.VERCEL_AUTOMATION_BYPASS_SECRET }}
```

- `live_url`: leer lässt ZAP weg. Antwortet die Startseite nicht mit 200, warnt der
  Bericht, dass ZAP vermutlich nur eine Sperr- oder Anmeldeseite gesehen hat.
- `ausschliessen`: Ordner, die Semgrep auslässt.
- `zap_regeln`: Regeldatei im Repo, Standard `.zap/rules.tsv` (fehlt sie, gelten keine).
- `VERCEL_AUTOMATION_BYPASS_SECRET`: nur für Adressen hinter Vercels Deployment-Schutz.

## Für alle Workflows

Eine Änderung hier wirkt erst, wenn ein Repo den neuen Commit einträgt.
Herkunft: der Pilot in flutlicht (Phase 2), `.github/workflows/security-pr-review.yml` und
`security-weekly-scan.yml`.
