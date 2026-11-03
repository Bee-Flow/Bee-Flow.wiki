# Fair-code FAQ

## What is "fair-code"?

Fair-code is source code that:

- Is freely available
- Can be modified and self-hosted
- Has restrictions on commercial use by third parties

It's not OSI-approved "open source", but it preserves most of the freedoms developers care about — auditing, contributing, self-hosting.

## Which features does each licence include?

Bee Flow has four licences: Free, Starter, Pro and Enterprise. Every higher licence has the features of the ones before it. [Tiers](Tiers) lists the features per licence; for prices, see [https://beeflow.nl](https://beeflow.nl).

## What can I do?

✅ Self-host Bee Flow for your own company / non-profit / personal use, free of charge.

✅ Modify the source. Fork the repos. Submit PRs.

✅ Use it commercially **inside** your organisation — to serve your own employees / customers via your own product.

✅ Audit every line of code that runs against your data.

✅ Embed Bee Flow chat in another product you ship internally.

## What can't I do?

❌ Run Bee Flow as a paid SaaS for third parties (e.g. spinning up "Acme Bee Flow" and reselling it). Not without a commercial agreement.

❌ Use the **"Bee Flow"** name or **bee logo** on a fork — those are trademarks of Bee Flow B.V.

❌ Strip the licence headers / attribution from source files.

❌ Fork the licence text itself and call it something else.

## Why not pure AGPL or MIT?

- **MIT** would let competitors take the code and resell Bee Flow as their own SaaS — that funds nothing back into the project.
- **AGPL** requires anyone hosting a modified version to publish their changes, which scares off enterprise self-hosters who can't legally publish their internal patches.

The Sustainable Use Licence threads the needle: maximally permissive for end-users and self-hosters, narrowly restricted on third-party SaaS resale.

## Why is the connector AGPL-3.0?

The Nextcloud App Store requires AGPL for ExApps. The connector is a thin proxy and lifecycle bridge, and a separate program from the server, so the AGPL obligation does not extend to the server.

## Is the SUL OSI-approved?

No. SUL is fair-code, not OSS. We picked fair-code consciously — see "Why not pure AGPL or MIT?" above. Several other projects use the same model.

## Can I use Bee Flow inside a commercial product I sell?

✅ **Yes**, if Bee Flow runs *inside* your customer's environment (you ship them an installable that they self-host, and you charge for support / customisation). The end-user is your customer; you're not running a Bee Flow SaaS.

❌ **No**, if you stand up a single instance of Bee Flow and charge multiple unrelated customers per-seat to use it. That's resale; you need a commercial agreement.

If unsure, email [info@beeflow.nl](mailto:info@beeflow.nl) with a description and we'll respond within a couple of business days.

## Can I contribute?

Yes — bug reports, feature requests and PRs are welcome on GitHub. By submitting a contribution, you agree to license it under the same terms as the project (SUL for everything except `nextcloud-connector/`, which is AGPL).

## What about the documentation?

The documentation is Markdown in `docs/docs/` in the Bee Flow repository, published to the [GitHub wiki](https://github.com/Bee-Flow/Bee-Flow/wiki). It is covered by the repository's licence terms (see [LICENSE.md](https://github.com/Bee-Flow/Bee-Flow/blob/main/LICENSE.md)).

## Where can I see the licence text?

- Overview: [LICENSE.md](https://github.com/Bee-Flow/Bee-Flow/blob/main/LICENSE.md)
- Server and frontend: [server/LICENSE.md](https://github.com/Bee-Flow/Bee-Flow/blob/main/server/LICENSE.md)
- Connector: [nextcloud-connector/LICENSE](https://github.com/Bee-Flow/Bee-Flow/blob/main/nextcloud-connector/LICENSE)

## Can I deploy a fork under a different name?

Yes. You must rename it (drop "Bee Flow" and the bee mark) and remove our trademarks from the UI, see [TRADEMARKS.md](https://github.com/Bee-Flow/Bee-Flow/blob/main/TRADEMARKS.md). Keep the attribution in `NOTICE.md`.

## Where do I email about licensing?

[info@beeflow.nl](mailto:info@beeflow.nl) — we'll respond within 2 business days. For commercial / resale enquiries please mention your use case and expected scale.

## What happens if Bee Flow B.V. goes away?

The code is already public on GitHub. Existing self-hosted deployments keep running. Existing licence keys keep working through their `exp`; the refresh check is opt-in and a failure is non-fatal, see [Apply](Applying-a-licence-key). The trademark would need a new owner; the source can be forked under a different name.
