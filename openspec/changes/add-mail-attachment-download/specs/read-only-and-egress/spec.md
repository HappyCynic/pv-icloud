## MODIFIED Requirements

### Requirement: No tool changes iCloud data
No read tool (`mail_folders`, `mail_search`, `mail_get`, `mail_thread`,
`mail_attachment_download`, the calendar tools, the contacts tools and `find_person`) SHALL
send, move, delete or flag mail, create or change events, or create or change contacts, and no
code path SHALL do so on a read tool's behalf. Attachment downloads and prefetch SHALL write
only to the account's attachment store in the server's data directory, never to iCloud.
Only the mail write tools SHALL change mail, and only in the ways the `mail-write-tools`
capability allows. Only `mail_send` SHALL send mail, and nothing SHALL send mail on its own
(at startup, during sync or in the background). Only the calendar write tools SHALL create,
change or delete events, and only in the ways the `calendar-write-tools` capability allows;
nothing SHALL do so on its own. Only the contact write tools SHALL create, change or delete
contacts or change group membership, and only in the ways the `contacts-write-tools`
capability allows; nothing SHALL do so on its own (at startup, during a refresh or in the
background). No tool SHALL create, change or delete calendars, create, rename or delete
contact groups, set or clear any flag on an existing message other than the `\Deleted` step
of a guarded move, or remove a message from a folder without a confirmed copy elsewhere. The
only new messages a tool SHALL create are a draft saved in Drafts by `mail_draft` and the copy
of a sent message saved in Sent Messages by `mail_send`.

#### Scenario: Repeated reads leave mail untouched
- **WHEN** a caller runs `mail_search`, `mail_get`, `mail_thread` and
  `mail_attachment_download` a hundred times over unread messages
- **THEN** every message's flags, including `\Seen`, are exactly as before

#### Scenario: Prefetch leaves mail untouched
- **WHEN** an account with `mail.attachments.prefetch: true` syncs and prefetches every
  attachment of unread messages
- **THEN** every message's flags, including `\Seen`, are exactly as before

#### Scenario: Token without write access
- **WHEN** a token without `mail_write`, `calendar_write` or `contacts_write` uses every tool
  it can list
- **THEN** the IMAP server sees only the read commands and fetch items listed under
  "Read-only IMAP commands", no SMTP connection is opened, and iCloud sees only `PROPFIND`
  and `REPORT` DAV requests

#### Scenario: Drafting sends nothing
- **WHEN** a token with `draft` saves drafts, including replies
- **THEN** no SMTP connection is made and no existing message changes

#### Scenario: Startup and sync never send
- **WHEN** the server starts and syncs with tokens granted `send`
- **THEN** no SMTP connection is opened until a `mail_send` call

#### Scenario: Startup never writes events
- **WHEN** the server starts with tokens granted `calendar_write`
- **THEN** iCloud sees no `PUT` or `DELETE` until a calendar write tool call

#### Scenario: Startup and refresh never write contacts
- **WHEN** the server starts with tokens granted every contact write action and the address
  book is loaded and refreshed
- **THEN** the CardDAV host sees no `PUT` or `DELETE` until a contact write tool call

### Requirement: Read-only IMAP commands
Every IMAP connection used for reading (the sync worker, attachment prefetch and the read
tools) SHALL send only `CAPABILITY` (which `imaplib` sends on connect), `LOGIN`, `ENABLE`,
`LIST`, `STATUS`, `EXAMINE`, `UID SEARCH`, `UID FETCH`, `NOOP`, `IDLE` and `LOGOUT`. Folders
SHALL be opened for reading only with `EXAMINE`. A `UID FETCH` on such a connection SHALL name
only the items `UID`, `RFC822.SIZE`, `INTERNALDATE`, `BODYSTRUCTURE`, `BODY.PEEK[]` and
`BODY.PEEK[<section>]`, each `BODY.PEEK` with an optional `<offset.length>`. Message content
is therefore fetched only with `BODY.PEEK`, and read state never changes. A reading connection
MUST NOT fetch `BODY[`, `RFC822`, `RFC822.HEADER`, `RFC822.TEXT`, `BINARY[` or
`BINARY.PEEK[`. It MUST NOT send `SELECT`, `STORE`, `COPY`, `MOVE`, `EXPUNGE`, `APPEND` or any
other command that can change mail or read state. A connection that has been used for writing
SHALL never be used for reading.

#### Scenario: Commands seen by the server
- **WHEN** the sync worker, attachment prefetch and the read tools run against an IMAP server
- **THEN** the server sees no command outside the list above on those connections, every
  `UID` command is `SEARCH` or `FETCH`, and every `UID FETCH` names only the items above

#### Scenario: Attachment fetch
- **WHEN** a caller downloads the second attachment of message UID 7, stored as section `3`,
  of 1.5 MiB encoded
- **THEN** the server sees `UID FETCH 7 (BODY.PEEK[3]<0.1048576>)` and
  `UID FETCH 7 (BODY.PEEK[3]<1048576.1048576>)` after an `EXAMINE` of its folder, and the
  message's flags are unchanged
