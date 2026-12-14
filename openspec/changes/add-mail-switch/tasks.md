# Tasks

## 1. Tests first

- [ ] 1.1 Config tests (`tests/test_units.py` or wherever config loading is tested):
      `mail.enabled` defaults to true; `defaults.mail.enabled: false` with an account override
      `true`; a non-boolean value fails naming the account and `mail.enabled`; a token with
      `mail_write` on an account with mail off fails naming the account, token, `mail_write`
      and `mail.enabled`; mail off without grants loads.
- [ ] 1.2 Runtime tests (`tests/test_server.py`): with sync on and an account with mail off,
      the fake IMAP server sees no connection for it, no SMTP sender is built for it even with
      `PV_ICLOUD_MAIL_WRITE=enabled`, `data/<id>/mail.sqlite3` is not created, and an existing
      file there is left byte for byte unchanged after start and stop. Another account with
      mail on still syncs.
- [ ] 1.3 Tool surface tests: a token of a mail-off account lists exactly the eight non-mail
      read tools; `mail_search`, `mail_folders`, `mail_get` and `mail_thread` each get the
      unknown-tool error naming the tool, with no IMAP connection; a token of another account
      still lists all twelve. The `mail_search` description's window counts only mail-on
      accounts.
- [ ] 1.4 `/healthz` tests: a mail-off account's token gets `account.mail` `off` and no
      `mail_sync` or `indexed`; one mail-on account `ok` plus one mail-off account gives
      200 `ok`; every account mail-off gives 200 `ok`; existing degraded test unchanged.
- [ ] 1.5 `find_person` tests: mail off returns contacts with `mail` null,
      `mail_searched_since` null and the "mail is turned off" note; mail and contacts both off
      returns no people, both notes, and makes no IMAP or CardDAV request.
- [ ] 1.6 Confirm the new tests fail against the current code.

## 2. Config

- [ ] 2.1 `src/pv_icloud/config.py`: add `MailConfig.enabled: bool = True`, parse
      `mail.enabled` with `_bool` (account over `defaults.mail`), and reject `mail_write`
      grants on a mail-off account.
- [ ] 2.2 `src/pv_icloud/auth.py`: add `AccountContext.mail_enabled` and set it in
      `TokenTable`.

## 3. Runtime and tools

- [ ] 3.1 `src/pv_icloud/server.py` `Runtime`: make `AccountRuntime.index`, `.pool`, `.sync`
      and `.mail` optional and build none of them (nor a writer or sender) for a mail-off
      account; update `start`, `stop` and `health` as in the design.
- [ ] 3.2 `_per_token_surface`: hide and refuse `mail_folders`, `mail_search`, `mail_get` and
      `mail_thread` for a caller with `mail_enabled` false, reusing the not-granted path.
- [ ] 3.3 `build_server`: compute the mail window over mail-on accounts only, with 730 when
      there are none.
- [ ] 3.4 `src/pv_icloud/people.py`: `PeopleService` without a `MailService` answers from
      contacts alone, as in the design.
- [ ] 3.5 Run `uv run pytest` and confirm the tests from group 1 pass.

## 4. Docs and changelog

- [ ] 4.1 `README.md` config table: `mail.enabled` row (default `true`; for Apple IDs without
      iCloud Mail; no mail tools, no IMAP/SMTP; `find_person` then uses contacts only), and
      the `mail_write` row says it needs `mail.enabled: true`.
- [ ] 4.2 `config/pv-icloud.example.yaml`: a commented `enabled: true` under `mail`.
- [ ] 4.3 `docs/design.md`: per-account mail switch in the configuration and sync sections,
      and in `/healthz`.
- [ ] 4.4 `CHANGELOG.md` `Unreleased` → `Added`: per-account `mail.enabled` for Apple IDs
      without iCloud Mail (#70).

## 5. Final checks

- [ ] 5.1 Run `uv run pytest`, `uv run ruff check .`, `uv run ruff format --check .` and
      `uv run mypy`; fix anything they report.
- [ ] 5.2 Run `openspec validate --all --strict` and fix anything it reports.
