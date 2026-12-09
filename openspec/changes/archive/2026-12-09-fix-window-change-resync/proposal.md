# Proposal

## Why

Raising `mail.max_age_days` (for example from 730 to 18250 days) and restarting the server
does not index any older mail. Each pass skips a folder whose UIDVALIDITY, HIGHESTMODSEQ,
UIDNEXT and message count match the recorded state, and that check ignores the window. A
folder that did not change in iCloud is therefore never searched with the new window start,
so mail that is now inside the window is never fetched. Lowering the window has the mirror
problem: mail now outside it stays in the index until its folder changes. The only workaround
was deleting the index and backfilling everything again.

## What Changes

- The index records the `max_age_days` of the last pass that synced every in-scope folder (a
  `meta` row, beside the schema version).
- When the configured `max_age_days` differs from the recorded one, the next pass searches
  every in-scope folder even if its state is unchanged, fetches mail newly inside the window
  and removes mail now outside it. The new value is recorded only once a pass completes with
  no folder errors and without being stopped, so a failed folder is searched again on the
  next pass.
- An index written by an earlier version has no recorded window, so its first pass after the
  upgrade searches every folder once. That repairs deployments that already widened the
  window.
- Same IMAP commands as before (`EXAMINE`, `UID SEARCH SINCE`, `UID FETCH` with `BODY.PEEK`);
  the read path stays read-only.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `mail-index-and-sync`: the index also stores the window of the last complete pass, a
  changed window rechecks every folder, and the unchanged-folder skip applies only when the
  window is unchanged.

## Impact

- `src/pv_icloud/mail/sync.py`, `src/pv_icloud/mail/index.py`; tests in `tests/test_mail.py`.
- One extra `UID SEARCH` per folder after a window change or the first start after upgrading.
