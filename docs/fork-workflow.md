# Fork workflow (sumeragisteam/Patchy)

This fork is developed by sumeragi with AI agents. Where this section
conflicts with upstream rules specific to Seth's checkout (push
permission, GitHub identity, the Windows opt-dev handoff), this section
wins. Other rules above still apply.

- **bots01 (Muse, implementation):** analyzes, implements on a
  `feature/<name>` branch, runs scoped tests, and opens a PR with a
  review-request block (request ID, target commit, requirements,
  scope). Self-review goes in only after bots02's result returns.
  Never pushes to `main` directly, never merges its own PR.
- **bots02 (second Muse, review):** connected to bots01 and
  GitHub. It reviews the target commit blind (requirements,
  diff and code only), builds/tests where it can, and reports
  blocking/optional findings with the scope it actually checked. It
  does not change code. No findings is not an approval.
- **bots03 (free Codex, cross-check):** for important PRs only, via file handoff
  on sumeragi's PC (`Documents/bots-review-request.md` / `bots-review-result.md`),
  started by sumeragi's signal. No security-evaluation wording in its
  request, or Codex refuses.
- **CI (GitHub Actions):** builds and tests the core on Linux
  (`.github/workflows/core-ci.yml`); a green run is the build evidence.
  bots01 may not claim a pass without it or an actual local run.
- **Known CI failure:** `floating_selection_fast_paths_match_reference`
  fails on unmodified upstream code (2026-12-21), so CI is red until
  fixed or excluded. Merging with red CI needs all of: build succeeded;
  failing tests exactly the documented known failures; sumeragi
  explicitly accepts merging with it. Chat acceptance plus the merge
  instruction substitutes for recording it in the PR body (the CI run
  link still goes in the PR's test section). Any other CI failure
  blocks merging.
- **sumeragi (owner):** final check, including real-device testing, and
  merge to `main`. That merge is the only approval step: bots01 proceeds
  autonomously through analysis, implementation, PR, review, CI and
  addressing findings, including high-risk changes. Actions with
  effects outside a reviewable PR (publishing a release, repository
  settings, deleting data or branches, spending money, contacting
  third parties) still need sumeragi's explicit go-ahead. No
  auto-merge until explicitly enabled in this fork.

### Code Review Rules

- Review the diff, not the PR description's claims.
- Prioritize: spec mismatches, regressions, security, PSD/PSB
  compatibility, data loss, missing tests for changed behavior.
- License checks: `LICENSE`, copyright notices, and
  `NOTICE-THIRD-PARTY.md` must be preserved; flag new dependencies and
  their licenses. An approved license change names what changed and
  who approved it in the PR.
- Mark each finding blocking or optional. Merge readiness: green CI
  (or red CI meeting the known-failure conditions), risk category,
  bots02 review, sumeragi's final check.
