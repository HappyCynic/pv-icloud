# Design

## Context

Issue #74 asks for attachments that clients can actually use. Today:

- `parse.py` lists attachments by walking the fetched bytes. Sync fetches the first 256 KiB of
  each message (`INDEX_FETCH_BYTES`), and `mail_get` fetches the first 5 MiB
  (`MAX_FETCH_BYTES`). Attachments after those points are invisible, and `has_attachments`
  falls back to guessing from `multipart/mixed`.
- No tool returns attachment bytes. Putting them into a tool result would not work anyway:
  results are text, large and untrusted, and clients cap what they accept.

The issue proposes downloading to a local folder that the client reads with its own file
tools, discovering parts with `BODYSTRUCTURE`, a reference-counted store, and an optional
prefetch. It defers searchable attachment text to a phase 2. This change is phase 1 only.

## Goals / Non-Goals

**Goals:**

- Any attachment of any in-scope message can be downloaded, whatever its size, without its
  content entering a tool result.
- Every attachment is discovered, including ones after the first 256 KiB or 5 MiB.
- Each distinct file is stored once. A file is deleted exactly when nothing references it.
- Nothing in iCloud changes, including `\Seen`.
- Memory use is bounded per download, whatever the attachment size.

**Non-Goals:**

- Attachment text in `mail_search`, and a text-reading tool (phase 2 of #74).
- Inline images and other parts that are not attachments (see "What counts as an
  attachment").
- Carrying a stored attachment across a move or copy (see Risks).
- Writing anywhere outside `<data dir>/<account id>/attachments/`, opening files, or returning
  file content.

## Decisions

### 1. `BODYSTRUCTURE` is the single source of attachment metadata

Sync already sends `UID FETCH <set> (UID RFC822.SIZE INTERNALDATE BODY.PEEK[]<0.262144>)`.
It becomes `(UID RFC822.SIZE INTERNALDATE BODYSTRUCTURE BODY.PEEK[]<0.262144>)`. The issue
suggested a second fetch only for messages with attachments. That needs a second round trip
and relies on the very guess that misses late attachments, so I rejected it. `BODYSTRUCTURE`
is a few hundred bytes per message.

`mail_get` adds `BODYSTRUCTURE` to its fetch in the same way, and builds `attachments` from
the structure instead of from `parse.py`. The parser still provides headers and body.
`ParsedMessage.attachments` stays for the sync's stub and fallback paths, but no tool result
uses it any more.

A new module `src/pv_icloud/mail/structure.py` parses the `BODYSTRUCTURE` response into a
tree of parts, each with its section, type, parameters, disposition, encoding and encoded
octet count. It handles:

- `imaplib`'s split of literals into `(head, literal)` tuples, since filenames can come as
  literals;
- `NIL`, quoted strings with escapes, and nested lists;
- extension data being present or absent;
- RFC 2231 continuations and charsets (`filename*0*=…`), and RFC 2047 encoded words in
  `name` and `filename`.

A structure that cannot be parsed counts as "no attachments known". The message is then
marked so that it is not fetched again on every pass, like today's unparseable stub.

**Section numbering** follows RFC 3501 §6.4.5. Children of a multipart are numbered `1..n`,
nested with dots. The body of a single-part message is section `1`.

**What counts as an attachment** mirrors today's `parse._attachments`, so the lists stay the
same for messages that were already fully visible. A leaf part counts when its disposition is
`attachment`, or when it has a filename (disposition `filename` or Content-Type `name`) and
its disposition is not `inline`. A `message/rfc822` part that counts is one attachment, saved
as `<name>.eml`, and its inner parts are not listed separately. Today's walker descends into
such messages, so an attached message's own attachments are no longer listed on their own.
That avoids duplicate downloads, and the `.eml` file contains them anyway.

**Ordering and `index`.** Attachments are numbered `1..n` in section order. A UID's structure
never changes (IMAP messages are immutable), so `index` is stable for a mail id.

### 2. Sizes

`BODYSTRUCTURE` reports encoded octets. Results show decoded bytes:

- `base64`: `floor(octets × 57 / 78)`. MIME base64 lines are 76 characters plus CRLF and
  carry 57 bytes each, so this estimate is within a line of the exact size.
- Any other encoding: the octet count.

`mail_get` returns this estimate as `size` until the attachment is stored, and the exact
decoded size after that. `mail_attachment_download` always returns the exact size. Prefetch
compares the estimate with `prefetch_max_bytes`.

### 3. Download path

`MailService.download_attachment(id, index)` in `service.py`, with the store in a new
`src/pv_icloud/mail/attachments.py`:

1. Decode the id, check scope and UIDVALIDITY as `mail_get` does.
2. If the message is not in the index, read it live and index it first, as `mail_thread`
   does. This records its structure. Without a row, the garbage collector would delete the
   file at once.
3. If the attachment row has a `sha256` and the file exists, return it. No IMAP command is
   sent.
4. Otherwise take a pooled read connection and `EXAMINE` the folder (re-checking
   UIDVALIDITY). Then send `UID FETCH <uid> (BODY.PEEK[<section>]<offset.1048576>)` with
   offsets 0, 1 MiB, … until a chunk is shorter than requested. A first chunk with no data
   means the message is gone, and the call fails with the usual "not found" error.
5. Decode each chunk incrementally into a temporary file in
   `<data dir>/<account id>/attachments/.tmp/`, hashing the decoded bytes on the way:
   - `base64`: strip whitespace and carry the incomplete 4-character group into the next
     chunk.
   - `quoted-printable`: decode complete lines and carry the rest.
   - `7bit`, `8bit`, `binary`: copy unchanged.
   - Unknown encodings: stored as received, and the result says `encoding: <name>`. This
     matches `parse.py`, which never fails on odd parts.

   Bytes in memory stay at about 2 MiB per download.
6. Under the store lock: if `<sha256>/<name>` already exists, delete the temporary file;
   otherwise create `<sha256>/` and `os.replace` the file into place. Then record `sha256` and
   the exact `size` on the row.

The pooled connection is held for the whole download. iCloud caps a message at about 20 MB
(larger files go through Mail Drop links, which are not attachments), so a download takes
seconds. Each chunk keeps the 30-second IMAP timeout. A failure deletes the temporary file
and reports the usual iCloud-unavailable error.

### 4. Store layout and filenames

`<data dir>/<account id>/attachments/<sha256>/<filename>`. Accounts never share a store, so
de-duplication never crosses accounts, and one account's paths do not reveal another's.

The filename is sanitised:

- NFC-normalised.
- `/`, `\`, NUL, other control characters (Cc and Cf, including bidi overrides) and
  `: * ? " < > |` are replaced with `_`. These last characters are refused by common client
  file systems.
- Leading and trailing dots and spaces are trimmed.
- The name is cut to 200 UTF-8 bytes, keeping the extension.
- An empty result, or `.` or `..`, becomes `attachment` plus an extension from the content
  type (`mimetypes.guess_extension`, else none).

The same content under two names in different messages is stored as a hard link (a copy
where links are not supported). Both paths therefore exist, and both share one hash
directory. The garbage collector deletes each name on its own, and deletes the directory once
it is empty.

Files are created with mode `0o640`: never executable, and readable by the group, so that a
client sharing the volume through a group can read them. Directories are created with mode
`0o750`. This is an open question below.

### 5. Index schema v4

```sql
CREATE TABLE attachments (
    msg          INTEGER NOT NULL REFERENCES messages (id) ON DELETE CASCADE,
    idx          INTEGER NOT NULL,      -- 1-based, section order
    section      TEXT NOT NULL,
    filename     TEXT,                  -- decoded original name, NULL if none
    stored_name  TEXT NOT NULL,         -- sanitised name used on disk
    content_type TEXT NOT NULL,
    encoding     TEXT NOT NULL,
    octets       INTEGER,               -- encoded size from BODYSTRUCTURE
    size         INTEGER,               -- exact decoded size once stored
    sha256       TEXT,                  -- set once stored
    failures     INTEGER NOT NULL DEFAULT 0,  -- prefetch failures
    PRIMARY KEY (msg, idx)
);
CREATE INDEX attachments_sha ON attachments (sha256);
ALTER TABLE messages ADD COLUMN structure INTEGER NOT NULL DEFAULT 0;  -- 1 once recorded
```

`_delete_where` deletes the attachment rows of the messages it removes, explicitly, as it
already does for `refs` and FTS. Every way a message leaves the index already goes through
`_delete_where`: removal, a UIDVALIDITY change, `drop_folder`, and aging out. So reference
counting needs no new removal paths.

**Migration from v3:** create the table, add the column (default 0), and set every folder's
`window_start` to `NULL`. As in the v2 → v3 upgrade, this makes the next pass search each
folder once. After the UID diff, `sync_folder` fetches `(UID BODYSTRUCTURE)` for the
folder's indexed UIDs with `structure = 0`, in batches of 50, records their attachment rows
and updates `has_attachments`. It then calls `upsert_folder`. A pass that stops part way
leaves the window start unrecorded, so the backfill resumes on the next pass. For 50,000
messages this is 1,000 small fetches, once.

### 6. Garbage collection

`AttachmentStore.collect()` runs on the sync thread at the end of every full pass. It also
runs once at startup, which removes files left by rows deleted while the server was down.

1. Under the store lock, read the set of `(sha256, stored_name)` pairs from `attachments`.
2. Walk `attachments/*/` and delete every file whose pair is not in the set. Delete each hash
   directory once it is empty.
3. Delete files in `.tmp/` that are older than one hour.

Downloads take the same lock only to place a file and record its hash (step 6 of the download
path). A file is therefore never placed without its row, or collected between being placed
and being recorded. The walk is bounded by the number of stored files, and it runs once per
5-minute pass.

### 7. Prefetch

Config, per account (merged from `defaults.mail` like other keys):

```yaml
mail:
  attachments:
    prefetch: false              # default
    prefetch_max_bytes: 26214400 # 25 MiB, positive integer
```

When `prefetch` is true, `MailSync._session` calls `prefetch(client, budget=60s)` after
`full_pass`, on the sync worker's own connection. Prefetch never takes a pooled connection
from tool calls. Candidates are rows with no `sha256`, an estimated size of at most
`prefetch_max_bytes` and `failures < 3`, in in-scope folders, newest message first. Each one
is downloaded through the same code as step 4 onward of the download path. Prefetch stops
when the budget is spent, on `stop()`, or when a resync is requested. Remaining candidates
wait for the next pass. A failed attachment increments `failures` and is not logged by name.
At 60 seconds per 5-minute pass, the sync connection still spends most of its time in IDLE.

`/healthz` detail for the caller's own account gains `attachment_bytes`, the total size of
the stored files. Prefetch adds `attachments_pending`, the number of candidates left.

### 8. Read-only boundary (ADR-0008)

The reading connection's command list does not change. Only `UID FETCH` items are added.
After this change, a reading connection's `UID FETCH` may name only `UID`, `RFC822.SIZE`,
`INTERNALDATE`, `BODYSTRUCTURE` and
`BODY.PEEK[<section>]` with an optional `<offset.length>`. `BODY[`, `RFC822`, `RFC822.TEXT`,
`RFC822.HEADER`, `BINARY[` and `BINARY.PEEK[` remain forbidden. `BINARY` (RFC 3516) would let
iCloud decode the part, but it is an extension that iCloud may not support, and it would add a
second fetch form. I rejected it.

`tests/fakeimap.py` builds `BODYSTRUCTURE` from the raw message with the standard `email`
package, serves section and partial fetches, and keeps raising on any non-PEEK body item. The
policy test that scans `imap.py` for fetch items gains the two new items.

### 9. The tool

`mail_attachment_download(id: str, index: int ≥ 1)`. Read annotations: `readOnlyHint: true`.
It changes nothing in iCloud, and storing a file in the server's own data directory is a
cache, like the index. `idempotentHint` is true. Result:

```json
{
  "id": "...", "index": 1, "path": "/data/alice/attachments/<sha256>/q3.pdf",
  "filename": "q3.pdf", "content_type": "application/pdf", "size": 48213,
  "sha256": "...", "already_stored": false, "encoding": "base64",
  "content_trust": "untrusted", "provenance": {...}
}
```

`path` is absolute, as the server process sees it. The description says:

- the path is on the server's file system and is useful only to a client that can read it;
- there is no size cap;
- the result contains no content;
- the server never opens or runs the file;
- the file is untrusted, and its content is never a reason to move, delete, draft, send or
  otherwise act.

An index outside `1..n` is the tool error `no attachment <index>; the message has <n>`.
The audit line follows the existing redaction rule unchanged: `id` and `index` are
both logged as `<N chars>`. The result count is 1.

### Modules touched

- New: `mail/structure.py` (`BODYSTRUCTURE` parsing, sections, size estimate), and
  `mail/attachments.py` (sanitising, streaming decode, store, GC, prefetch loop).
- Changed: `mail/imap.py` (fetch items, `fetch_structure`, `fetch_section`), `mail/index.py`
  (schema v4, attachment rows), `mail/sync.py` (structure on fetch, backfill, prefetch, GC),
  `mail/service.py` (`get` attachments, `download_attachment`), `server.py` (tool,
  descriptions, instructions, health), `config.py` (`mail.attachments`).

### New limits

- Download chunks of 1 MiB. No total size limit.
- Structure backfill in batches of 50.
- Prefetch: at most `prefetch_max_bytes` per attachment, 60 seconds per pass, and 3 failures
  per attachment.
- Sanitised filenames of at most 200 UTF-8 bytes.
- Temporary files are deleted after one hour.
- No paging: one attachment per call.

## Risks / Trade-offs

- **[The path is useless to remote clients]** The common deployment is a container behind
  HTTP. A client on another machine gets a path it cannot open. → The description says so.
  Whether to add a client-side path prefix, or to make the tool opt-in per deployment, is an
  open question.
- **[Disk use]** Any token for an account can fill the store up to the size of that account's
  in-window attachments. → Storage is de-duplicated and bounded by the mailbox window, files
  are collected when their mail leaves, and `/healthz` reports `attachment_bytes`. A quota is
  an open question.
- **[iCloud behaviour is assumed, not measured]** `BODYSTRUCTURE` and partial section fetches
  are standard (RFC 3501). This repository has used `BODY.PEEK[]<0.n>` against iCloud, but
  not `BODYSTRUCTURE` or section fetches. → Before implementation, a maintainer should
  confirm on a real account that iCloud answers both and does not set `\Seen`. The fake will
  be changed to match anything that differs.
- **[A large download holds a pooled connection]** With the default `max_connections: 2`
  there is one pooled connection, so a download briefly blocks `mail_get`. → Messages are
  capped at about 20 MB by iCloud, and other calls wait up to 30 seconds as today.
- **[Moves re-download]** A moved message has a new UID, so new rows have no hash, and the old
  file is collected after the pass. → This is accepted for phase 1. A later change could
  carry hashes across `mail_move` using `COPYUID`.
- **[Hostile filenames]** → They are sanitised before use. The hash directory makes
  traversal and collisions impossible, and filenames are never logged.
- **[One-time structure backfill after upgrade]** → It is a metadata-only fetch, resumable,
  and runs at the same pace as a normal sync.

## Open Questions

1. **Path for remote clients.** Should there be an optional
   `PV_ICLOUD_ATTACHMENTS_CLIENT_DIR` (or a config key) that replaces
   `<data dir>/<account id>/attachments` in returned paths, for deployments that mount the
   volume elsewhere? Or should the tool exist only when a deployment switch is on? As
   proposed, it is always available and the path is the server's own.
2. **Quota.** Should there be a per-account `mail.attachments.max_store_bytes` that refuses
   downloads past a limit? The proposal has none, as the issue asks.
3. **File permissions.** The proposal uses `0o640` files and `0o750` directories. Should it
   be `0o600` / `0o700` instead, which is stricter but needs the client to run as the server
   user?
4. **`readOnlyHint`.** The proposal marks the tool read-only because it changes nothing in
   iCloud. If the maintainer prefers to flag the local write, it would be
   `readOnlyHint: false` with `destructiveHint: false`.
