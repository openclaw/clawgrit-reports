# Changelog

## Unreleased

- Wait seven days before Dependabot proposes routine GitHub Actions updates and group the CodeQL action pins.
- Skip the largest generated benchmark data files in the JavaScript/TypeScript CodeQL checkout while preserving scan coverage.
- Schedule full CodeQL scans daily while retaining same-repository PR scans, avoiding duplicate scans for generated report pushes.
- Update the GitHub App token action to v3.3.0 with refreshed dependencies.
- Keep ClawSweeper comment commands and ignored bot label events from canceling or replacing other dispatches (thanks @SebTardif).
- Limit ClawSweeper dispatch jobs to ten minutes so stalled requests cannot occupy a runner for up to six hours (thanks @SebTardif).
