# Endpoint reference

Every route the server mounts, 1847 in all, read from the running app rather than written by hand. 1029 of them declare a request schema (body, query or path parameters), shown below as fields; the other 818 say "No request schema". The same data as an OpenAPI 3.1 document: [openapi.json](https://github.com/Bee-Flow/Bee-Flow/blob/main/docs/static/openapi.json).

## How to read it

- **Access** lists what the middleware chain demands: a signed-in user, a permission, a licence feature, a capability, or a named middleware such as `requireAdmin`. A handler can check more inside its body. A route that says "no gate in the middleware chain" is decided by its handler: it checks the session itself, or it is public (login, health, a webhook that verifies a signature).
- Browsers authenticate with a session cookie; scripts and the Nextcloud connector send a signed bearer JWT. See [Authentication](Authentication).
- "No request schema" means the route does not use `validate(...)`; it may still read a body or query by hand.
- Responses are not described: the code does not declare them. Errors use the [common JSON format](API#error-format).
- The opt-in MCP endpoints under `/mcp` are listed too; each is mounted only when its flag is set on the server.

## Areas

| Area | Routes | With a request schema |
|------|-------:|----------------------:|
| [`/agents`](Endpoint-reference-agents) | 76 | 56 |
| [`/ai`](Endpoint-reference-ai) | 129 | 58 |
| [`/api/admin`](Endpoint-reference-api-admin) | 34 | 18 |
| [`/api/automation`](Endpoint-reference-api-automation) | 151 | 71 |
| [`/api/branding`](Endpoint-reference-api-branding) | 10 | 2 |
| [`/api/cms`](Endpoint-reference-api-cms) | 81 | 37 |
| [`/api/compliance`](Endpoint-reference-api-compliance) | 114 | 65 |
| [`/api/cowork`](Endpoint-reference-api-cowork) | 10 | 6 |
| [`/api/datatables`](Endpoint-reference-api-datatables) | 47 | 33 |
| [`/api/dsr`](Endpoint-reference-api-dsr) | 14 | 8 |
| [`/api/icons`](Endpoint-reference-api-icons) | 12 | 7 |
| [`/api/integrations`](Endpoint-reference-api-integrations) | 54 | 26 |
| [`/api/kb`](Endpoint-reference-api-kb) | 43 | 27 |
| [`/api/languages`](Endpoint-reference-api-languages) | 27 | 11 |
| [`/api/mcp-library`](Endpoint-reference-api-mcp-library) | 13 | 8 |
| [`/api/notebooks`](Endpoint-reference-api-notebooks) | 35 | 21 |
| [`/api/org-privacy-shield`](Endpoint-reference-api-org-privacy-shield) | 10 | 6 |
| [`/api/organizations`](Endpoint-reference-api-organizations) | 12 | 8 |
| [`/api/playbooks`](Endpoint-reference-api-playbooks) | 14 | 0 |
| [`/api/projects`](Endpoint-reference-api-projects) | 143 | 97 |
| [`/api/skills`](Endpoint-reference-api-skills) | 15 | 15 |
| [`/api/step`](Endpoint-reference-api-step) | 11 | 5 |
| [`/api/stripe`](Endpoint-reference-api-stripe) | 12 | 5 |
| [`/api/studio-apps`](Endpoint-reference-api-studio-apps) | 75 | 39 |
| [`/api/studio-documents`](Endpoint-reference-api-studio-documents) | 58 | 29 |
| [`/api/subscriptions`](Endpoint-reference-api-subscriptions) | 31 | 20 |
| [`/api/support`](Endpoint-reference-api-support) | 44 | 25 |
| [`/api/support-inbox`](Endpoint-reference-api-support-inbox) | 35 | 16 |
| [`/api/transcriptions`](Endpoint-reference-api-transcriptions) | 32 | 32 |
| [`/api/usage`](Endpoint-reference-api-usage) | 45 | 45 |
| [`/api/webpages`](Endpoint-reference-api-webpages) | 51 | 46 |
| [`/api/webpages-preview`](Endpoint-reference-api-webpages-preview) | 18 | 3 |
| [`/auth`](Endpoint-reference-auth) | 171 | 75 |
| [Other endpoints](Endpoint-reference-other) | 220 | 109 |
| **Total** | **1847** | **1029** |
