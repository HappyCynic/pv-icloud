## MODIFIED Requirements

### Requirement: Per-account full-text index
Each account SHALL have its own SQLite FTS5 index at `<data dir>/<account id>/mail.sqlite3`.
For every indexed message it SHALL store the folder, UIDVALIDITY, UID, Message-ID, In-Reply-To,
the References and In-Reply-To ids, the date, decoded From, To and Cc, subject, a snippet of at
most 300 characters, whether it has attachments and its size, and whether its structure has
been recorded. It SHALL index the subject, From, To plus Cc, and the first 100,000 characters
of the plain-text body for full-text search, with diacritics removed by the tokenizer. For
each attachment of a message it SHALL store the attachment row described by the
`mail-attachments` capability. Besides these rows the index SHALL hold only each folder's
recorded sync state (UIDVALIDITY, HIGHESTMODSEQ, UIDNEXT, message count, the window start its
last search used, time of last sync) and its schema version.

#### Scenario: Index file location
- **WHEN** the server starts with account `alice` and data directory `data`
- **THEN** the index for `alice` is `data/alice/mail.sqlite3`

### Requirement: Change detection with CONDSTORE
After login the worker SHALL send `ENABLE CONDSTORE` when the server advertises it. For each
folder it SHALL `EXAMINE` the folder and skip it, without further commands, when the server
reports `HIGHESTMODSEQ`, the folder's UIDVALIDITY, HIGHESTMODSEQ, UIDNEXT and message count
all equal the values recorded after the previous sync, and the current window start equals
the recorded one. Otherwise it SHALL run one `UID SEARCH SINCE <window start>` and remove from
the index the UIDs the server no longer reports (expunged, moved or aged out). It SHALL fetch
the UIDs only the server has, newest first, in batches of 50, with `BODYSTRUCTURE` and with
`BODY.PEEK[]` limited to the first 256 KiB of each message, and index them with their
attachment rows. It SHALL fetch only `(UID BODYSTRUCTURE)`, in batches of 50, for indexed UIDs
whose structure is not yet recorded, and record their attachment rows. Then it SHALL record
the folder's new state and window start. A folder recorded without a window start, as by an
index from before the window start was recorded, SHALL be searched on its next sync.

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
  folder that holds mail, and fetches the full content only of the messages missing from the
  index

## ADDED Requirements

### Requirement: Attachment metadata from BODYSTRUCTURE
The index SHALL take a message's attachments, and its `has_attachments`, from its
`BODYSTRUCTURE`, not from the partly fetched content. A leaf part SHALL count as an attachment
when its disposition is `attachment`, or when it has a filename (from the disposition
`filename` or the Content-Type `name`, with RFC 2231 and RFC 2047 encodings decoded) and its
disposition is not `inline`. A `message/rfc822` part that counts as an attachment SHALL be one
attachment, and its inner parts SHALL NOT be listed separately. Attachments SHALL be numbered
from 1 in IMAP section order. A `BODYSTRUCTURE` that cannot be parsed SHALL be recorded as
having no attachments, so it is not fetched again on every pass.

#### Scenario: Attachment beyond the indexed bytes
- **WHEN** a 2 MiB message has a PDF attachment that starts after the first 256 KiB
- **THEN** after a sync the message has `has_attachments` true and one attachment row for the
  PDF

#### Scenario: Inline image is not an attachment
- **WHEN** an HTML message has an image part with disposition `inline` and a filename
- **THEN** it has no attachment rows and `has_attachments` is false

### Requirement: Index upgraded from schema version 3
When the server opens an index written by schema version 3, it SHALL keep every message row,
add attachment storage, mark every message's structure as not recorded, and clear every
folder's recorded window start. The next pass SHALL search each folder that holds mail once,
and SHALL fetch only `(UID BODYSTRUCTURE)` for the messages already indexed, never their
content again. A pass that stops part way SHALL continue the backfill on the next pass.

#### Scenario: Upgrade fetches structure only
- **WHEN** the server opens a version 3 index of two folders with three messages each
- **THEN** the next pass sends one `UID SEARCH` per folder and `UID FETCH` commands naming only
  `UID` and `BODYSTRUCTURE`, and afterwards every message has its attachment rows
