# Nextcloud — Talk

[Nextcloud Talk](https://apps.nextcloud.com/apps/spreed) (Spreed) is the chat / video-meeting app. Bee Flow can list rooms, read and post messages, react, run polls, share files and start or stop call recordings.

| | |
|---|---|
| Integration ID | `nextcloud-talk` |
| Auth | NC session |
| Required NC app | `spreed` |
| Access scope | Per user: off, only selected conversations, or everything |
| Source | `server/integrations/nextcloudTalkTools.js` |

## Tools

| Tool | Purpose |
|------|---------|
| `nextcloud_talk_list_rooms` | List the user's conversations with unread counts. |
| `nextcloud_talk_get_room` | Details of one room. |
| `nextcloud_talk_list_participants` | Participants of a room, with participant type and in-call flags. |
| `nextcloud_talk_create_room` | Create a room (one-to-one, group or public). |
| `nextcloud_talk_list_messages` | Read recent messages of a room. |
| `nextcloud_talk_search_messages` | Search messages across all rooms. |
| `nextcloud_talk_send_message` | Post a message, optionally as a reply or silent. |
| `nextcloud_talk_delete_message` | Delete a message you sent. |
| `nextcloud_talk_add_reaction` / `nextcloud_talk_remove_reaction` | Add or remove an emoji reaction. |
| `nextcloud_talk_mark_read` | Mark a room as read up to a message. |
| `nextcloud_talk_create_poll` / `nextcloud_talk_get_poll` / `nextcloud_talk_vote_poll` / `nextcloud_talk_close_poll` | Run a poll in a room. |
| `nextcloud_talk_share_file` | Share a Nextcloud file into a room as an attachment. |
| `nextcloud_talk_start_recording` / `nextcloud_talk_stop_recording` | Start or stop the recording of the active call (moderators only; needs the Talk recording backend). |

## Endpoints

```
GET  /ocs/v2.php/apps/spreed/api/v4/room
POST /ocs/v2.php/apps/spreed/api/v4/room
GET  /ocs/v2.php/apps/spreed/api/v1/chat/{token}
POST /ocs/v2.php/apps/spreed/api/v1/chat/{token}
POST /ocs/v2.php/apps/spreed/api/v1/reaction/{token}/{messageId}
```

## Use cases

- "Post a message in `#engineering` thanking @alice for the PR."
- "Summarise yesterday's chat in `#general`."
- "Create a one-to-one room with bob and post 'are you free for 5 min?'."
- (Automation) Every Friday, post a summary of the week's completed Deck cards in a team room.

## Bots

Bee Flow can run as a Talk bot — give it a service account, set up a dedicated room, and route automation outputs there. See [Automations](Automations) for the trigger setup.

## Privacy

Message bodies are tool results and are scanned by the [Privacy Shield](Privacy-shield) before they reach the model. Where tokenising is on (Pro and above), personal data is replaced by placeholders.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Room is read-only` | Talk room locked by mod | Mod unlocks. |
| Cannot message yourself | Trying to start a one-to-one room with yourself | Use `nextcloud_notes_create` for self-notes. |
