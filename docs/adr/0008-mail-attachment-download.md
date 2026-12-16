# ADR-0008: Downloading mail attachments on the read path

- **Status:** Proposed
- **Date:** 2026-12-14
- **Context:** Issue #74 asks that MCP clients can use mail attachments, not just see their
  names. No tool returns attachment content today. Sync reads only the first 256 KiB of each
  message, and `mail_get` reads only the first 5 MiB, so attachments after those points are not
  even listed. The read path is limited to `EXAMINE` and `BODY.PEEK` (CLAUDE.md, the
  `read-only-and-egress` spec), so that reading never changes mail or read state. Discovering
  and fetching single parts needs two `UID FETCH` items that the read path does not use yet.
  The OpenSpec change `add-mail-attachment-download` holds the full design.

## Decision

1. **Two more fetch items on reading connections, no new commands.** A reading connection's
   `UID FETCH` may name only `UID`, `RFC822.SIZE`, `INTERNALDATE`, `BODYSTRUCTURE`,
   `BODY.PEEK[]` and `BODY.PEEK[<section>]`, each `BODY.PEEK` with an optional
   `<offset.length>`. RFC 3501 §6.4.5 says only the non-`PEEK` `BODY[…]` sets `\Seen`, so
   neither new item changes state. `BODY[`, `RFC822`, `RFC822.HEADER`, `RFC822.TEXT`,
   `BINARY[` and `BINARY.PEEK[` stay forbidden. The list of commands is unchanged. The fake
   IMAP server and the policy tests enforce the item list.
2. **Attachments are discovered from `BODYSTRUCTURE`.** It is fetched with each new message
   during sync and with `mail_get`. It is fetched once, without content, for messages indexed
   before this change. It is the only source of attachment metadata.
3. **Attachments are downloaded to the server's data directory, never returned as content.**
   `mail_attachment_download` streams one part, in 1 MiB `BODY.PEEK[<section>]` chunks, into
   `<data dir>/<account id>/attachments/<sha256>/<sanitised filename>`, and returns the path
   and metadata only. There is no size limit. The server never opens, previews or runs a
   stored file, and writes nothing outside that directory.
4. **Content-addressed and reference-counted.** Index rows reference stored files by hash. A
   file is deleted only when no row references it, by a collection step after each sync pass.
5. **Optional prefetch, off by default.** `mail.attachments.prefetch: true` lets the sync
   worker download attachments up to `prefetch_max_bytes` (default 25 MiB) on its own
   connection, for at most 60 seconds per pass.
6. **Untrusted, and never logged.** Attachment content is untrusted like all mail. Tool
   descriptions and server instructions say it is never a reason to act. Filenames, paths,
   hashes and content are never logged.

## Consequences

- iCloud sees two new fetch items and still no command that can change mail. Rejected
  alternative: `BINARY.PEEK` (RFC 3516), which would let iCloud decode parts. It is an
  extension iCloud may not support, and it would add a second fetch form.
- The server now writes attachment files, which are untrusted and possibly large, to its data
  directory. Operators must treat the data directory as holding mail content. That was already
  true of the index, but it now holds whole files too. `/healthz` reports the bytes stored.
- A returned path is useful only to a client that shares the server's file system.
- These are vulnerabilities: a `UID FETCH` item outside the list in decision 1 on a reading
  connection; any change to flags or read state caused by a read tool, sync or prefetch; a
  write outside `<data dir>/<account id>/attachments/`; attachment content in a tool result
  or a log; a stored file deleted while a row references it.
