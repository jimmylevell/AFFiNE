# About AFFiNE
AFFiNE self-hosted container definition. Uses the shared levell-postgres database and its own Redis.

## Frameworks used
- AFFiNE
- PostgreSQL with pgvector extension (postgres stack)
- Redis

# Docker image details
- ghcr.io/toeverything/affine:stable, port 3010 (behind Traefik, not published on the host)
- redis:8

# Deployment
## Once, before the first deployment
levell-postgres has to run with pgvector first. Then on the swarm manager:
```bash
sudo mkdir -p /srv/docker/affine/storage /srv/docker/affine/config

PW=$(openssl rand -hex 32)
printf %s "$PW" | docker secret create affine_db_password -
docker exec -i $(docker ps -q -f name=postgres_levell-postgres.1) psql -U postgres -v ON_ERROR_STOP=1 <<EOF
CREATE ROLE affine_database LOGIN PASSWORD '$PW';
CREATE DATABASE affine_database OWNER affine_database;
\connect affine_database
CREATE EXTENSION vector;
EOF
unset PW
```

## General
Services: affine, affine-redis
Access URL: affine.app.levell.ch
The database migration runs at every start of the affine service.

## Attached Networks
- traefik-public - access to reverse proxy
- levell - access to levell-postgres
- affine - internal network of this stack

## Attached volumes
- /srv/docker/affine/storage: file uploads
- /srv/docker/affine/config: AFFiNE configuration and private key

The database is part of the nightly dump of the postgres stack.

## Secrets
- affine_db_password: password of the database user affine_database

# Authentication
Configured through AFFiNE application. The first account that is created becomes the administrator.
