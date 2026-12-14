## MODIFIED Requirements

### Requirement: Contacts switch
When `contacts.enabled` is `false` for an account, `contacts_search`, `contacts_get` and
`contacts_groups` SHALL NOT be listed to that account's tokens, and a call to any of them SHALL
get the same unknown-tool error as a call to a tool that does not exist, as the
`tool-conventions` requirement "Read tools of a turned-off source are hidden" says. The server
SHALL send no CardDAV request for that account.

#### Scenario: Contacts turned off
- **WHEN** an account sets `contacts.enabled: false`
- **THEN** its tokens' `tools/list` has no `contacts_search`, `contacts_get` or
  `contacts_groups`, and nothing is requested from iCloud Contacts, not even at startup

#### Scenario: Calling a contacts tool with contacts off
- **WHEN** a token of that account calls `contacts_search`
- **THEN** it gets the unknown-tool error naming `contacts_search`, and no CardDAV request is
  made

### Requirement: find_person without contacts
When contacts are turned off for the account, or iCloud Contacts is unavailable before the book
was ever loaded, `find_person` SHALL still answer from mail, with every match a mail-only person,
and add an entry to `notes` saying so. When it answers from a stale copy, `notes` SHALL include
the stale-copy note. A contact hidden by an excluded group SHALL appear only as a mail-only
person. When mail is turned off as well, `find_person` SHALL be hidden as the
`tool-conventions` requirement "Read tools of a turned-off source are hidden" says.

#### Scenario: Contacts off
- **WHEN** contacts are turned off and a caller searches `jane`
- **THEN** Jane appears as a mail-only person and `notes` says contacts are turned off

#### Scenario: Contacts down
- **WHEN** iCloud Contacts answers 503 before the book was loaded
- **THEN** mail matches are returned and `notes` says iCloud Contacts is unavailable

#### Scenario: Excluded group member
- **WHEN** `Dr. Strange` is in an excluded group and has sent mail
- **THEN** `find_person` returns that person with `contact_id` null and the mail statistics

## ADDED Requirements

### Requirement: find_person without mail
When mail is turned off for the account (`mail.enabled: false`) and contacts are on,
`find_person` SHALL answer from contacts alone: every person SHALL have `mail` null, the result
SHALL have `mail_searched_since` null and `mail_scan_truncated` false, `is_me` SHALL come only
from the me-card, `notes` SHALL include an entry saying mail is turned off for the account, and
no IMAP request SHALL be made.

#### Scenario: Mail off
- **WHEN** an account has `mail.enabled: false`, contact Jane Doe exists, and a caller
  searches `jane`
- **THEN** Jane Doe is returned with `contact_id` and `mail` null, `mail_searched_since` is
  null, `notes` says mail is turned off, and no IMAP connection is made

#### Scenario: Owner with mail off
- **WHEN** an account has `mail.enabled: false` and a caller searches the owner's name
- **THEN** the owner's card is returned last with `is_me` true
