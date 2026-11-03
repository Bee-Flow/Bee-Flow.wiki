# SignRequest

[SignRequest](https://signrequest.com) for legally-binding e-signatures.

## Setup

1. In SignRequest, create an API token (SignRequest → API Settings). Note your team subdomain. For testing, use the subdomain of a sandbox team.
2. In Bee Flow, go to **Settings → Connections → SignRequest**, enter the team subdomain and the API token, and save.

Both values are stored per user and encrypted at rest. Each user connects their own SignRequest team, or uses a connection that someone lent to them.

## Tools

| Tool | Purpose |
|------|---------|
| `signrequest_send_document` | Send a document for signing. Takes a public URL to the file (`fileUrl`) and a list of signers (email, optional name and signing order), with an optional subject, message and sender address. |
| `signrequest_check_status` | Check the signing status of one document by its UUID: signed, declined or pending. |
| `signrequest_list_documents` | List recent documents with status, signers and creation date. |
| `signrequest_cancel` | Cancel a pending sign request, as long as the document is not fully signed. |

Sending a document emails the signers, so the assistant asks for your confirmation first.

## Typical flow

```
nextcloud_direct_link → public URL of "Contract.pdf"
signrequest_send_document → with signers[{email, first_name, last_name}]
(later) signrequest_check_status → signed
```

## Use cases

- "Send the NDA to the two signers below for signing, in this order."
- "Which of my sign requests are still pending?"
- (Automation) When a Deck card reaches a given stack, send the linked contract.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Unauthorized` | API token or subdomain wrong | Save the connection again with the right values. |
| Signer email rejected | Bounced or invalid address | Verify the recipient. |
| Sender not accepted | `fromEmail` is not a member of the SignRequest team | Use a team member address. |
