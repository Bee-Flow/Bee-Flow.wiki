# Nextcloud — Contacts

CardDAV-backed contacts: search, read, create, update and delete.

| | |
|---|---|
| Integration ID | `nextcloud-contacts` |
| Auth | NC session |
| Access scope | Per user: off, only selected address books, or everything |
| Source | `server/integrations/nextcloudContactsTools.js` |

## Tools

| Tool | Purpose |
|------|---------|
| `nextcloud_contacts_list_addressbooks` | List address books. |
| `nextcloud_contacts_list` | List the contacts of an address book. |
| `nextcloud_contacts_search` | Search by name / email / phone / organisation, in all address books or one. |
| `nextcloud_contacts_get` | Fetch one contact by UID. |
| `nextcloud_contacts_create` | Add a new contact. |
| `nextcloud_contacts_update` | Update fields; omitted fields are kept. |
| `nextcloud_contacts_delete` | Delete. |

## Endpoints (CardDAV)

```
PROPFIND /remote.php/dav/addressbooks/users/{uid}/
REPORT   /remote.php/dav/addressbooks/users/{uid}/{book}/
GET      /remote.php/dav/addressbooks/users/{uid}/{book}/{card}.vcf
PUT      /remote.php/dav/addressbooks/users/{uid}/{book}/{card}.vcf
DELETE   /remote.php/dav/addressbooks/users/{uid}/{book}/{card}.vcf
```

## vCard fields exposed

Full name (`FN`), structured name (`N`), `EMAIL`, `TEL`, `ORG`, `TITLE` and `NOTE`. Other vCard properties are left untouched when a contact is updated.

## Privacy

Contact details (email, phone, name, address) are exactly what the [Privacy Shield](Privacy-shield) detects. Where tokenising is on (Pro and above), the assistant sees placeholders such as `[email_1]` when reading contacts, and you see real values on screen.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `404 Not found` | UID changed (NC re-imported a vCard) | Re-search by name. |
| `412 Precondition failed` | ETag stale | Re-fetch and retry. |
