# Design

## Context

`MailSync.sync_folder` (`src/pv_icloud/mail/sync.py`) skips a folder when the `EXAMINE`
state (UIDVALIDITY, HIGHESTMODSEQ, UIDNEXT, EXISTS) equals what `MailIndex.upsert_folder`
(`src/pv_icloud/mail/index.py`) recorded after the last sync. The backfill window
(`today − mail.max_age_days`) is only applied when a folder is actually searched, so the skip
check never sees a change to the window. Issue #66.

## Goals / Non-Goals

**Goals:**

- A changed `max_age_days` takes effect on the next pass, in both directions, without
  deleting the index.
- Indexes that are already affected are repaired by the upgrade alone.
- Unchanged folders still cost no `UID SEARCH` or `UID FETCH` on most passes.

**Non-Goals:**

- Re-fetching messages that are already indexed. A wider window only adds the missing ones.
- A new `state` value or progress report for a window backfill. The existing
  `indexed_messages` counter and `state: ok` stay as they are. See Open Questions.
- Changing how `mail_search` clamps `since` (`mail/service.py`). It already uses the current
  `max_age_days`.

## Decisions

### Record the window start, not `max_age_days`

Each folder row gains `window_start TEXT` (ISO date, UTC). `sync_folder` computes the window
start once and passes it to `upsert_folder` with the folder state. The skip condition becomes:

```
prev and st.highestmodseq is not None
and prev.highestmodseq == st.highestmodseq and prev.uidnext == st.uidnext
and prev.messages == st.messages
and prev.window_start == current window start
```

I chose the date over the configured day count because the date also changes on its own:
the window moves forward one day at each UTC midnight. When only the day count was compared,
aged-out mail stayed indexed until its folder changed, which is the same stale state the issue
describes for a lowered window. When the date is compared, a folder is searched at least once
per UTC day. That search is one `UID SEARCH` per folder, and nothing is fetched unless a
message is new. For a typical account (about 40 folders, measured in docs/design.md) that is
about 40 cheap commands a day, against 288 passes a day of `EXAMINE`s.

*Alternative: compare `max_age_days` only.* This fixes exactly what the issue reports and
leaves the daily aging behaviour as it is. I rejected it because it keeps the aging-out gap
and needs the same schema change.

*Alternative: delete aged-out rows locally by `date`.* I rejected it because the index `date`
is the `Date` header, while `SEARCH SINCE` uses INTERNALDATE. Messages whose two dates differ
would be deleted and fetched again in a loop.

### Partial backfill stays resumable

`upsert_folder` is called only after the whole fetch loop. If the worker stops during a large
backfill of a wider window, the folder keeps its old `window_start`, so the next pass searches
again and fetches only the UIDs that are still missing. That is the existing behaviour for a
first backfill, so nothing new is needed.

### Schema version 3 migration

`MailIndex.__init__` runs `ALTER TABLE folders ADD COLUMN window_start TEXT` when the column
is missing (checked with `PRAGMA table_info`, so a fresh database created from `_SCHEMA` with
the column is not altered twice). Then it records `schema_version = 3`. Existing rows get
`NULL`, which never equals a date, so every folder is searched once after the upgrade. No
message rows are touched.

`upsert_folder` gains a required `window_start: dt.date` parameter. Its only callers are
`sync_folder` and tests.

### Modules touched

- `src/pv_icloud/mail/sync.py`: skip condition, `window_start` passed to `upsert_folder`,
  module docstring.
- `src/pv_icloud/mail/index.py`: `_SCHEMA`, `SCHEMA_VERSION`, migration, `IndexedFolder`,
  `folders()`, `folder()`, `upsert_folder()`.

There are no new limits, paging, tools or config keys.

## Risks / Trade-offs

- [The first pass after the upgrade searches every folder] → it costs one `UID SEARCH` per
  folder, plus fetches only for mail that was wrongly missing.
- [Raising the window a lot (for example to 50 years) starts a long backfill on a pass that
  reports `state: ok`] → this is the same fetch path and batch size as the first backfill.
  Searches return older results as folders finish. The README and CHANGELOG say that raising
  the window backfills on the next pass.
- [Daily searches remove aged-out mail sooner than the current spec says] → this is a
  deliberate behaviour change and is written into the spec delta.
- [The UTC date changes during a pass] → folders synced after midnight record the new date
  and the rest are searched on the next pass. Nothing is missed or fetched twice.

## Open Questions

- Is the daily re-search acceptable? The alternative is to compare only `max_age_days`, which
  is the narrowest possible fix. The proposal assumes daily re-search.
- Should `state` report `backfilling` while a widened window is being filled? This proposal
  leaves it at `ok`.
