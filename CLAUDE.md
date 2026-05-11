# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository scope

This repository defines POS infrastructure for Coolify deployment:

- PostgreSQL database
- SeaweedFS file/object storage with filer + S3 gateway

It is an infra repo, not the POS application codebase.

## Common commands

Inspect repo state:

```bash
git status --short
find . -maxdepth 4 -type f | sort
```

Create local env file:

```bash
cp .env.example .env
```

Validate Compose config:

```bash
docker compose --env-file .env config
```

Start infra services:

```bash
docker compose --env-file .env up -d postgres seaweed-master seaweed-volume seaweed-filer seaweed-s3
```

Check Postgres:

```bash
docker compose --env-file .env exec postgres pg_isready -U pos -d pos
```

Check SeaweedFS filer:

```bash
curl http://localhost:8888/
```

Check SeaweedFS S3 gateway:

```bash
curl http://localhost:8333/
```

View logs:

```bash
docker compose --env-file .env logs postgres seaweed-master seaweed-volume seaweed-filer seaweed-s3
```

Stop stack:

```bash
docker compose --env-file .env down
```

Remove stack and persistent volumes:

```bash
docker compose --env-file .env down -v
```

## Architecture

```text
Coolify Docker Compose resource
├── postgres
│   ├── image: postgres
│   ├── data: postgres-data volume
│   └── healthcheck: pg_isready
└── SeaweedFS
    ├── seaweed-master   -> metadata / cluster coordinator
    ├── seaweed-volume   -> file volume storage
    ├── seaweed-filer    -> filer HTTP API
    └── seaweed-s3       -> S3-compatible API
```

Internal service names used by POS app/Coolify network:

```text
postgres:5432
seaweed-filer:8888
seaweed-s3:8333
```

## Key files

- `compose.yml`: source of truth for services, volumes, healthchecks, exposed ports.
- `.env.example`: non-secret env template; Coolify env vars should mirror this.
- `README.md`: operator-facing local and Coolify instructions.

## Implementation notes

- Do not add real secrets to `.env.example` or committed files.
- Prefer env-driven settings in `compose.yml` so Coolify can inject runtime values.
- Keep Postgres and SeaweedFS data on named persistent volumes.
