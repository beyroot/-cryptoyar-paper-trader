# Security practices — -cryptoyar-paper-trader

This note describes defensive practices for this personal repository. Items under **In place** are based on what is observable in the tree or is a reasonable, standard practice already documented in the project. Items under **Planned** are not claimed as already implemented.

## In place

- This repository is currently a public stub (README only). There is no trading engine in the tree yet.
- Related implemented work in `beyroot/trader` is a browser-only paper terminal that cannot place live trades. Any future code here should stay on that side of the line unless a reviewed live-trading design is added deliberately.

## Planned (not yet true in this repository)

The following are intended commitments, not current facts, unless noted otherwise:

- Enable GitHub Dependabot (or equivalent) for dependency alerts and update pull requests
- Enable GitHub Secret Scanning and Push Protection where the plan allows
- Enable Private Vulnerability Reporting on the repository
- Add branch protection on the default branch (no force-push; reviews or status checks as the repo matures)
- Keep `SECURITY.md` current and replace `sbatoueii@gmail.com` with a monitored address
- Prefer least-privilege, environment-scoped tokens (deploy, bot, and cloud API keys) and rotate them if they are ever exposed

