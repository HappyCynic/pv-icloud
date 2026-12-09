## MODIFIED Requirements

### Requirement: Per-account full-text index
Each account SHALL have its own SQLite FTS5 index at `<data dir>/<account id>/mail.sqlite3`.
For every indexed message it SHALL store the folder, UIDVALIDITY, UID, Message-ID, In-Reply-To,
the References and In-Reply-To ids, the date, decoded From, To and Cc, subject, a snippet of at
most 300 characters, whether it has attachments and its size, and SHALL index the subject, From,
To plus Cc, and the first 100,000 characters of the plain-text body for full-text search, with
diacritics removed by the tokenizer. Besides these rows the index SHALL hold only each folder's
recorded sync state (UIDVALIDITY, HIGHESTMODSEQ, UIDNEXT, message count, time of last sync), its
schema version and the `max_age_days` of the last complete sync pass.

#### Scenario: Index file location
- **WHEN** the server starts with account `alice` and data directory `data`
- **THEN** the index for `alice` is `data/alice/mail.sqlite3`

### Requirement: Backfill window
The sync worker SHALL index only messages that iCloud reports for `UID SEARCH SINCE` the window
start, which is today (UTC) minus `mail.max_age_days` (default 730). Messages that leave the
window SHALL be removed from the index the next time their folder changes. When the configured
`mail.max_age_days` differs from the one recorded after the last complete pass (or none is
recorded), the next pass SHALL search every in-scope folder, even one whose state is unchanged,
so that messages newly inside the window are indexed and messages outside it are removed. A pass
is complete when it synced every in-scope folder without a folder error and was not stopped;
only then SHALL the new `max_age_days` be recorded.

#### Scenario: Old mail is not indexed
- **WHEN** a folder holds one message from 800 days ago and one from 3 days ago, with the
  default window
- **THEN** only the message from 3 days ago is indexed

#### Scenario: Window widened
- **WHEN** an INBOX message from 800 days ago is outside the default window, INBOX does not
  change, and the server restarts with `max_age_days: 1000`
- **THEN** after the next pass the message from 800 days ago is indexed

#### Scenario: Window narrowed
- **WHEN** an INBOX message from 800 days ago was indexed with `max_age_days: 1000`, INBOX does
  not change, and the server restarts with the default window
- **THEN** after the next pass the message from 800 days ago is no longer indexed

#### Scenario: Folder fails during the window change
- **WHEN** `Work` fails during the first pass after the window changed
- **THEN** the next pass searches every folder again, and `Work`'s messages newly inside the
  window are indexed

### Requirement: Change detection with CONDSTORE
After login the worker SHALL send `ENABLE CONDSTORE` when the server advertises it. For each
folder it SHALL `EXAMINE` the folder and skip it, without further commands, when the server
reports `HIGHESTMODSEQ` and the folder's UIDVALIDITY, HIGHESTMODSEQ, UIDNEXT and message count
all equal the values recorded after the previous sync and the window has not changed
(see Backfill window). Otherwise it SHALL run one
`UID SEARCH SINCE <window start>`, remove from the index the UIDs the server no longer reports
(expunged, moved or aged out), fetch the UIDs only the server has, newest first, in batches of
50 with `BODY.PEEK[]` limited to the first 256 KiB of each message, index them, and record the
folder's new state.

#### Scenario: Unchanged folder
- **WHEN** nothing changed in any folder since the previous pass
- **THEN** the next pass sends no `UID SEARCH` and no `UID FETCH`

#### Scenario: New, deleted and moved mail
- **WHEN** after a pass one INBOX message is expunged, another is moved to `Work`, and a new one
  arrives in INBOX
- **THEN** after the next pass the index has the moved message under `Work`, the new message
  under INBOX, and no row for the expunged one
