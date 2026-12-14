# Tasks

## 1. Tests first

- [x] 1.1 Config tests (`tests/test_units.py` or wherever config loading is tested):
      `mail.enabled` defaults to true; `defaults.mail.enabled: false` with an account override
      `true`; a non-boolean value fails naming the account and `mail.enabled`; a token with
      `mail_write` on an account with mail off fails naming the account, token, `mail_write`
      and `mail.enabled`; mail off without grants loads. `TokenTable` sets
      `AccountContext.mail_enabled` and `.contacts_enabled` from the account config.
- [x] 1.2 Runtime tests (`tests/test_server.py`): with sync on and an account with mail off,
      the fake IMAP server sees no connection for it, no SMTP sender is built for it even with
      `PV_ICLOUD_MAIL_WRITE=enabled`, `data/<id>/mail.sqlite3` is not created, and an existing
      file there is left byte for byte unchanged after start and stop. Another account with
      mail on still syncs.
- [x] 1.3 Tool surface tests, mail: a token of a mail-off account lists exactly the eight
      non-mail read tools; `mail_search`, `mail_folders`, `mail_get` and `mail_thread` each get
      the unknown-tool error naming the tool, with no IMAP connection; a token of another
      account still lists all twelve. The `mail_search` description's window counts only
      mail-on accounts.
- [x] 1.4 Tool surface tests, contacts: a token of a contacts-off account lists the four mail
      read tools, the four calendar read tools and `find_person`; `contacts_search`,
      `contacts_get` and `contacts_groups` each get the unknown-tool error naming the tool,
      with no CardDAV request. Update the existing tests that expect a "turned off" tool error
      from the contacts tools (`tests/test_contacts.py`) to expect this instead. No tool
      description says that some accounts get an error.
- [x] 1.5 Tool surface tests, both off: a token of an account with mail and contacts off lists
      exactly the four calendar read tools, and `find_person` gets the unknown-tool error
      naming it.
- [x] 1.6 Instructions tests: a mail-off token's `initialize` instructions say mail is turned
      off and still point to `find_person`; a contacts-off token's say contacts are turned off;
      a both-off token's say both and do not mention `find_person`; a token with everything on
      gets exactly today's instructions, read-only and with write grants.
- [x] 1.7 `/healthz` tests: a mail-off account's token gets `account.mail` `off` and no
      `mail_sync` or `indexed`; one mail-on account `ok` plus one mail-off account gives
      200 `ok`; every account mail-off gives 200 `ok`; existing degraded test unchanged.
- [x] 1.8 `find_person` tests (`tests/test_contacts.py`): mail off returns contacts with `mail`
      null, `mail_searched_since` null and the "mail is turned off" note, with no IMAP
      connection; the owner's card comes last with `is_me` true.
- [x] 1.9 Confirm the new tests fail against the current code.

## 2. Config and auth

- [ ] 2.1 `src/pv_icloud/config.py`: add `MailConfig.enabled: bool = True`, parse
      `mail.enabled` with `_bool` (account over `defaults.mail`), and reject `mail_write`
      grants on a mail-off account.
- [ ] 2.2 `src/pv_icloud/auth.py`: add `AccountContext.mail_enabled` and `.contacts_enabled`
      and set them in `TokenTable`.

## 3. Runtime and tools

- [ ] 3.1 `src/pv_icloud/server.py` `Runtime`: make `AccountRuntime.index`, `.pool`, `.sync`
      and `.mail` optional and build none of them (nor a writer or sender) for a mail-off
      account; update `start`, `stop` and `health` as in the design.
- [ ] 3.2 `_per_token_surface`: add `MAIL_READ_TOOLS`, `CONTACTS_READ_TOOLS` and
      `_hidden_tools(caller)`; hide and refuse those tools (and `find_person` when both are
      off) through the not-granted path.
- [ ] 3.3 Instructions: pass `mail_enabled` and `contacts_enabled` to `write_instructions`,
      add the "turned off" sentence, drop the `find_person` pointer when it is hidden, and
      replace the instructions for such tokens even when they have no write grants.
- [ ] 3.4 `build_server`: compute the mail window over mail-on accounts only, with 730 when
      there are none; remove `contacts_note` from the contacts and `find_person`
      descriptions.
- [ ] 3.5 `src/pv_icloud/people.py`: `PeopleService` without a `MailService` answers from
      contacts alone, as in the design.
- [ ] 3.6 Run `uv run pytest` and confirm the tests from group 1 pass.

## 4. Docs and changelog

- [ ] 4.1 `README.md` config table: `mail.enabled` row (default `true`; for Apple IDs without
      iCloud Mail; no mail tools, no IMAP/SMTP; `find_person` then uses contacts only); the
      `contacts.enabled` row says the contacts tools are then not listed; both off hides
      `find_person`; the `mail_write` row says it needs `mail.enabled: true`.
- [ ] 4.2 `config/pv-icloud.example.yaml`: a commented `enabled: true` under `mail`.
- [ ] 4.3 `docs/design.md`: per-account mail switch in the configuration and sync sections,
      hidden tools for turned-off sources in the per-token tools list, and `/healthz`.
- [ ] 4.4 `CHANGELOG.md` `Unreleased`: under `Added`, per-account `mail.enabled` for Apple IDs
      without iCloud Mail (#70); under `Changed`, `contacts.enabled: false` now hides the
      contacts tools instead of returning an error, and `find_person` is hidden when mail and
      contacts are both off.

## 5. Final checks

- [ ] 5.1 Run `uv run pytest`, `uv run ruff check .`, `uv run ruff format --check .` and
      `uv run mypy`; fix anything they report.
- [ ] 5.2 Run `openspec validate --all --strict` and fix anything it reports.
