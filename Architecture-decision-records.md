# Architecture decision records

A decision record states one choice: the situation that forced it, the choice itself,
and its consequences, the unwelcome ones included. The records here are retrospective:
the decisions were in effect before they were written down, and each one points at the
code or the check that enforces it. A record is never edited to say something else; a
decision that changes gets a new record that supersedes the old one.

| Record | Decision |
|---|---|
| [0001](0001-The-server-stays-JavaScript-typed-with-JSDoc) | The server stays JavaScript; types are JSDoc, checked per file at rising levels |
| [0002](0002-Quality-is-kept-by-ratchets) | Quality is kept by ratchets: budgets that may only go down |
| [0003](0003-One-adapter-per-provider-one-for-all-self-hosted-runtimes) | One adapter per LLM provider, one adapter for every self-hosted runtime, pricing on the stored provider type |
| [0004](0004-Two-context-management-mechanisms-lossless-by-default) | Two context-management mechanisms: lossless by default, lossy compaction opt-in |
| [0005](0005-Generated-copies-never-hand-copies) | Generated copies, never hand copies |
| [0006](0006-The-desktop-client-loads-the-SPA-from-the-server) | The desktop client loads the SPA from the server; IPC trust comes from the sender's URL |
| [0007](0007-Personal-data-leaves-Bee-Flow-by-e-mail-only) | Personal data leaves Bee Flow by e-mail only; outbound payloads are built from allow-lists |
| [0008](0008-Licence-keys-are-verified-here-and-issued-elsewhere) | Licence keys are verified here and issued elsewhere |
| [0009](0009-One-built-in-platform-operator-account-by-fixed-id) | One built-in platform-operator account, by fixed id, in one module |
| [0010](0010-Release-notes-live-on-GitHub-Releases) | Release notes live on GitHub Releases; the repository keeps no changelog file |
| [0011](0011-Tests-live-next-to-the-source-and-run-one-file-per-process) | Tests live next to the source and run one file per process |
| [0012](0012-Every-route-declares-its-gate-tenant-isolation-is-tested-by-matrix) | Every route declares its gate; tenant isolation is tested by matrix |
| [0013](0013-The-documentation-is-published-to-the-GitHub-wiki) | The documentation is written in the repository and published to the GitHub wiki |
