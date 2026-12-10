# Proposal

## Why

Fixes #66. Changing `mail.max_age_days` has no effect on an existing index. `MailSync.sync_folder`
skips a folder when its UIDVALIDITY, HIGHESTMODSEQ, UIDNEXT and message count match the
recorded state, and that check ignores the backfill window. Raising the window therefore never
backfills older mail in folders that did not change in iCloud. Lowering it leaves mail outside
the new window indexed, and searchable, until its folder changes. Today the only workaround is
to delete the index and backfill everything again.

## What Changes

- The index records, for each folder, the window start (a UTC date) its last
  `UID SEARCH SINCE` used.
- A folder is skipped only when its CONDSTORE state is unchanged **and** its recorded window
  start equals the current window start. Otherwise the existing sync path runs: one
  `UID SEARCH SINCE <window start>`, removal of index-only UIDs, fetch of server-only UIDs.
  - Raising `max_age_days` backfills the older mail on the next pass after restart, newest
    first, without re-fetching mail that is already indexed.
  - Lowering `max_age_days` removes mail outside the new window on the next pass.
  - The window start also moves forward one day at each UTC midnight. As a result every
    folder is searched once a day (one `UID SEARCH`, no fetch unless something is new), and
    mail that ages out of the window is removed within a day. Before, it stayed until its
    folder changed.
- Index schema version 2 → 3: the `folders` table gains a `window_start` column. Folders
  recorded by version 2 have no window start, so each is searched once after the upgrade.
  This also fixes indexes that are already affected (for example, ones whose window was
  raised on v0.3.1), and the index does not need to be deleted.
- No new IMAP command. The sync still uses only `EXAMINE`, `UID SEARCH` and
  `UID FETCH … BODY.PEEK[]`. **The change stays read-only.**

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `mail-index-and-sync`: the per-folder sync state includes the window start. The backfill
  window requirement says how a change of window (from config or from the date) takes effect.
  The CONDSTORE skip condition includes the window start.

## Impact

- `src/pv_icloud/mail/sync.py`: skip condition; pass the window start to `upsert_folder`.
- `src/pv_icloud/mail/index.py`: `window_start` column, `IndexedFolder` field, schema
  version 3 migration (`ALTER TABLE folders ADD COLUMN`).
- `tests/test_mail.py`: new sync tests that raise and lower the window and move the date,
  plus a migration test.
- `docs/design.md` (Sync section), `README.md` (`mail.max_age_days` row) and `CHANGELOG.md`
  (Unreleased, Fixed).
- No new dependencies, IMAP commands, tools or config keys.
