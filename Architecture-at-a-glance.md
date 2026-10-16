# Architecture at a glance

Bee Flow is a small set of services: the web app and the server, backed by Postgres and Redis, with optional sidecars for personal-data detection and topic classification. A Nextcloud connector links it to your Nextcloud, and every request passes through the tenant boundary where Privacy Shield and the audit log live. This map shows how the pieces fit together.

![Map of the Bee Flow architecture](images/bee-flow-architecture-map.png)

- [Download the architecture map as a PDF](https://raw.githubusercontent.com/wiki/Bee-Flow/Bee-Flow/files/bee-flow-architecture.pdf)
- [Read the full architecture reference](Reference-Architecture)
