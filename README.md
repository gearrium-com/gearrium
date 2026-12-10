# Gearrium

## What is Gearrium

Gearrium — the data-tables business OS. Spreadsheet-simple, database-true: forms, automations, portals, MCP/AI. Cloud or free self-host via Docker.

Gearrium gives a team one place to model its data and then put that data to work:

- **Data tables** — relational tables with typed fields, links, and views, edited like a spreadsheet.
- **Forms** — collect structured input straight into your tables.
- **Automations** — trigger actions and notifications when records change.
- **Portals** — share curated, access-controlled views with people outside the team.
- **MCP / AI** — connect assistants and agents to your tables through the Model Context Protocol.

## Community vs Standard

| | **Community** | **Standard** |
|---|---|---|
| Price | Free | Paid |
| Who builds it | Open packaging, community-visible | Built by the vendor release pipeline |
| Editing seats | 10 editing seats per account | According to your plan |
| Sign-up | Invitation-only | According to your plan |
| Platform billing | None | Included |
| Vendor Builder | Not included | Included |

**Community** is the free edition. It ships as open packaging: the deployment manifests, container definitions, and documentation are public, so you can read exactly what runs, self-host it, and pin versions. Community accounts get 10 editing seats, sign-up is invitation-only, there is no platform billing, and the vendor Builder is not part of this edition.

**Standard** is the paid line. It is built by the vendor release pipeline and includes platform billing and the vendor Builder.

## Quickstart (one command)

> **Status:** the public image publishes with the first GHCR release build (packaging repo: [`gearrium-com/gearrium-community-distroless`](https://github.com/gearrium-com/gearrium-community-distroless), release `v0.1.0`). Until that build is out, the command below is the intended path but the image tag is not yet pullable. Watch the packaging repo for `v0.1.0`.

```bash
docker compose -f docker-compose.ghcr.yml up -d
```

The compose file runs the image `ghcr.io/gearrium-com/gearrium-community-distroless:latest-community`. For a reproducible deployment, pin the version tag instead of `latest-community`.

## Documentation

- Product and self-hosting docs: <https://doc.gearrium.com>
- Packaging, images, and release notes: <https://github.com/gearrium-com/gearrium-community-distroless>
- Questions and community discussion: <https://github.com/gearrium-com/gearrium/discussions>

## Contributing

This repository hosts the project front door: documentation, packaging pointers, and issue tracking. Contributions to packaging and docs are welcome. The application core is closed-source and contributions to it are not accepted — see [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License and terms

Use of Gearrium is governed by the [Terms of Use](https://www.gearrium.com/legal/terms-of-use).