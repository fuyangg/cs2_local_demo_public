# Development and release workflow

- Use `uv` and the committed `uv.lock`; default environment is `dev`.
- Make future changes on short-lived feature/fix branches. Run Python and browser tests, push the branch, and merge through a passing PR into `main`.
- The initial commit introducing this workflow may bootstrap it onto `main` after local Python/browser tests pass; subsequent work follows the PR flow.
- Never edit a prod worktree, copy dev caches into prod, or run `git pull main` in prod. Production runs a reviewed annotated release tag in detached HEAD.
- Never invent a user's content approval. Prepare a candidate and identify its exact SHA; `approve`, release-tag publication and prod upgrade require explicit user confirmation of that candidate, or the user's own manual release commands.
- Use `bash scripts/setup-dev.sh`, `bash scripts/run-dev.sh`, and `uv run --locked --group browser pytest -q`. Browser tests require the optional `browser` dependency group and Chromium.
- Do not commit demos, caches, `.venv`, local config, `.release` receipts or `.runtime` deployment records.
- Version any incompatible cache/schema change and preserve prior cache files so production rollback does not consume incompatible data.
- GitHub main protection is configured by `scripts/setup-github.sh`. If the API is unavailable, report that server-side protection was not applied; do not claim CI checks alone prevent direct pushes.

## OpenPhilosophy development memory

- At the end of a meaningful Codex Cloud task, prepare one JSON report summarizing evidence and lessons for local OpenPhilosophy. Use the same report for online submission and offline fallback.
- Use `schema_version: 1`, `repository: "github.com/fuyangg/cs2_local_demo_public"`, a stable `task_id` (for example `pr-7` or the Cloud task ID), the full lowercase 40-character `commit_sha` examined, and `pull_request` (the positive PR number in this repository, or `null`). Include `source` with `kind: "codex-cloud"` and `reference` (the task URL/ID or another traceable evidence locator).
- Include arrays of strings named `observations`, `decisions`, `failed_attempts`, `verification_results`, `lessons_learned`, and `openphilosophy_feedback`. Use empty arrays when a category has no evidence. Keep at least one substantive item. Each item is at most 4,000 characters, each array at most 20 items, and the file at most 256 KiB. Keep the task ID within 200 characters and source reference within 500. Summarize commands and results actually observed, and label skipped checks and evidence limitations explicitly.
- If the project-scoped `ophi_import_experience` tool is available, submit with `{"report": <report object>}` and retain the returned entry ID. On an unavailable tool or ambiguous failure, retain the same JSON for retry. Save it under ignored `reports/openphilosophy/` or include it in the task handoff as an artifact the local operator can save. The local importer reads a file explicitly supplied by the operator. A generated file alone does not confirm import.
- Keep reports out of commits, PR comments, and public build artifacts. Omit credentials, private logs/records, local paths containing private information, demos, and databases. The public PR should contain only the code or documentation changes for the task. Apply the existing test, branch, approval, and release rules above.
