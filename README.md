# Metabase on dash.gravvisoft.com (Traefik + Docker)

This repo runs Metabase behind Traefik at:

- **https://dash.gravvisoft.com**

It uses an external Docker network named **proxy-net** so Traefik can route traffic to the container.

## Prereqs

- Traefik is already running and attached to the external docker network: `proxy-net`
- Traefik has entrypoints `web` (80) and `websecure` (443)
- Traefik uses a certresolver named `letsencrypt`

## Setup

1) Create `.env` from the example:

```bash
cp .env.example .env
```

Set a strong password for `POSTGRES_PASSWORD` / `MB_DB_PASS`.

2) Start Metabase:

```bash
docker compose up -d
```

3) Open Metabase:

- https://dash.gravvisoft.com

Complete the setup wizard.

## Connect Metabase to your analytics Postgres (Neon)

In Metabase:

- **Admin** → **Databases** → **Add database**
- Choose **PostgreSQL**
- Paste your Neon connection info (recommended: a read-only DB user)

## Notes

- `metabase-db` is Metabase's *application database* (stores users, questions, dashboards).
- Your analytics database (Neon/Postgres) is separate and is added as a data source inside Metabase.
