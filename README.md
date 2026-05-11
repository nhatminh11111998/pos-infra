# pos-infra

Infrastructure stack for POS deployment on Coolify.

Services:

- PostgreSQL: relational database
- SeaweedFS: object/file storage with filer + S3 gateway

## Files

```text
compose.yml    # Coolify/Docker Compose stack
.env.example   # non-secret env template
CLAUDE.md      # Claude Code repo guidance
```

## Local usage

Copy env template:

```bash
cp .env.example .env
```

Edit `.env` and set real secrets before non-local use.

Validate Compose config:

```bash
docker compose --env-file .env config
```

Start services:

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

Stop and remove persistent volumes:

```bash
docker compose --env-file .env down -v
```

## Coolify deployment

1. Create a Coolify Docker Compose resource from this repo.
2. Use `compose.yml` as the compose file.
3. Configure env vars from `.env.example` in Coolify.
4. Replace `POSTGRES_PASSWORD` with a generated secret.
5. Keep Postgres and SeaweedFS volumes persistent.
6. Expose only endpoints the POS app needs:
   - Postgres: internal network only by default
   - SeaweedFS filer: `8888` only if direct filer access is required
   - SeaweedFS S3: `8333` if POS app uses S3-compatible storage

Internal service names for app config:

```text
Postgres:   postgres:5432
Filer:      seaweed-filer:8888
S3 gateway: seaweed-s3:8333
```
