# Tasks

## 1. Tests

- [x] 1.1 In `tests/test_mail.py`, write failing tests: widening the window indexes older
  mail in an unchanged folder; narrowing it removes mail outside the window; after the
  window-change pass the next pass skips unchanged folders again; a folder that fails during
  the window-change pass is searched again on the next pass.

## 2. Fix

- [x] 2.1 `MailIndex.get_meta` / `set_meta` for `meta` rows.
- [x] 2.2 `MailSync.full_pass` compares `max_age_days` with the recorded window, passes
  `recheck` to `sync_folder` when they differ, and records the window after a complete pass.
- [x] 2.3 `CHANGELOG.md` line under `Unreleased`.

## 3. Final checks

- [x] 3.1 Run `uv run pytest`, `uv run ruff check .`, `uv run ruff format --check .` and
  `uv run mypy`.
- [ ] 3.2 Run `openspec validate --all --strict` (the CLI was not available when this change
  was written; the delta was applied to `openspec/specs/` by hand).
