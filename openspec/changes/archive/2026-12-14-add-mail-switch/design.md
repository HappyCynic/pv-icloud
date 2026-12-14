# Design

## Context

Today `contacts.enabled: false` keeps the contacts tools listed and makes them fail with a
"turned off" error. The issue asks for mail-off accounts to get *no* mail tools instead, and
on review the maintainer decided contacts should match: a turned-off source's read tools are
hidden, and `find_person` is hidden when both of its sources are off. The server already
filters `tools/list` per token and refuses unlisted tools with the SDK's own unknown-tool
error (`_per_token_surface`, used for write grants), so hiding read tools per token reuses
that mechanism.

## Modules touched

- `src/pv_icloud/config.py`: `MailConfig.enabled: bool = True`, parsed with `_bool` from
  `mail.enabled` (account value over `defaults.mail`). After tokens are parsed, a token with
  `mail_write` on an account with `mail.enabled: false` raises `ConfigError` ("token 'x' has
  mail_write but mail.enabled is false; turn mail on or remove the grant"). This check runs
  whether or not `PV_ICLOUD_MAIL_WRITE` is set; with the switch off the existing
  "needs PV_ICLOUD_MAIL_WRITE" error may fire first, either is fine as long as startup stops.
- `src/pv_icloud/auth.py`: `AccountContext.mail_enabled` and `.contacts_enabled`, set by
  `TokenTable` from the account config, which keeps the middleware free of runtime lookups.
- `src/pv_icloud/server.py`:
  - `AccountRuntime.index`, `.pool`, `.sync` and `.mail` become `| None`. `Runtime.__init__`
    builds none of them for a mail-off account, so `MailIndex` never opens or creates
    `<data dir>/<id>/mail.sqlite3` and no `ImapPool`, `MailSync`, `MailWriter` or
    `SmtpSender` exists.
  - `start`, `stop` and `health` skip absent parts. `health`: overall `ok` when sync is off,
    when no account has mail on, or when any mail-on account is `starting`, `backfilling` or
    `ok`. The caller's detail is `{"id", "mail": "off"}` for a mail-off account instead of
    `mail_sync` and `indexed` (confirmed by the maintainer).
  - `MAIL_READ_TOOLS = {"mail_folders", "mail_search", "mail_get", "mail_thread"}` and
    `CONTACTS_READ_TOOLS = {"contacts_search", "contacts_get", "contacts_groups"}`. A helper
    `_hidden_tools(caller)` returns `MAIL_READ_TOOLS` when the caller's account has mail off,
    `CONTACTS_READ_TOOLS` when it has contacts off, and also `find_person` when both are off.
    `_per_token_surface` treats hidden tools like ungranted write tools: removed from
    `tools/list`, and a `tools/call` is rewritten to the not-granted name so the reply is the
    SDK's unknown-tool error naming the tool asked for. A token with no account (no valid
    bearer) is unaffected, as today.
  - Instructions: `_per_token_surface` already replaces the instructions for write tokens.
    It now also does so when the caller's account has mail or contacts off, via
    `write_instructions(..., mail_enabled, contacts_enabled)`. That adds one sentence
    ("Mail is turned off for this account; there are no mail tools." / the contacts and
    both-off equivalents) and leaves out "To work out who someone is, start with
    find_person." when `find_person` is hidden. The "nothing here can send, move, delete or
    flag mail" wording stays, since it remains true. A token whose account has everything on
    gets exactly the instructions it gets today.
  - `mail_window = _days(a.mail.max_age_days for a in accounts if a.mail.enabled)`; when no
    account has mail on, the mail tools are listed to no one and the value is unused (fall
    back to the default 730 so `_days` never sees an empty list).
  - `contacts_note` (" Contacts are turned off for some accounts; those get an error.") is
    removed from the `contacts_search`, `contacts_get`, `contacts_groups` and `find_person`
    descriptions, since no listed tool can return that error any more.
- `src/pv_icloud/contacts/service.py`: the `OFF_MESSAGE` check stays as a defence in depth
  (unreachable through the tools); the service still sends no CardDAV request for a
  contacts-off account.
- `src/pv_icloud/people.py`: `PeopleService(mail: MailService | None, contacts, account)`.
  Without mail it skips `_mail_stats`, returns contact matches only with `mail: null`,
  `mail_searched_since: null`, `mail_scan_truncated: false`, and adds the note
  "Mail is turned off for this account; showing contacts only." Ordering stays owner last,
  then by messages (all zero), then by name. `is_me` comes from the me-card only. The
  both-off case cannot reach it through the tools; if called directly it returns no people
  and both notes, with no request to iCloud.

## No new limits or paging

No caps change. `find_person` keeps `limit` 10 / max 25 and `next_offset`.

## Alternatives considered

- **Keep the mail tools listed and fail with "mail is turned off"**, mirroring the old
  contacts behaviour. Rejected: the issue asks for no mail tools, a client that never sees
  them will not waste calls on them, and the maintainer chose to move contacts to hiding too.
- **Change contacts in a separate change.** Rejected by the maintainer's answer; doing both
  here keeps one rule for turned-off sources and one code path.
- **Keep `find_person` listed when both sources are off**, returning empty results with
  notes. Rejected by the maintainer: it can never return a person.
- **`/healthz` omits `mail_sync` and `indexed` with no marker.** Rejected by the maintainer in
  favour of `"mail": "off"`.
- **Delete the index file when mail is off.** Rejected: it would be a surprising, irreversible
  side effect of a config change; turning mail back on reuses the existing index.
- **Skip only the sync worker but keep the pool.** Rejected: the pool would still log in on
  the first `mail_get`, and the account has no mailbox.

## Risks

- Code that assumes `rt.mail` is always present (audit, `call`, write tools). Mitigation:
  mail tools are refused before reaching `call` for a mail-off token, write grants are a
  config error, and mypy flags every `Optional` access.
- Deployments that already use `contacts.enabled: false` see the contacts tools disappear for
  those tokens. Clients that hard-code those tool names will get an unknown-tool error
  instead of a tool error. Mitigation: a `Changed` entry in `CHANGELOG.md` and the README
  row say so.
