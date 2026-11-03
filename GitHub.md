# GitHub

Bee Flow connects to GitHub with a personal access token. There is no GitHub OAuth app flow: no authorisation callback is served and no OAuth client id or secret is configured.

## Setup (personal access token)

1. Create a token at `github.com/settings/tokens` with the **repo** scope.
2. In Bee Flow, go to **Settings → Connections → GitHub**, paste the token and save. Bee Flow checks it against GitHub and shows the connected username.

The token is stored per user and encrypted at rest. To disconnect, use the disconnect button on the same row.

## Tools

| Tool | Purpose |
|------|---------|
| `github_list_repos` | List your repositories, optionally filtered by name, with language, stars, update date and visibility. |
| `github_get_repo` | Details of one repository: description, language, stars, forks, default branch, recent activity. |
| `github_create_repo` | Create a new repository for the connected user (public or private, optionally with a README). |
| `github_list_branches` | List the branches of a repository. |
| `github_list_contents` | List the files and folders in a directory of a repository. |
| `github_get_file` | Read a file from a repository, on the default branch or a named branch. |

The integration reads repositories and creates new ones. It does not open issues or pull requests and has no code search.

## Use cases

- "List my repositories updated this month."
- "Show the README of `owner/repo` and the folders in `docs/`."
- "Create a private repository called `meeting-notes` with a README."

## Compliance evidence

The Compliance Center (Enterprise) has its own GitHub evidence connector that reads repository security posture: Dependabot alerts, branch protection, secret scanning, merged pull request reviews and CI results. It reads only counts and flags, never code. It uses a token with these permissions on the repositories you monitor: Metadata, Dependabot alerts, Administration, Pull requests and Actions, all read-only.

## Privacy

File contents returned by `github_get_file` are tool results and flow through the [Privacy Shield](Privacy-shield). Custom data types (for example project codenames) are particularly useful here.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `A GitHub personal access token is required.` | Empty token field | Paste the token. |
| `404 Not Found` on a private repository | The token's user has no access to it | Ask the owner to add the user. |
| `403` on a repository | The token lacks the `repo` scope | Create a token with the `repo` scope and save it again. |
