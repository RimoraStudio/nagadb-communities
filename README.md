<p align="center">
  <img src="https://raw.githubusercontent.com/RimoraStudio/nagadb-communities/main/docs/logo.png" alt="NagaDB" width="120" />
</p>

<h1 align="center">NagaDB</h1>

<p align="center">
  A multi-tenant control plane for your databases. Self-hosted community edition<br/>
  distributed as a single Docker image — source available under BSL to commercial users.
</p>

<p align="center">
  <a href="https://github.com/RimoraStudio/nagadb-communities/releases"><img src="https://img.shields.io/github/v/release/RimoraStudio/nagadb-communities" /></a>
  <img src="https://img.shields.io/badge/engines-PostgreSQL%20%C2%B7%20MySQL%20%C2%B7%20MariaDB-336791" />
  <img src="https://img.shields.io/badge/docker-ghcr.io-blue" />
</p>

---

## Quickstart

```bash
curl -O https://raw.githubusercontent.com/RimoraStudio/nagadb-communities/main/docker-compose.yaml
NAGADB_SECRET_KEY=$(openssl rand -hex 32) docker compose up -d
```

Open `http://localhost:4100` — sign up, and the first registered user becomes
the platform admin (`/admin`).

Or run directly:

```bash
docker run -d --name nagadb \
  -p 4100:4100 \
  -e NAGADB_SECRET_KEY="$(openssl rand -hex 32)" \
  -e NAGADB_EDITION=community \
  -v nagadb-data:/data \
  ghcr.io/rimorastudio/nagadb:latest
```

## What you get

- Register and operate PostgreSQL, MySQL, and MariaDB servers
- One-click databases, physical branching, per-table grants, managed DB users
- SQL workbench (tabs, autocomplete, EXPLAIN plans, saved queries, CSV/JSON export)
- Table browser + designer, objects browser (views/functions/triggers)
- Imports (`pg_dump`/`mysqldump` pipelines, CSV/JSON uploads), on-demand + scheduled backups
- SSH host provisioning — point it at a VM, get a managed Postgres
- Multi-org RBAC, scoped API keys, audit log, notifications
- Platform admin console (`/admin`) — users, orgs, maintenance mode

## Configuration

All configuration is via environment variables — see `.env.example` for the full
list. Essentials: `NAGADB_SECRET_KEY` (auto-generated if unset), `NAGADB_EDITION=community`,
optional `BACKUP_OFFLOAD_CMD` for offsite backups.

If `NAGADB_ADMIN_KEY` is unset, first boot generates a bootstrap key and saves it
to `/data/nagadb-admin.key`; it is never printed to logs. Retrieve it securely,
then set `NAGADB_ADMIN_KEY` and remove the file.

Community installations check GitHub Releases for a newer stable version and show an update
notice in the app. The check is cached and best-effort; it never installs or restarts anything.
Set `NAGADB_UPDATE_CHECK=0` to disable it. To upgrade, review the linked release notes and
update the Docker image using your deployment platform.

The compose file pins `NAGADB_VERSION` to the release it was downloaded with, so
`docker compose pull` will not move it. Set `NAGADB_VERSION=latest` (or the new tag)
in `.env` and run `docker compose pull && docker compose up -d`. Platforms such as
Coolify keep their own copy of the compose file — edit the image tag there and redeploy.

## Releases

The root `package.json` version is the product version and must match the release tag without
the `v` prefix (for example, version `1.11.7` is released as tag `v1.11.7`). Update the
workspace package versions to match, then tag and push. CI rejects a tag that doesn't match
the root version and embeds that version in the image for the app's version display and update
check.

## Support & license

- Issues and feature requests: use GitHub Issues on this repo.
- Security reports: see `SECURITY.md`.
- The image is free for self-hosted/internal use. Source access and hosted-SaaS
  rights are available under a commercial license — see `LICENSE`.
