# Tasks

## 0. Before implementation

- [ ] 0.1 Wait for maintainer review of the open questions in `design.md` (client path,
      quota, file permissions, `readOnlyHint`) and of `docs/adr/0008-mail-attachment-download.md`.
      Fold the answers into the proposal, design and spec deltas before coding.
- [ ] 0.2 Ask the maintainer to confirm on a real iCloud account that iCloud answers
      `BODYSTRUCTURE` and `BODY.PEEK[<section>]<offset.length>` as RFC 3501 describes, and
      that neither sets `\Seen`. Record the result in the ADR, and adjust the fake if iCloud
      differs.

## 1. IMAP fake and policy (tests first)

- [ ] 1.1 `tests/fakeimap.py`: build a `BODYSTRUCTURE` for each stored message from its raw
      bytes, using the `email` package. Include the disposition and its parameters, RFC 2231
      filenames sent as literals, and `message/rfc822` parts. Serve `BODYSTRUCTURE` in
      `UID FETCH`, together with the existing items and on its own as `(UID BODYSTRUCTURE)`.
      Serve `BODY.PEEK[<section>]<offset.length>`, which returns the encoded part bytes.
      Keep raising on `BODY[`, `RFC822*` and `BINARY*`, and on any other unknown item.
      Record fetched items so tests can assert them.
- [ ] 1.2 `tests/test_repo_policy.py`: allow exactly the fetch items listed in the
      read-only IMAP requirement in `mail/imap.py` and `mail/attachments.py`. Fail on
      `BODY[`, `BINARY` or `RFC822` without `.SIZE`. Assert that `mail/attachments.py` imports
      nothing from `mail/imap_write.py` or `mail/smtp.py`.
- [ ] 1.3 Add a fake test that fetching `BODYSTRUCTURE` and every attachment section of an
      unread message leaves its flags unchanged.

## 2. BODYSTRUCTURE parsing

- [ ] 2.1 `tests/test_units.py`: parser tests for single-part, multipart/mixed,
      multipart/alternative inside mixed, nested multiparts, `message/rfc822` attachment,
      `NIL` fields, escaped quotes, literal filenames, RFC 2231 continuation and charset,
      RFC 2047 names, missing extension data, inline images with names, and malformed input
      (returns "no attachments"). Assert sections, attachment numbering and size estimates
      (`floor(octets × 57 / 78)` for base64).
- [ ] 2.2 Implement `src/pv_icloud/mail/structure.py`, with the SPDX header.

## 3. Index schema v4

- [ ] 3.1 `tests/test_mail.py`: tests for the attachment rows added with a message, for row
      removal through every `_delete_where` path (remove, UIDVALIDITY change, `drop_folder`,
      aging out), and for the v3 → v4 migration. The migration test keeps message rows,
      sets `structure = 0`, clears `window_start` and records `schema_version` 4.
- [ ] 3.2 Implement in `src/pv_icloud/mail/index.py`: the `attachments` table and index,
      `messages.structure`, `SCHEMA_VERSION = 4`, the migration, attachment row access
      (list, record hash and size, prefetch candidates, referenced pairs, total bytes), and
      deletion of attachment rows in `_delete_where`.

## 4. Sync: structure on fetch and backfill

- [ ] 4.1 Tests: a new message whose PDF starts after 256 KiB gets `has_attachments` true and
      a row; an inline image is not an attachment; an unchanged folder still sends no
      `UID SEARCH` or `UID FETCH`; after the v3 upgrade, the next pass sends only
      `(UID BODYSTRUCTURE)` fetches for indexed messages, in batches of 50, and a stopped pass
      resumes.
- [ ] 4.2 Implement in `src/pv_icloud/mail/imap.py`: `BODYSTRUCTURE` in `fetch`, plus
      `fetch_structure(uids)` and `fetch_section(uid, section, offset, length)`. Update the
      module docstring's command list. Implement in `src/pv_icloud/mail/sync.py`: record
      structure and attachment rows with new messages, and backfill the structure before
      `upsert_folder`.

## 5. Attachment store and download

- [ ] 5.1 Tests for sanitising: traversal, separators, control and bidi characters, Windows
      reserved characters, the 200-byte limit with the extension kept, the empty, `.` and
      `..` fallbacks with an extension guessed from the content type.
