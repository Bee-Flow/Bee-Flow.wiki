# 0013: The documentation is published to the GitHub wiki

**Status:** accepted, in effect. **See:** `scripts/wiki/build-wiki.mjs`,
`.github/workflows/wiki.yml`, the `docs` job in `ci.yml`.

## Context

The documentation was a Docusaurus site at docs.beeflow.ai, deployed by a workflow that
had stopped running, so the published site fell months behind the Markdown. It also
carried its own dependency tree, a typecheck, a browser CMS and a Cloudflare worker for
that CMS. The GitHub wiki next to the code needs none of that, and readers already find
the project on GitHub.

## Decision

The Markdown stays in `docs/docs/`, ordered by `docs/sidebars.ts`, and changes through pull
requests like code. `scripts/wiki/build-wiki.mjs` converts it into the wiki's flat layout
(one page per document, `_Sidebar.md`, `_Footer.md`, `Home.md`). The `docs` job in `ci.yml`
runs that conversion on every pull request and fails on a broken link, a sidebar entry without
a page or a plan price. `wiki.yml` runs it on main and pushes the result to the wiki.
docs.beeflow.ai is switched off.

## Consequences

- The wiki is generated. An edit made in the browser is overwritten by the next push to
  main; edit `docs/docs/` instead.
- A link always resolves: the converter maps every link between documents to a wiki page
  name, and links to files outside `docs/docs/` to the file on GitHub.
- The wiki has no versions and no search beyond GitHub's own. For a self-hosted install
  that is not on the latest release, the Markdown at its release tag is the matching text.
- Links to docs.beeflow.ai in released clients and in copies of `selfhost.sh` that are
  already installed no longer resolve.
