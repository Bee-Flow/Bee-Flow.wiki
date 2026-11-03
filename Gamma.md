# Gamma

[Gamma](https://gamma.app) generates presentations, documents, web pages and social posts from a prompt. Bee Flow's Gamma integration lets the assistant start a generation and hand you the result.

## Setup

1. In Gamma, open `gamma.app/settings` and create an API token.
2. In Bee Flow, go to **Settings → Connections → Gamma**, paste the key and save.

The key is stored per user and encrypted at rest. Each user connects their own Gamma account, or uses a connection that someone lent to them.

## Tools

| Tool | Purpose |
|------|---------|
| `gamma_create_presentation` | Start a new Gamma (presentation, document, webpage or social post) from text. Options include the text mode (generate, condense, preserve), number of cards, language, audience, tone, theme, folder, image source and an export to PDF, PPTX or PNG. |
| `gamma_create_from_template` | Start a new Gamma from an existing Gamma used as a template (its ID or `gamma.app/docs` URL) with new content. |
| `gamma_revise_as_new` | Create a revised copy from content you supply plus edit instructions. |
| `gamma_get_generation_status` | Check a generation by ID and get its `gammaUrl` and, when requested, the export URL. |
| `gamma_list_themes` | List the themes of the workspace, to pick a `themeId`. |
| `gamma_list_folders` | List the folders you can use, to pick `folderIds`. |

Gamma's API cannot edit an existing item in place and cannot read the content of an existing Gamma. To change a deck, the assistant creates a new revised one with `gamma_revise_as_new`, from content you provide.

A generation returns an ID quickly. The assistant checks it with `gamma_get_generation_status` unless it was asked to wait for completion.

## Use cases

- "Build a 10-slide pitch from this product brief."
- "Create a new deck in the style of this Gamma template, with these figures."
- "Export the quarterly review as PDF."

## Preview pane

When a Gamma is created, the chat opens a Gamma preview panel next to the conversation. The Gamma is made externally viewable by default so it can be embedded there; the assistant can leave it private when asked.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Gamma API key not configured` | No key saved | Add it under **Settings → Connections → Gamma**. |
| `Gamma API error 401` | Key invalid or revoked | Create a new token in Gamma and save it again. |
| `Gamma API error 429` | Gamma's per-account limit | Wait and retry. |
| Template not accepted | The ID taken from the URL is not the template's `gammaId` | Copy the exact template ID from Gamma. The template must have exactly one page. |