- [ ] 5.2 Tests for streaming decode: base64 with group boundaries split across chunks,
      quoted-printable with soft line breaks split across chunks, 7bit, 8bit, binary, and an
      unknown encoding. Memory stays bounded (chunk-sized buffers).
- [ ] 5.3 Tests for `download_attachment` through the fake: a first download (path, size,
      SHA-256, the file's bytes, mode not executable, chunked fetch commands); a second call
      sends no IMAP command; the same content in two messages gives one file; a second name
      gives a hard link; a message not yet indexed is indexed first; an index out of range;
      a stale id; an expunged message; a failure mid-download leaves no file; the two
      accounts' stores are separate.
- [ ] 5.4 Implement `src/pv_icloud/mail/attachments.py`, with the SPDX header: sanitising,
      streaming decode and hashing, temporary file and atomic placement under the store lock,
      hard link or copy, and `MailService.download_attachment` in `mail/service.py`.

## 6. Garbage collection

- [ ] 6.1 Tests: a shared file survives when one message is expunged; the last reference
      removed deletes the file and its directory; files of an excluded folder are deleted;
      old temporary files are deleted and fresh ones kept; a concurrent placement is never
      collected; collection runs at startup.
- [ ] 6.2 Implement `AttachmentStore.collect()`, and call it after each full pass and once at
      startup.

## 7. Prefetch and config

- [ ] 7.1 Tests in `tests/test_units.py` for config: the defaults, merging from
      `defaults.mail.attachments`, and errors for a non-boolean `prefetch`, a non-positive
      `prefetch_max_bytes` and an unknown key.
- [ ] 7.2 Tests for prefetch: off by default (no section fetch at all); on, it stores
      attachments under the limit newest first and skips larger ones; it stops at its time
      budget (use an injectable clock) and continues on the next pass; it stops on `stop()`
      and on a resync request; it gives up after 3 failures; it uses only the sync
      connection; it leaves flags unchanged.
- [ ] 7.3 Implement `mail.attachments` in `src/pv_icloud/config.py`, and the prefetch slot in
      `MailSync._session`.

## 8. Tools, descriptions and health

- [ ] 8.1 `tests/test_server.py`: `tools/list` has 13 read tools with
      `mail_attachment_download` annotated read-only; its description states the local path,
      no size cap, and the untrusted content; the instructions for every token class mention
      attachments as untrusted; the result shape includes `content_trust` and `provenance`
      `icloud-mail`; the audit line redacts `id` and `index`; no log line contains the
      filename, path or hash; `/healthz` detail shows `attachment_bytes`, and
      `attachments_pending` when prefetch is on.
- [ ] 8.2 `mail_get` tests: attachments come from `BODYSTRUCTURE` with `index`, estimated
      `size` and `path` null; an attachment beyond 5 MiB is listed; a stored attachment shows
      its exact `size` and `path`. Update the existing attachment scenario tests.
- [ ] 8.3 Implement in `src/pv_icloud/mail/service.py` (`get` attachments) and in
      `src/pv_icloud/server.py` (the tool, its description, the instructions, and the health
      detail).

## 9. Docs and changelog

- [ ] 9.1 Finalise `docs/adr/0008-mail-attachment-download.md` (status Accepted once the
      maintainer agrees).
- [ ] 9.2 If the maintainer approves, update the read-path rule in `CLAUDE.md` and
      `openspec/config.yaml` to name `BODYSTRUCTURE` and `BODY.PEEK[<section>]` as the only
      new fetch items, and the attachment store as the only local write.
- [ ] 9.3 `docs/design.md`: a "Mail attachments" section (discovery, store, GC, prefetch,
      limits), and the Sync section's fetch items.
- [ ] 9.4 `README.md`: the tool list, the `mail.attachments.*` config rows, and a note that
      paths are local to the server.
- [ ] 9.5 `SECURITY.md`: the attachment store in the data directory, and untrusted files.
- [ ] 9.6 `CHANGELOG.md` `Unreleased`, under Added: `mail_attachment_download`, the optional
      prefetch, and `mail_get` listing every attachment with `index` and `path`. Under
      Changed: `has_attachments` is exact, and a one-time structure fetch runs after the
      upgrade.

## 10. Final checks

- [ ] 10.1 Run `uv run pytest`, `uv run ruff check .`, `uv run ruff format --check .` and
      `uv run mypy`, and fix anything they report.
- [ ] 10.2 Run `openspec validate --all --strict` and fix anything it reports.
