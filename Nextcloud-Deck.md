# Nextcloud — Deck

[Nextcloud Deck](https://apps.nextcloud.com/apps/deck) is a kanban-board app. Bee Flow can read boards, and read and write stacks (columns), cards, labels and comments.

| | |
|---|---|
| Integration ID | `nextcloud-deck` |
| Auth | NC session |
| Required NC app | `deck` |
| Access scope | Per user: off, only selected boards, or everything |
| Source | `server/integrations/nextcloudDeckTools.js` |

## Tools

| Tool | Purpose |
|------|---------|
| `nextcloud_deck_list_boards` | All boards visible to the user (optionally including archived ones). |
| `nextcloud_deck_get_board` | One board with its labels, ACL and stack/card counts. |
| `nextcloud_deck_list_stacks` | The columns of a board, with their cards. |
| `nextcloud_deck_create_stack` / `nextcloud_deck_update_stack` / `nextcloud_deck_delete_stack` | Create, rename or reorder, delete a column. |
| `nextcloud_deck_list_cards` | Cards of a board, filtered by stack, label, due date or assigned user. |
| `nextcloud_deck_search_cards` | Search cards by title and description. |
| `nextcloud_deck_get_card` | One card with description, labels, assigned users, comments and attachments. |
| `nextcloud_deck_create_card` | Add a card to a stack. |
| `nextcloud_deck_update_card` | Edit a card. Pass `targetStackId` to move it to another column. |
| `nextcloud_deck_archive_card` / `nextcloud_deck_delete_card` | Archive or unarchive, or delete a card. |
| `nextcloud_deck_assign_label` / `nextcloud_deck_remove_label` | Attach or detach a label (ids come from `get_board`). |
| `nextcloud_deck_add_comment` / `nextcloud_deck_list_comments` | Add or read comments on a card. |

## Endpoints

```
GET    /index.php/apps/deck/api/v1.0/boards
GET    /index.php/apps/deck/api/v1.0/boards/{id}
GET    /index.php/apps/deck/api/v1.0/boards/{id}/stacks/{sid}/cards/{cid}
POST   /index.php/apps/deck/api/v1.0/boards/{id}/stacks/{sid}/cards
PUT    /index.php/apps/deck/api/v1.0/boards/{id}/stacks/{sid}/cards/{cid}
DELETE /index.php/apps/deck/api/v1.0/boards/{id}/stacks/{sid}/cards/{cid}
POST   /ocs/v2.php/apps/deck/api/v1.0/cards/{cid}/comments
```

Deck's own API uses both `/index.php/apps/deck/api/v1.0` and `/ocs/v2.php/apps/deck/api/v1.0` for different endpoints — Bee Flow handles both transparently.

## Use cases

- "Move all cards labelled `bug` from `In Progress` back to `Triage`."
- "Summarise the Engineering board's open cards."
- "Create a card on the Marketing board for next week's release."
- (Automation) "Every Friday 17:00, post a Talk message listing cards completed this week."

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `403 Forbidden` on board | User isn't a member | Board owner shares with `Edit` access. |
| `Card not found` | Card was archived or deleted | Look for it in the Deck app; archived cards are not in the normal card list. |
