# LinkedIn

Post to LinkedIn from chat. The assistant drafts the post, you approve it, and Bee Flow publishes it on your own profile.

## Setup

An administrator sets up the LinkedIn app once. Each user then connects their own account.

1. Create a LinkedIn Developer App at [https://www.linkedin.com/developers/apps](https://www.linkedin.com/developers/apps) and enable **Share on LinkedIn** and **Sign In with LinkedIn using OpenID Connect**.
2. Add the redirect URI `https://your-host/api/integrations/linkedin/callback`.
3. In Bee Flow, go to **Admin → Integrations → LinkedIn Configuration**, enter the client id and secret and save. They are stored as encrypted secrets. As a fallback the server also reads `LINKEDIN_CLIENT_ID` / `LINKEDIN_CLIENT_SECRET` from the environment (the names have no `OAUTH_` prefix).
4. Each user clicks **Connect LinkedIn** under **Settings → Connections → LinkedIn** and consents.

## Scopes

| Scope | Purpose |
|-------|---------|
| `openid` | Sign-in with OpenID Connect |
| `profile` | Name and member ID of the connected user |
| `w_member_social` | Publish posts as the user |

## Tools

| Tool | Purpose |
|------|---------|
| `linkedin_create_post` | Draft a post (up to 3,000 characters). The draft appears in the conversation as a card awaiting approval; nothing is published until you approve it. |

The integration only posts. It cannot read profiles, feeds or messages of anyone.

## Use cases

- "Write a LinkedIn post announcing our new office."
- "Turn this release note into a short post and let me review it."

## Privacy

The access token is stored per user and encrypted at rest. Only the approved post text is sent to LinkedIn.
