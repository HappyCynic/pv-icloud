## MODIFIED Requirements

### Requirement: Configuration values are validated
The server SHALL reject, with an error naming the account and key, any of: `mail.max_age_days`,
`mail.max_connections`, `mail.attachments.prefetch_max_bytes`, `calendar.max_range_days` or
`calendar.max_search_days` that is not a positive integer; `mail.max_connections` below 2;
`calendar.subscriptions`, `contacts.enabled`, `mail.attachments.prefetch` or a
`mail.special_folders` value that is not `true` or `false`; a `mail.special_folders` key
other than `junk`, `deleted_messages` or `drafts`; a `mail.attachments` key other than
`prefetch` or `prefetch_max_bytes`; a `calendar.timezone` that is not a known
IANA zone; an `include` that is neither `"*"` nor a list of strings; an `exclude` or
`contacts.exclude_groups` that is not a list of strings. Defaults SHALL be: `max_age_days` 730,
`max_connections` 2, `attachments.prefetch` false, `attachments.prefetch_max_bytes` 26214400
(25 MiB), `max_range_days` 90, `max_search_days` 730, `subscriptions` true,
`timezone` unset, `contacts.enabled` true, `exclude_groups` empty, `include` `"*"`, `exclude`
empty.

#### Scenario: Unknown time zone
- **WHEN** `calendar.timezone` is `Mars/Olympus`
- **THEN** loading the config fails with an error mentioning an unknown time zone

#### Scenario: Too few IMAP connections
- **WHEN** `mail.max_connections` is 1
- **THEN** loading the config fails with an error saying it must be at least 2

#### Scenario: Unknown special folder key
- **WHEN** `mail.special_folders` contains the key `spam`
- **THEN** loading the config fails with an error naming the unknown key and the allowed keys

#### Scenario: Invalid prefetch settings
- **WHEN** `mail.attachments.prefetch` is `sometimes`, or `mail.attachments.prefetch_max_bytes` is 0
- **THEN** loading the config fails with an error naming the account and the key

#### Scenario: Prefetch from defaults
- **WHEN** `defaults.mail.attachments.prefetch` is `true` and an account sets only
  `mail.attachments.prefetch_max_bytes: 1048576`
- **THEN** that account prefetches attachments of at most 1 MiB
