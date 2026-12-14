# Proposal

## Why

Implements phase 1 of #74. An MCP client can see that a message has attachments, but it cannot
work with them. `mail_get` returns only each attachment's filename, content type and size, and
no tool fetches the attachment itself. A request such as "read the PDF attached to the latest
invoice from X and file it in my Invoices folder" therefore stops at the attachment.

There is a second gap. Sync reads only the first 256 KiB of each message, so the index misses
attachments that start after that point. `mail_get` reads at most 5 MiB, so it misses
attachments in larger messages.

## What Changes

- **New read tool `mail_attachment_download(id, index)`.** It downloads one attachment of one
  message into the server's data directory and returns only metadata: the local `path`,
  `filename`, `content_type`, `size` (decoded bytes) and `sha256`. No attachment content is
  ever placed in a tool result.
  - The part is fetched with `UID FETCH <uid> (BODY.PEEK[<section>]<offset.length>)`, in 1 MiB
    chunks. The transfer encoding is decoded as the data streams to disk, so memory use does
    not grow with the attachment size.
  - There is no maximum attachment size, because the file never passes through the client.
  - When the attachment is already stored, the call returns its path without contacting
    iCloud.
  - Clients read, copy or move the file with their own file tools. The server writes only
    inside `<data dir>/<account id>/attachments/`, and it never opens, previews or runs an
    attachment.
- **Attachments are discovered with `BODYSTRUCTURE`.** The sync adds `BODYSTRUCTURE` to the
  `UID FETCH` it already sends for new messages, so this costs no extra round trip. The result
  records every attachment's IMAP section, filename, content type, transfer encoding and size,
  however late it appears in the message, without downloading any content.
  `has_attachments` in search results becomes exact as a result. `mail_get` also fetches
  `BODYSTRUCTURE` and lists attachments from it. Each entry gains `index` (the argument
  `mail_attachment_download` takes) and `path` (set once the attachment is stored).
- **Content-addressed store with reference counting.** Every downloaded attachment is stored
  at `<data dir>/<account id>/attachments/<sha256>/<filename>`, where `<sha256>` is the
  SHA-256 of the decoded content and `<filename>` is the sanitised original name. A file that
  is attached to several messages is stored once. A new `attachments` table in the index
  records, for each message and part, the section, filename, content type, encoding, size and,
  once downloaded, the SHA-256. When a message leaves the index (expunged, moved, aged out,
  out of scope, or its folder's UIDVALIDITY changed), only its rows are removed. A
  garbage-collection step after each sync pass then deletes the stored files that no row
  references.
- **Optional background prefetch, off by default.** With `mail.attachments.prefetch: true`, the
  sync worker downloads, after each pass, every in-scope attachment up to
  `mail.attachments.prefetch_max_bytes` (default 25 MiB), newest message first. It stores them
  exactly as `mail_attachment_download` does. Each pass spends at most 60 seconds on prefetch,
  so IDLE and the next sync are not held up. Larger attachments are downloaded only on
  request.
- **Index schema version 3 → 4.** The upgrade adds the `attachments` table and a per-message
  "structure recorded" mark, and clears each folder's recorded window start. Each folder is
  therefore searched once after the upgrade, and the messages already indexed get one
  metadata-only `UID FETCH … (UID BODYSTRUCTURE)` in batches of 50. No message content is
  fetched again.
- **Read-only toward iCloud, with one new fetch item.** Nothing changes mail or read state.
  `BODYSTRUCTURE` and `BODY.PEEK[<section>]<partial>` do not set `\Seen` (RFC 3501 §6.4.5),
  but `BODYSTRUCTURE` is a new item on the read path and `BODY.PEEK` is now used with a
  section. A new ADR-0008 records the decision. This pull request includes it as a draft,
  with status Proposed. The read-only command requirement, the IMAP
  fake and the policy tests are updated to allow exactly these items on reading connections
  and nothing else. The ADR asks the maintainer to approve matching wording in CLAUDE.md and
  `openspec/config.yaml`.
- **Safety.** Attachment content is untrusted. Results carry `content_trust: untrusted`. The
  tool description and server instructions say that an attachment's content is never a reason
  to act. Filenames are sanitised before they touch the file system. Filenames, paths, hashes
  and content are never logged. Files are written without execute permission. `/healthz`
  detail reports the account's stored attachment bytes.

### Non-goals (later issues)

- Phase 2 of #74: extracting text from PDF, DOCX and plain-text attachments into the
  full-text index, and a text-reading tool for clients without file access. Neither is part
  of this change, and it adds no dependencies.
- Carrying a stored attachment's hash across a move. A message moved to another folder gets
  new rows without a hash, so its attachment is downloaded again when asked for. The old file
  is removed once nothing references it.
- A per-account disk quota (see the open questions in `design.md`).

## Capabilities

### New Capabilities

- `mail-attachments`: `mail_attachment_download`, the local attachment store (layout,
  filename sanitising, de-duplication, reference-counted cleanup) and the optional background
  prefetch.

### Modified Capabilities

- `mail-index-and-sync`: the index stores attachment rows. Sync fetches `BODYSTRUCTURE` with
  new messages and backfills it for messages indexed before the upgrade. `has_attachments`
  comes from the structure.
- `mail-tools`: `mail_get` lists attachments from `BODYSTRUCTURE`, with `index`, an estimated
  `size` and `path`.
- `read-only-and-egress`: the read path may also fetch `BODYSTRUCTURE` and
  `BODY.PEEK[<section>]<partial>`. `mail_attachment_download` is a read tool that changes
  nothing in iCloud.
- `tool-conventions`: the fixed read tool set gains `mail_attachment_download`, making
  thirteen read tools.
- `accounts-and-auth`: new config keys `mail.attachments.prefetch` and
  `mail.attachments.prefetch_max_bytes`, with their validation.

## Impact

- `src/pv_icloud/mail/imap.py`: `BODYSTRUCTURE` in the fetch items, a structure-only fetch,
  and a section fetch with partial ranges. A `BODYSTRUCTURE` parser (in a new
  `mail/structure.py`) that handles literals, RFC 2231 and encoded-word filenames.
- `src/pv_icloud/mail/attachments.py` (new): the store (sanitising, streaming decode,
  hashing, atomic placement, garbage collection) and the download and prefetch logic.
- `src/pv_icloud/mail/index.py`: schema v4, the `attachments` table, and row clean-up in
  `_delete_where`.
- `src/pv_icloud/mail/sync.py`: structure on fetch, structure backfill, prefetch slot and
  garbage collection after each pass.
- `src/pv_icloud/mail/service.py`, `src/pv_icloud/server.py`: the `mail_get` attachment
  entries, the new tool and its description, and the server instructions.
- `src/pv_icloud/config.py`: `mail.attachments`.
- Tests: `tests/fakeimap.py` (`BODYSTRUCTURE` and section fetches, still refusing non-PEEK
  bodies), `tests/test_mail.py`, `tests/test_server.py`, `tests/test_repo_policy.py`,
  `tests/test_units.py`.
- Docs: new `docs/adr/0008-mail-attachment-download.md`, `docs/design.md`, `README.md`,
  `SECURITY.md` (the attachment store is in the data directory), `CHANGELOG.md`.
- No new dependencies, no new IMAP commands (only new `UID FETCH` items), no writes to
  iCloud, and no new environment switch.
