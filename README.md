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

Eine Änderung hier wirkt erst, wenn ein Repo den neuen Commit einträgt.
Herkunft: flutlicht `.github/workflows/security-pr-review.yml` (Pilot, Phase 2).
