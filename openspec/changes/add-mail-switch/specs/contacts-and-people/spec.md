## ADDED Requirements

### Requirement: find_person without mail
When mail is turned off for the account (`mail.enabled: false`), `find_person` SHALL answer
from contacts alone: every person SHALL have `mail` null, the result SHALL have
`mail_searched_since` null and `mail_scan_truncated` false, `is_me` SHALL come only from the
me-card, and `notes` SHALL include an entry saying mail is turned off for the account. When
contacts are also turned off, `find_person` SHALL return no people, with `notes` saying both
are turned off, and SHALL make no request to iCloud.

#### Scenario: Mail off
- **WHEN** an account has `mail.enabled: false`, contact Jane Doe exists, and a caller
  searches `jane`
- **THEN** Jane Doe is returned with `contact_id` and `mail` null, `mail_searched_since` is
  null, and `notes` says mail is turned off

#### Scenario: Mail and contacts off
- **WHEN** an account has `mail.enabled: false` and `contacts.enabled: false` and a caller
  searches `jane`
- **THEN** `people` is empty, `total` is 0, `notes` says mail and contacts are turned off, and
  no IMAP or CardDAV request is made
