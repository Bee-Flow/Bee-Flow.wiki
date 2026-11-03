# First-run wizard

The first time an organisation admin opens Bee Flow from Nextcloud, a 5-step setup wizard runs. It saves the organisation's first defaults so other users land on a working chat instead of an empty config screen. Until the admin finishes it, other users see a "Setup in progress" screen.

If you reach a step that doesn't match what you see in the UI, your version is newer than this page — the field meanings still apply.

## Step 1 — Welcome

Confirms the organisation and the administrator account the wizard is configuring. No input is needed.

## Step 2 — Organisation details

Tell Bee Flow about your organisation. Fields are pre-filled with what Nextcloud already knows; only the **Organisation name** is required. The rest is optional and editable later:

- Billing email
- Tagline
- Phone and website
- Address
- Chamber of Commerce (KVK) number and VAT number

## Step 3 — Nextcloud user sync

Choose which Nextcloud users get a Bee Flow account.

| Mode | Behaviour | When to pick |
|------|-----------|--------------|
| **Everyone in Nextcloud** | Every Nextcloud user gets a Bee Flow account when they first click the icon, and stays in sync as users are added or removed. | Smaller teams; you want everyone in scope by default. |
| **Only specific groups** | Only members of the groups you pick (at least one) are mirrored. | Larger organisations; you want to opt in groups gradually. |
| **Manual only** | Nobody is mirrored automatically. You invite people one by one in the admin area. | Pilot installs; tightly controlled rollouts. |

Two more settings sit on the same step:

- **Excluded groups** — members of these groups are never mirrored. The group `admin` is excluded by default.
- **New user default status** — **Active immediately** (recommended for most teams) or **Pending approval**, where an admin reviews each new user.

What "sync" does: it creates a Bee Flow user for each Nextcloud user in scope and mirrors the email address, display name and groups. A background sync runs automatically every 6 hours. You can also run it at any time with **Sync now** under **Settings → Organisation → Nextcloud Sync**, where you can change the mode later.

Which Nextcloud apps (Files, Mail, Calendar, Talk, ...) the assistant may use is configured outside the wizard, under **Nextcloud integrations** in the integration settings. Any group can have integrations disabled for its members; a user keeps access if **any** of their groups still allows it. [Read more](Nextcloud-integrations).

## Step 4 — Privacy Shield

The Privacy Shield scans every message for sensitive data before it reaches the language model. The wizard sets the organisation's starting configuration:

- **Enable Privacy Shield** — on by default. Detection runs locally, in-process, with no third-party service.
- **Action on detection:**
  - **Block the message** — reject it and ask the user to rephrase. Available from Free.
  - **Tokenize & round-trip** — replace each match with a placeholder such as `[email_1]` before sending, and restore the original in the reply, only on your screen. Available from Pro. This is the default choice in the wizard.
- **Categories to detect** — at least one must stay ticked: Names, Email addresses, Phone numbers, Physical addresses, Date of birth, Bank account numbers, URLs and API keys / secrets. Names, email addresses, phone numbers, physical addresses and bank account numbers are ticked by default.

See [Privacy Shield](Privacy-shield) for the full mechanism.

## Step 5 — You're ready

A summary of your choices (organisation, deployment, sync mode, Privacy Shield). Choose **Finish setup** to save everything in one go. A note on this step points to **Settings → Organisation → License & Usage**, where the licence key is managed; the wizard itself does not ask for one. See [Applying a licence key](Applying-a-licence-key).

## After the wizard

The wizard closes and Bee Flow opens. Other users in the chosen sync scope sign in with their Nextcloud account and land directly on chat — the wizard never runs for non-admins.

You can change every choice later under **Settings → Organisation**.
