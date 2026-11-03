# Nextcloud — Mail

Read, search and send mail through the [Nextcloud Mail app](https://apps.nextcloud.com/apps/mail).

| | |
|---|---|
| Integration ID | `nextcloud-mail` |
| Auth | NC session (via connector) |
| Required NC app | `mail` |
| Access scope | Per user: off, only selected mail accounts, or everything |
| Source | `server/integrations/nextcloudMailTools.js` |

## Tools exposed

| Tool | Purpose |
|------|---------|
| `nextcloud_mail_list_accounts` | List the user's configured mail accounts. Call it first: every other tool needs an account or mailbox id from here. |
| `nextcloud_mail_list_mailboxes` | List the folders of an account, with unread counts and special-use roles. |
| `nextcloud_mail_search` | Search messages in a mailbox by free text (subject, sender, body, attachment names). |
| `nextcloud_mail_read` | Fetch a message: headers, plain-text body and the list of attachments. |
| `nextcloud_mail_read_attachment` | Download an attachment and extract its text (PDF with OCR, DOCX, XLSX). |
| `nextcloud_mail_save_attachment` | Save an attachment straight into a Nextcloud Files folder. |
| `nextcloud_mail_send` | Compose and send a message, or a reply (set `replyTo` to the original message id so it threads). |
| `nextcloud_mail_set_flags` | Mark a message read/unread, flagged/unflagged, or junk. |
| `nextcloud_mail_move` | Move a message to another folder. |

## Auth details

The user configures their mail accounts inside the Nextcloud Mail app first. Bee Flow's tools then use AppAPI's signed proxy to call the Mail app's API at `/index.php/apps/mail/api/...`.

The mail account passwords are stored by NC, encrypted at rest. Bee Flow never sees them; it relies on the NC session to act on behalf of the user.

## Privacy Shield

Email bodies and attachments pulled via these tools are tool results and are scanned by the [Privacy Shield](Privacy-shield) before they reach the model. Detecting and blocking personal data is available in every tier; tokenising it (the assistant works with placeholders and your screen shows the real values) is Pro and above.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `No mail accounts configured` | User hasn't added any | They open Nextcloud Mail and add one. |
| `IMAP login failed` | Mail-app auth issue, not Bee Flow | Fix in NC Mail. |
| `Attachment too large` | Over the server's fixed 20 MB JSON body limit | Not tunable — fetch the mail without the attachment, or save it to a knowledge base instead. |
