# Spec Delta

## MODIFIED Requirements

### Requirement: Per-account full-text index
Each account SHALL have its own SQLite FTS5 index at `<data dir>/<account id>/mail.sqlite3`.
For every indexed message it SHALL store the folder, UIDVALIDITY, UID, Message-ID, In-Reply-To,
the References and In-Reply-To ids, the date, decoded From, To and Cc, subject, a snippet of at
most 300 characters, whether it has attachments and its size, and SHALL index the subject, From,
To plus Cc, and the first 100,000 characters of the plain-text body for full-text search, with
diacritics removed by the tokenizer. Besides these rows the index SHALL hold only each folder's
recorded sync state (UIDVALIDITY, HIGHESTMODSEQ, UIDNEXT, message count, the window start its
last search used, time of last sync) and its schema version.

#### Scenario: Index file location
- **WHEN** the server starts with account `alice` and data directory `data`
- **THEN** the index for `alice` is `data/alice/mail.sqlite3`

### Requirement: Backfill window
The sync worker SHALL index only messages that iCloud reports for `UID SEARCH SINCE` the window
start, which is today (UTC) minus `mail.max_age_days` (default 730). Whenever the window start
differs from the one a folder was last searched with (because `mail.max_age_days` changed or
the UTC date moved on), the next sync of that folder SHALL search it again. It SHALL index the
messages now inside the window that are missing from the index, without fetching messages that
are already indexed, and SHALL remove the messages now outside it. Changing
`mail.max_age_days` SHALL therefore take effect on the first pass after a restart, without
deleting the index. Messages that age out of the window SHALL be removed within one UTC day.

#### Scenario: Old mail is not indexed
- **WHEN** a folder holds one message from 800 days ago and one from 3 days ago, with the
  default window
- **THEN** only the message from 3 days ago is indexed

#### Scenario: Window raised
- **WHEN** an unchanged folder holds messages from 800 and 3 days ago, the index was built with
  the default window, and the server restarts with `mail.max_age_days: 1000`
- **THEN** after the next pass both messages are indexed, and only the 800-day-old one was
  fetched

#### Scenario: Window lowered
- **WHEN** an unchanged folder holds messages from 100 and 3 days ago, both indexed, and the
  server restarts with `mail.max_age_days: 30`
- **THEN** after the next pass only the message from 3 days ago is indexed, and nothing was
  fetched

#### Scenario: Mail ages out
- **WHEN** an unchanged folder holds a message whose INTERNALDATE is exactly at the window
  start, and the UTC date moves on by one day
- **THEN** the next pass searches the folder once and removes that message from the index

### Requirement: Change detection with CONDSTORE
After login the worker SHALL send `ENABLE CONDSTORE` when the server advertises it. For each
folder it SHALL `EXAMINE` the folder and skip it, without further commands, when the server
reports `HIGHESTMODSEQ`, the folder's UIDVALIDITY, HIGHESTMODSEQ, UIDNEXT and message count
all equal the values recorded after the previous sync, and the current window start equals
the recorded one. Otherwise it SHALL run one `UID SEARCH SINCE <window start>`, remove from the
index the UIDs the server no longer reports (expunged, moved or aged out), fetch the UIDs only
the server has, newest first, in batches of 50 with `BODY.PEEK[]` limited to the first 256 KiB
of each message, index them, and record the folder's new state and window start. A folder
recorded without a window start, as by an index from before the window start was recorded,
SHALL be searched on its next sync.

#### Scenario: Unchanged folder
- **WHEN** nothing changed in any folder and the window start is the same as in the previous
  pass
- **THEN** the next pass sends no `UID SEARCH` and no `UID FETCH`

#### Scenario: New, deleted and moved mail
- **WHEN** after a pass one INBOX message is expunged, another is moved to `Work`, and a new one
  arrives in INBOX
- **THEN** after the next pass the index has the moved message under `Work`, the new message
  under INBOX, and no row for the expunged one

#### Scenario: Index upgraded from schema version 2
- **WHEN** the server opens an index written by schema version 2, whose folders have no
  recorded window start
- **THEN** its message rows are kept, and the next pass sends one `UID SEARCH` for each
  folder that holds mail and fetches only the messages missing from the index
