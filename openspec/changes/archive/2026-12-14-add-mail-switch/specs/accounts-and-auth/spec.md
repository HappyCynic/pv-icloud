## MODIFIED Requirements

### Requirement: Configuration values are validated
The server SHALL reject, with an error naming the account and key, any of: `mail.max_age_days`,
`mail.max_connections`, `calendar.max_range_days` or `calendar.max_search_days` that is not a
positive integer; `mail.max_connections` below 2; `mail.enabled`, `calendar.subscriptions`,
`contacts.enabled` or a `mail.special_folders` value that is not `true` or `false`; a
`mail.special_folders` key other than `junk`, `deleted_messages` or `drafts`; a
`calendar.timezone` that is not a known IANA zone; an `include` that is neither `"*"` nor a
list of strings; an `exclude` or `contacts.exclude_groups` that is not a list of strings.
Defaults SHALL be: `mail.enabled` true, `max_age_days` 730, `max_connections` 2,
`max_range_days` 90, `max_search_days` 730, `subscriptions` true, `timezone` unset,
`contacts.enabled` true, `exclude_groups` empty, `include` `"*"`, `exclude` empty.

#### Scenario: Unknown time zone
- **WHEN** `calendar.timezone` is `Mars/Olympus`
- **THEN** loading the config fails with an error mentioning an unknown time zone

#### Scenario: Too few IMAP connections
- **WHEN** `mail.max_connections` is 1
- **THEN** loading the config fails with an error saying it must be at least 2

#### Scenario: Unknown special folder key
- **WHEN** `mail.special_folders` contains the key `spam`
- **THEN** loading the config fails with an error naming the unknown key and the allowed keys

#### Scenario: Mail switch not a boolean
- **WHEN** an account sets `mail.enabled: "no"`
- **THEN** loading the config fails with an error naming the account and `mail.enabled`

#### Scenario: Mail switch from defaults
- **WHEN** `defaults.mail.enabled` is `false` and an account sets `mail.enabled: true`
- **THEN** that account has mail on and every account without its own value has mail off

### Requirement: Health endpoint
`GET /healthz` SHALL be served without authentication and SHALL return `{"status": "ok"}` with
HTTP 200, or `{"status": "degraded"}` with HTTP 503 when sync workers are running, at least one
account has `mail.enabled` true, and no such account's mail sync is in state `starting`,
`backfilling` or `ok`. Accounts with `mail.enabled: false` SHALL not count towards the status.
When the request carries a valid bearer token, the body SHALL also contain `account` with that
token's account `id` and, when the account has mail on, its `mail_sync` status and its
`indexed` message count, or, when it has mail off, `"mail": "off"` and neither `mail_sync` nor
`indexed`. It SHALL NOT contain anything about other accounts. An invalid token SHALL get the
same minimal answer as no token, not a 401.

#### Scenario: Unauthenticated health check
- **WHEN** `/healthz` is called without a token, or with an unknown token
- **THEN** the body is exactly `{"status": "ok"}` (while some account's sync is healthy)

#### Scenario: Health detail for the caller's own account
- **WHEN** `/healthz` is called with a valid token for account `alice`
- **THEN** the body contains `account.id` `alice`, `mail_sync` and `indexed`, and nothing about
  any other account

#### Scenario: Every account's sync failing
- **WHEN** sync workers are running and every account's mail sync is in state `error`
- **THEN** `/healthz` answers HTTP 503 with `{"status": "degraded"}`

#### Scenario: Health detail for an account with mail off
- **WHEN** account `bob` has `mail.enabled: false` and `/healthz` is called with one of its
  tokens
- **THEN** the answer is HTTP 200 with `account.id` `bob` and `account.mail` `off`, and has no
  `mail_sync` or `indexed`

#### Scenario: Mail off does not degrade health
- **WHEN** sync workers are running, account `alice` has mail on and syncing `ok`, and account
  `bob` has `mail.enabled: false`
- **THEN** `/healthz` answers HTTP 200 with `{"status": "ok"}`

#### Scenario: No account has mail
- **WHEN** sync workers are running and every account has `mail.enabled: false`
- **THEN** `/healthz` answers HTTP 200 with `{"status": "ok"}`

## ADDED Requirements

### Requirement: Mail write grants need mail
A token with a non-empty `mail_write` on an account with `mail.enabled: false` SHALL stop
startup with an error naming the account, the token label, `mail_write` and `mail.enabled`.

#### Scenario: Grant on an account with mail off
- **WHEN** `PV_ICLOUD_MAIL_WRITE` is `enabled`, an account sets `mail.enabled: false` and one
  of its tokens has `mail_write: [archive]`
- **THEN** loading the config fails with an error naming the account, the token, `mail_write`
  and `mail.enabled`

#### Scenario: Mail off without grants
- **WHEN** an account sets `mail.enabled: false` and none of its tokens has `mail_write`
- **THEN** the config loads
