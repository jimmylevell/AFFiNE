# About AFFiNE
AFFiNE self-hosted container definition with its own PostgreSQL and Redis.

## Frameworks used
- AFFiNE
- PostgreSQL (with pgvector extension)
- Redis

# Docker image details
- ghcr.io/toeverything/affine:stable, port 3010 (behind Traefik, not published on the host)
- pgvector/pgvector:pg16
- redis:8

# Deployment
## Once, before the first deployment
On the swarm manager:
```bash
sudo mkdir -p /srv/docker/affine/storage /srv/docker/affine/config /srv/docker/affine/database
openssl rand -hex 32 | tr -d '\n' | docker secret create affine_db_password -
```

## General
Services: affine, affine-postgres, affine-redis
Access URL: affine.app.levell.ch
The database migration runs at every start of the affine service.

## Attached Networks
- traefik-public - access to reverse proxy
- affine - internal network of this stack

## Attached volumes
- /srv/docker/affine/storage: file uploads
- /srv/docker/affine/config: AFFiNE configuration and private key
- /srv/docker/affine/database: PostgreSQL data

## Secrets
- affine_db_password: database password

# Authentication
Configured through AFFiNE application. The first account that is created becomes the administrator.
