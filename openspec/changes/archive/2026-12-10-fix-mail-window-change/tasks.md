# Tasks

## 1. Tests first

- [x] 1.1 In `tests/test_mail.py` (`TestSync`), add `test_raising_window_backfills`. Deliver
      INBOX messages 800 and 3 days old, sync with the default window, then build a new
      `Harness` with `max_age_days=1000` (via `make_config`) on the same data directory and
      sync again. Assert both are indexed and that the only `UID FETCH` fetched the
      800-day-old UID.
- [x] 1.2 Add `test_lowering_window_removes_old_mail`. Deliver messages 100 and 3 days old,
      sync, restart with `max_age_days=30` and sync. Assert only the recent one is indexed and
      no `UID FETCH` was sent.
- [x] 1.3 Add `test_aged_out_mail_removed_next_day`. Deliver a message exactly at the window
      start, sync, then advance the harness sync's `_today` by one day and sync. Assert one
      `UID SEARCH` per in-scope folder that holds mail (an empty folder needs no search) and
      that the message is gone. Then sync again on the same day and assert there is no
      `UID SEARCH`.
- [x] 1.4 Keep `test_unchanged_folders_skip_search` passing unchanged; it covers the same-day
      skip.
- [x] 1.5 Add `test_v2_index_searches_each_folder_once`. Sync, then simulate a v2 database by
      dropping the `window_start` column and setting `schema_version` to `2`. Reopen
      `MailIndex` and assert rows are kept and `schema_version` is `3`. Then sync and assert
      one `UID SEARCH` per folder that holds mail and no `UID FETCH`.
- [x] 1.6 Add `test_window_change_rechecks_folders_once` (from PR #67): after a window change
      the next pass searches the folders, and the pass after it sends no `UID SEARCH` or
      `UID FETCH`.
- [x] 1.7 Add `test_window_change_retried_after_folder_failure` (from PR #67): raise the
      window, make one folder fail during the next pass, and assert the other folder is
      backfilled; the failed folder keeps its old window start and is backfilled on the pass
      after it.
- [x] 1.8 If `conftest.make_config` cannot set `max_age_days` per account yet, extend it (the
      fixture already takes `max_age_days`). Confirm the new tests fail against the current
      code before implementing.

## 2. Index schema

- [x] 2.1 In `src/pv_icloud/mail/index.py`: add `window_start TEXT` to the `folders` table in
      `_SCHEMA` and set `SCHEMA_VERSION = 3`. In `__init__`, add the column with
      `ALTER TABLE` when `PRAGMA table_info(folders)` lacks it.
- [x] 2.2 Add `window_start: str | None` to `IndexedFolder`, select it in `folders()` and
      `folder()`, and add a required `window_start: dt.date` parameter to `upsert_folder()`,
      stored as an ISO date. Update existing test callers of `upsert_folder`, if any.

## 3. Sync

- [x] 3.1 In `src/pv_icloud/mail/sync.py` `sync_folder`, compute the window start once.
      Include `prev.window_start == window.isoformat()` in the skip condition, use the same
      value for `UID SEARCH SINCE`, and pass it to `upsert_folder`. Update the module
      docstring.
- [x] 3.2 Run `uv run pytest tests/test_mail.py` and confirm the tests from group 1 pass.

## 4. Docs and changelog

- [x] 4.1 `docs/design.md` Sync section, step 2: the skip also requires an unchanged window
      start, so each folder is searched once per UTC day and after a `max_age_days` change.
- [x] 4.2 `README.md` `mail.max_age_days` row: changing it takes effect on the next pass after
      restart (wider backfills, narrower removes).
- [x] 4.3 `CHANGELOG.md` `Unreleased` → `Fixed`: changing `mail.max_age_days` now backfills or
      trims the existing index on the next pass, and existing indexes are repaired on upgrade
      without deleting them (#66). Aged-out mail is removed within a day.

## 5. Final checks

- [x] 5.1 Run `uv run pytest`, `uv run ruff check .`, `uv run ruff format --check .` and
      `uv run mypy`; fix anything they report.
- [x] 5.2 Run `openspec validate --all --strict` and fix anything it reports.
