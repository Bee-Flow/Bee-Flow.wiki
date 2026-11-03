# Users & groups

Multiple users and groups are available on every licence.

Two places manage people:

- **Settings → Organisation → Users & Groups**: for organisation admins, scoped to their own organisation. Tabs: **Users**, **Groups**, **Roles**.
- **Admin → Security → Users**: for platform admins, across all organisations. Tabs: **Users**, **Organizations**, **Nextcloud**, **Groups**, **Roles**, **Permissions** (a platform admin who belongs to an organisation also gets **My Organization**).

## Users tab (organisation admins)

Titled **Organisation Members**. Each row shows the avatar, name, role badge, e-mail, group chips and the member's AI cost over the last 30 days. Filters above the list narrow it by role, group and more.

| Action | Effect |
|--------|--------|
| Change role (pencil icon) | Pick User or one of the organisation roles. A change that would leave the organisation without an administrator is refused. Removing your own admin rights asks for confirmation first. |
| Group popover | Add the member to, or remove them from, groups. |
| **Approve** / **Reject** | For members who are **Pending** (see [Auto-approve](#auto-approve)). |
| **Invite User** | E-mail address plus role; see [Invitations](#invitations). |

## Users tab (platform admins)

**Admin → Security → Users** lists every user and adds:

| Action | Effect |
|--------|--------|
| **Add user** | Create an account with username, display name, e-mail, password, organisation, organisation role and groups. |
| Edit | Change those fields, including the organisation assignment. Only a platform admin can move a user to another organisation. |
| **Reset 2FA** | Clears the user's two-factor enrolment. Their authenticator and recovery codes stop working and they enrol again at the next sign-in. |
| **Delete** | Removes the account. It cannot be restored. The last organisation admin of an organisation that still has other members cannot be deleted. |

## Invitations

1. Click **Invite User**.
2. Enter the e-mail address and a role, then **Send**.
3. Bee Flow sends the invitation. If no mail could be sent, **Copy invite link** gives you the link to pass on yourself.
4. Open invitations are listed under **Pending Invitations** and can be revoked.

If your licence has a user limit, inviting beyond it is refused and the form offers **View plans & upgrade**.

## Auto-approve

When the organisation's sign-in method is an external provider (Google or Microsoft), the Users tab shows **Auto-approve users from trusted domains**. On: users with a matching e-mail domain are added automatically with default permissions. Off: they are added as **Pending** and wait for **Approve** or **Reject**. The trusted domains are set under **Sign-in Method → Allowed Domains** (see [Organisation settings](Organisation-settings#sign-in-method)).

## Groups tab

Groups are the unit for access: which features and integrations a member has ([Beta features](Beta-features#grants)), agent visibility and the Nextcloud tool exceptions in [Nextcloud integrations](Nextcloud-integrations).

| Action | Effect |
|--------|--------|
| **Create New Group** | Name and optional description. A native Bee Flow group. |
| Edit group settings | Change the description and the **Group Role**: all members of the group inherit that role. |
| Add / remove members | Search users to add, or **Remove from group**. |
| Delete group | Removes the group and what it granted. Members keep access that comes through other groups. |

Groups that come from Nextcloud or Azure AD are marked **Managed**; they are kept in sync from their source (the card shows **Last synced**), so manage membership there. A group marked **System** cannot be edited here.

## Roles tab

**Organisation Roles** lists the six roles and what each grants. Assign them on the Users tab.

| Role | Intended for |
|------|--------------|
| Organisation Admin | Full control of the organisation: users, groups, permissions, Privacy Shield and agents. |
| Data Protection Officer | Compliance Center and Usage & Monitoring without full admin rights. |
| ISMS Internal Auditor | Independent internal auditor for ISO 27001 (clause 9.2): reviews evidence and records findings. |
| Agent Admin | Create and manage all agents, published and draft. |
| Agent Editor | Create agents and edit published ones, but not other people's drafts. |
| Member | Basic access, including datatables shared with them. |

An organisation admin can switch some of the permissions of a role on or off; the editor only offers permissions the server allows the organisation to change.

## Nextcloud sync

For organisations bound to a Nextcloud instance, users and groups are mirrored from Nextcloud. The panel is **Settings → Organisation → Nextcloud Sync** (visible to organisation admins of Nextcloud-bound organisations, and to platform admins).

Real-time Nextcloud events are the primary path. A backstop job (`server/jobs/ncSyncBackstop.js`) runs a full diff every 6 hours per organisation to catch missed events. It skips organisations that synced through a webhook in the last 30 minutes, and backs off for 24 hours (7 days for failures retrying cannot fix) after a failed sync. A manual **Sync now** in the panel is never blocked by that back-off.

## Signup

- **Bee Flow Cloud**: platform admins control signup under **Admin → Subscriptions → Access** (**Access Control**): organisation signups, consumer signups, **Waitlist mode** (new registrations wait in the **Waitlist queue** for **Approve** or **Reject**; invited users skip it), allowed login methods, e-mail verification and MFA for password accounts. A connector-only mode blocks all web signups.
- **Self-hosted**: web signup is off unless `ALLOW_SIGNUPS=true`. When the variable is `false`, it overrides the toggles. Invitations always work.

## Privacy

User profile fields are stored in Postgres. E-mail and display name are visible to other members in pickers (for example when sharing an agent). Group membership is visible to organisation admins.

## Right to erasure (GDPR)

Deleting a user (platform admin, **Admin → Security → Users**) removes the account permanently. Data-subject requests from people without an account go through the public request form and the DSR inbox; see [Audit & compliance](Audit-and-compliance).
