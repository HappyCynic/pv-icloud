## MODIFIED Requirements

### Requirement: mail_get
`mail_get` SHALL read one message live from iCloud: `EXAMINE` its folder, check UIDVALIDITY and
fetch it with `BODYSTRUCTURE` and `BODY.PEEK[]`, limited to the first 5 MiB. It SHALL return
`id`, `folder`, `uid`, `headers` (`message_id`, `in_reply_to`, `references`, `date`,
`date_header`, `from`, `to`, `cc`, `subject`), the plain-text `body` paged by characters
(`body_offset`, `body_total_chars`, `next_offset`), `message_truncated` (the message was larger
than 5 MiB), `size_bytes`, `attachments`, `web_url` `https://www.icloud.com/mail/` and
`web_url_note` saying that iCloud Mail has no per-message links. `attachments` SHALL list every
attachment found in the `BODYSTRUCTURE` (as defined by the `mail-index-and-sync` capability),
including those beyond the first 5 MiB, in order. Each entry SHALL have `index` (from 1, the
argument `mail_attachment_download` takes), `filename`, `content_type` and `size`, and `path`.
`size` SHALL be the exact decoded size once the attachment is stored, and otherwise the size
estimated from the encoded size (`floor(octets × 57 / 78)` for base64, the octet count for any
other encoding). `path` SHALL be the stored file's path, or null when it is not stored. A
message no longer on the server SHALL be a tool error saying it was not found; a message that
cannot be parsed SHALL be a tool error.

#### Scenario: Reading a message with an attachment
- **WHEN** a caller reads a message from `"Doe, Jane" <jane@example.com>` with body
  `Numbers for Q3 attached` and a `q3.pdf` that has not been downloaded
- **THEN** `headers.from` is `Doe, Jane <jane@example.com>`, `body` is the text, and
  `attachments` is one entry with `index` 1, `q3.pdf`, `application/pdf`, an estimated `size`
  and `path` null

#### Scenario: Attachment in a message over 5 MiB
- **WHEN** a 7 MiB message has an attachment that starts after 6 MiB
- **THEN** `message_truncated` is true and `attachments` still lists that attachment

#### Scenario: Stored attachment
- **WHEN** the caller downloaded `q3.pdf` with `mail_attachment_download` and reads the
  message again
- **THEN** its entry has the exact `size` and the stored `path`

#### Scenario: Message deleted since the search
- **WHEN** the message was expunged after the search
- **THEN** `mail_get` fails with a tool error saying the message was not found
