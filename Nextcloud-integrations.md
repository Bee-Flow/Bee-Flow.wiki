# Nextcloud integrations

Path: **Settings → Organisation → Integrations → Settings** tab, in the **Nextcloud integrations** panel. It is shown for organisations bound to a Nextcloud instance. All built-in integrations, Nextcloud among them, are available on every licence.

The panel controls which of the 14 Nextcloud tools are available, at three levels: org-wide default, per-group exception, and what each user ends up with.

The **Access** tab next to it (who gets which integration) is described in [Beta features](Beta-features#grants).

## Three-layer model

```
┌───────────────────────────────────┐
│ 1. Org-wide                       │  Checkboxes: what is on for the whole org
├───────────────────────────────────┤
│ 2. Per-group exceptions           │  Specific groups can DISABLE org-on tools
├───────────────────────────────────┤
│ 3. Resolved per user              │  User keeps a tool if AT LEAST ONE of
│                                   │  their groups still allows it
└───────────────────────────────────┘
```

The rule for layer 3 is **enable wins**: if a user is in two groups, one disabling Mail and one not, the user gets Mail. Disabling a tool for a person means disabling it in *every* group they belong to.

## Org-wide

A grid of checkboxes, one per integration. Click **Save** to store the selection; it becomes the default for every member unless a group exception applies.

| Integration | What it covers |
|-------------|----------------|
| Files & WebDAV | List, search, read, upload and share files |
| Calendar | CalDAV events |
| Contacts | CardDAV contacts |
| Deck | Boards, stacks, cards, labels, comments |
| Mail | Read and send mail through Nextcloud Mail |
| Notifications | List and dismiss notifications |
| Talk | Chat rooms, messages, reactions |
| Tasks | VTODO tasks via CalDAV |
| Notes | Plain-text and Markdown notes |
| Activity | Read-only feed of recent file changes, shares, mentions |
| Tables | Tables, columns and rows |
| Forms | Forms and their submissions |
| Teams | Teams/Circles: list, create, manage members, share with a team |
| User Status | Get, set and clear availability and custom message |

## Per-group exceptions

One row per group (Nextcloud-synced and native). Expand a group and tick the tools to **disable** for its members; the row shows a **{n} disabled** count. Groups inherit the org-wide setting unless something is ticked.

If no Nextcloud groups are listed, none are synced yet. Sync runs automatically every 6 hours, or use **Sync now** in **Settings → Organisation → Nextcloud Sync**.

### Walkthrough: disable Mail for interns

1. Go to **Settings → Organisation → Integrations → Settings**.
2. In **Per-group exceptions**, expand the `interns` group.
3. Tick **Mail**.

Effect: members of `interns` lose Mail, **unless** they are also in another group that does not disable it. Enable wins. To remove Mail from a person completely, disable it in every group they belong to. Design groups so that people sit in one "feature tier" group where you can.

## Edge cases

| Situation | Behaviour |
|-----------|-----------|
| User belongs to no groups | Org-wide setting applies. |
| Org has the integration off | It is off for everyone; group exceptions are moot for that tool. |
| Group is deleted | Its exception list disappears; members may regain access. |

## Per-tool exceptions

If you need finer control than per integration (for example "Sales can read Mail but not send"), do it at the agent level: build an agent with `nextcloud_mail_search` and `nextcloud_mail_read` enabled but not the compose and send tools, then share that agent with the Sales group.

## Where it is stored

The org-wide list sits on the organisation (`enabledIntegrations`); each group carries its own `disabled_integrations` list. The resolution runs on every chat turn, so no restart is needed.

## Related

- [Connector → Permissions & scopes](Permissions-and-access-scope): what each scope grants.
- [Integrations → catalog](Integrations): all available integrations.
- [Integrations → Nextcloud Files](Nextcloud-Files-and-WebDAV) and its sibling pages.
