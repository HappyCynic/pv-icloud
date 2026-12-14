# Proposal

## Why

Implements #70. Some Apple IDs (typically ones whose Apple ID is a non-Apple email address)
never turned on iCloud Mail, so they have no mailbox. CalDAV and CardDAV accept their
app-specific password, but the IMAP login fails with `[AUTHENTICATIONFAILED]`. Every account
gets a mail sync worker today, and it logs in before folder scope is applied, so there is no
way to turn mail off: the account logs a sync error about four times an hour forever, its
`/healthz` detail shows `mail_sync` in state `error`, and its tokens see mail tools that
cannot work. Contacts already have `contacts.enabled: false` for the equivalent case.

On review of the first draft the maintainer decided (issue #70) that a turned-off source
should hide its tools rather than list tools that only fail, for contacts as well as mail,
and that `find_person` should be hidden when both sources are off.

## What Changes

- New per-account setting `mail.enabled` (default `true`, also settable under
  `defaults.mail`), validated as a boolean like `contacts.enabled`.
- When it is `false`, the account gets no mail sync worker, no IMAP connection pool, no mail
  index and no SMTP sender. Nothing connects to IMAP or SMTP for it, not even at startup.
  An existing index file is left on disk untouched (neither opened nor deleted), and the
  account's data directory is not created.
- The account's tokens are not listed `mail_folders`, `mail_search`, `mail_get` or
  `mail_thread`, and a call to one of them gets the same unknown-tool error as an ungranted
  write tool.
- **Changed:** with `contacts.enabled: false` the account's tokens are likewise not listed
  `contacts_search`, `contacts_get` or `contacts_groups`, and a call to one gets the
  unknown-tool error. Today these tools are listed and fail with "contacts are turned off".
  The contacts tools' descriptions no longer say that some accounts get an error.
- With both `mail.enabled` and `contacts.enabled` false, `find_person` is hidden and refused
  the same way.
- A token with a non-empty `mail_write` on an account with mail off stops startup with a
  config error naming the account, the token, `mail_write` and `mail.enabled`, as
  `contacts_write` already does for `contacts.enabled`.
- Server instructions for a token whose account has mail or contacts off say which is
  turned off, and leave out the pointer to `find_person` when it is hidden.
- `/healthz`: the account's detail omits `mail_sync` and `indexed` and says `"mail": "off"`.
  The overall status considers only accounts with mail on; with no such account it is `ok`.
- `find_person` with mail off answers from contacts alone, with `mail` null for every person,
  `mail_searched_since` null, and a `notes` entry saying mail is turned off for the account.
- Mail tool descriptions' index window (`mail.max_age_days`) is computed only over accounts
  with mail on.
- **The change stays read-only.** It only removes behaviour: no new IMAP, SMTP or DAV command
  or method, and no new write path.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `accounts-and-auth`: `mail.enabled` is validated and defaults to true; a `mail_write`
  grant on an account with mail off is a config error; `/healthz` with mail off.
- `mail-index-and-sync`: new "Mail switch" requirement (no worker, pool, index or IMAP
  connection when off; an existing index file is left alone).
- `tool-conventions`: read tools of a turned-off source (mail, contacts, and `find_person`
  when both are off) are hidden per token; instructions say what is off; the index window in
  descriptions counts only mail-on accounts; contacts descriptions drop the "get an error"
  note.
- `contacts-and-people`: the contacts switch hides the tools instead of failing them;
  `find_person` without mail.

## Impact

- `src/pv_icloud/config.py`: `MailConfig.enabled`, parsing and the `mail_write` check.
- `src/pv_icloud/auth.py`: `AccountContext.mail_enabled` and `.contacts_enabled`.
- `src/pv_icloud/server.py`: `Runtime` builds no index, pool, sync, writer or sender for a
  mail-off account (`AccountRuntime` mail fields become optional); `start`/`stop`/`health`;
  `_per_token_surface` hides and refuses the read tools of turned-off sources and adjusts the
  instructions; `_days` over mail-on accounts; `contacts_note` removed.
- `src/pv_icloud/people.py`: `PeopleService` works without a `MailService`.
- Tests in `tests/test_server.py`, `tests/test_units.py` (config) and `tests/test_contacts.py`
  (contacts switch, `find_person`), using the existing fakes; the fake IMAP server asserts no
  connection.
- `README.md` config table, `config/pv-icloud.example.yaml`, `docs/design.md`, and
  `CHANGELOG.md` (Unreleased: Added for `mail.enabled`, Changed for the hidden contacts tools).
- Client-visible change for existing deployments with `contacts.enabled: false`: the contacts
  tools disappear from those tokens' `tools/list` instead of returning an error.
- No new dependencies, tools, IMAP/SMTP commands or DAV methods.
