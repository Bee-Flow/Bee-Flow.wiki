# Editing this site

The wiki is generated. Its pages are Markdown files in
[`docs/docs/`](https://github.com/Bee-Flow/Bee-Flow/tree/main/docs/docs) in the main
repository, and a workflow publishes them to the wiki after every merge to `main`. Do not edit
a wiki page in the browser: the next publish overwrites it.

You need a free [GitHub account](https://github.com/signup). Nothing has to be installed.

## Change an existing page

1. Find the page's file under `docs/docs/`. A wiki page is named after the title of the file,
   so the wiki page `Upgrades` is `docs/docs/self-hosting/upgrades.md`.
2. Open the file on GitHub and click the pencil icon (**Edit this file**). Press `.` on any
   repository page instead if you want a full editor in the browser.
3. Make your change. The **Preview** tab shows the result.
4. Click **Commit changes**, choose **Create a new branch** and open a pull request.

The pull request runs the `Docs (wiki build)` check. It converts every page and fails on a link
to a page that does not exist, a heading anchor that does not exist, or a plan price. The wiki
updates a minute or two after the pull request is merged.

## Add a new page

1. Create a `.md` file in the folder of its section, for example
   `docs/docs/features/my-feature.md`.
2. Start it with front matter and one `#` heading:

   ```markdown
   ---
   title: My feature
   description: One sentence about what this page covers.
   ---

   # My feature
   ```

3. Add its id (the path without `.md`, here `features/my-feature`) to
   [`docs/sidebars.ts`](https://github.com/Bee-Flow/Bee-Flow/blob/main/docs/sidebars.ts) where it
   belongs. A page that is not in the sidebar is not published.

The title becomes the wiki page name: `My feature` is published as `My-feature`. Renaming a
title changes that address, so keep titles stable once a page has been linked from elsewhere.

## Writing

- Link to another page by its file path: `[Upgrades](../self-hosting/upgrades.md)`. The build
  turns it into the right wiki link and checks it.
- Link to code by its path in the repository (`../../../server/core/llm/llmClient.js`); the build
  links it to the file on GitHub.
- Callout boxes use the admonition syntax and become GitHub alerts in the wiki:

  ```markdown
  :::warning[Heads up]

  Something readers shouldn't miss.

  :::
  ```

  Available types: `note`, `tip`, `info`, `warning`, `danger`.
- Never put plan prices on a page. Name the tier and link to [beeflow.nl](https://beeflow.nl).
- No personal data in examples or screenshots: no real names, e-mail addresses or customer
  text.

## Building it yourself

From the repository root:

```bash
node scripts/wiki/build-wiki.mjs --out /tmp/wiki
```

This writes the wiki into `/tmp/wiki` and prints every broken link. The workflow that publishes
the wiki is `.github/workflows/wiki.yml`, and the converter's rules are in the header of
`scripts/wiki/build-wiki.mjs`.
