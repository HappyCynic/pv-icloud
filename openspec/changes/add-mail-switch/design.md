# Design

## Context

`contacts.enabled: false` keeps the contacts tools listed and makes them fail with a
"turned off" error. The issue asks for mail-off accounts to get *no* mail tools instead. The
server already filters `tools/list` per token and refuses unlisted tools with the SDK's own
unknown-tool error (`_per_token_surface`, used for write grants), so hiding the read mail
tools per token reuses that mechanism.

## Modules touched

- `src/pv_icloud/config.py`: `MailConfig.enabled: bool = True`, parsed with `_bool` from
  `mail.enabled` (account value over `defaults.mail`). After tokens are parsed, a token with
  `mail_write` on an account with `mail.enabled: false` raises `ConfigError` ("token 'x' has
  mail_write but mail.enabled is false; turn mail on or remove the grant"). This check runs
  whether or not `PV_ICLOUD_MAIL_WRITE` is set; with the switch off the existing
  "needs PV_ICLOUD_MAIL_WRITE" error may fire first, either is fine as long as startup stops.
- `src/pv_icloud/server.py`:
  - `AccountRuntime.index`, `.pool`, `.sync` and `.mail` become `| None`. `Runtime.__init__`
    builds none of them for a mail-off account, so `MailIndex` never opens or creates
    `<data dir>/<id>/mail.sqlite3` and no `ImapPool`, `MailSync`, `MailWriter` or
    `SmtpSender` exists.
  - `start`, `stop` and `health` skip absent parts. `health`: overall `ok` when sync is off,
    when no account has mail on, or when any mail-on account is `starting`, `backfilling` or
    `ok`. The caller's detail is `{"id", "mail": "off"}` for a mail-off account instead of
    `mail_sync` and `indexed`.
  - `MAIL_READ_TOOLS = {"mail_folders", "mail_search", "mail_get", "mail_thread"}`.
    `_per_token_surface` treats them like ungranted write tools for a caller whose account
    has mail off: removed from `tools/list`, and a `tools/call` is rewritten to the
    not-granted name so the reply is the SDK's unknown-tool error. The caller's account
    config must be reachable from the middleware; `AccountContext` gains `mail_enabled`
    (set by `TokenTable` from the account config), which keeps the middleware free of
    runtime lookups.
  - `mail_window = _days(a.mail.max_age_days for a in accounts if a.mail.enabled)`; when no
    account has mail on, the mail tools are listed to no one and the value is unused (fall
    back to the default 730 so `_days` never sees an empty list).
- `src/pv_icloud/auth.py`: `AccountContext.mail_enabled`.
- `src/pv_icloud/people.py`: `PeopleService(mail: MailService | None, contacts, account)`.
  Without mail it skips `_mail_stats`, returns contact matches only with `mail: null`,
  `mail_searched_since: null`, `mail_scan_truncated: false`, and adds the note
  "Mail is turned off for this account; showing contacts only." Ordering stays owner last,
  then by messages (all zero), then by name. `is_me` comes from the me-card only.
  With both mail and contacts off it returns no people and both notes.
- Server instructions (`INSTRUCTIONS`) are unchanged: they describe what cannot happen, which
  stays true.

## No new limits or paging

No caps change. `find_person` keeps `limit` 10 / max 25 and `next_offset`.

## Alternatives considered

- **Keep the mail tools listed and fail with "mail is turned off"**, mirroring contacts.
  Rejected because the issue asks for no mail tools, and a client that never sees them will
  not waste calls on them. Contacts behaviour is left as it is.
- **Delete the index file when mail is off.** Rejected: it would be a surprising, irreversible
  side effect of a config change; turning mail back on reuses the existing index.
- **Skip only the sync worker but keep the pool.** Rejected: the pool would still log in on
  the first `mail_get`, and the account has no mailbox.

## Risks

- Code that assumes `rt.mail` is always present (audit, `call`, write tools). Mitigation:
  mail tools are refused before reaching `call` for a mail-off token, write grants are a
  config error, and mypy flags every `Optional` access.
