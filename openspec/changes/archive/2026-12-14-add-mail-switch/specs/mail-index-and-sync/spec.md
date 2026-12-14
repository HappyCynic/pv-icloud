## ADDED Requirements

### Requirement: Mail switch
When `mail.enabled` is `false` for an account, the server SHALL create no mail sync worker, IMAP
connection pool, mail index or SMTP sender for it, and SHALL open no IMAP or SMTP connection
for it, not even at startup. It SHALL neither open, create nor delete
`<data dir>/<account id>/mail.sqlite3`; an index file already there SHALL be left as it is,
and is used again when mail is turned back on. Other `mail` settings of such an account SHALL
still be validated but have no effect.

#### Scenario: Account without iCloud Mail
- **WHEN** account `bob` sets `mail.enabled: false` and the server runs with sync workers on
- **THEN** no IMAP or SMTP connection is made for `bob`, no sync error is logged for it, and
  account `alice`, with mail on, syncs as before

#### Scenario: Existing index left alone
- **WHEN** `data/bob/mail.sqlite3` exists and account `bob` sets `mail.enabled: false`
- **THEN** after startup and shutdown the file still exists with the same contents

#### Scenario: No index created
- **WHEN** `data/bob` does not exist and account `bob` sets `mail.enabled: false`
- **THEN** after startup `data/bob/mail.sqlite3` does not exist
