# n8n Lab

> From zero to n8n in 2 minutes. Clone, `docker compose up`, done. Your workflows persist across restarts.

A simple, self-hosted [n8n](https://n8n.io) lab environment for learning, building, and testing automation workflows. Workflows and credentials are stored in a Docker volume, so they survive `docker compose down` and `stop`.

[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)](https://www.docker.com/)
[![n8n](https://img.shields.io/badge/n8n-self--hosted-EA4B71?logo=n8n)](https://n8n.io/)

## Features

- **One command start** — `docker compose up -d` and open your browser
- **Persistent workflows** — stored in a named volume; survive restarts and `docker compose down`
- **Zero database setup** — uses n8n's built-in SQLite (no extra container)
- **Pin any version** — reproducible labs via `N8N_VERSION` in `.env`
- **File access node-ready** — a shared `./local-files` folder mounted into n8n at `/files`

## Quick Start

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) 20.10+ and Docker Compose v2+
- 2GB free RAM, 2GB free disk

Verify:

```bash
docker --version
docker compose version
```

### Run

```bash
# 1. Clone
git clone <your-repo-url> n8n-lab
cd n8n-lab

# 2. Create your config from the template
cp .env.example .env

# 3. (Recommended) set a stable encryption key — keep it forever
#    so saved credentials remain readable after restarts
sed -i "s/^N8N_ENCRYPTION_KEY=.*/N8N_ENCRYPTION_KEY=$(openssl rand -hex 32)/" .env

# 4. Start
docker compose up -d
```

Open **http://localhost:5678** and create your owner account on first launch.

## Daily Usage

```bash
docker compose up -d        # start (background)
docker compose logs -f n8n  # follow logs
docker compose stop         # stop, KEEP data
docker compose down         # remove containers, KEEP data (volume stays)
docker compose pull         # fetch newer image (after bumping N8N_VERSION)
```

> ⚠️ `docker compose down -v` deletes the `n8n_data` volume and **all your workflows**. Don't run it unless you want a clean slate.

## How Persistence Works

Everything n8n needs lives under `/home/node/.n8n` inside the container — the SQLite database, your workflows, credentials, and settings. That path is mapped to a **named Docker volume** (`n8n_data`):

```yaml
volumes:
  - n8n_data:/home/node/.n8n
```

Named volumes are independent of the container's lifecycle, so stopping or removing the container leaves the data intact. Only explicitly deleting the volume (`down -v` or `docker volume rm n8n_data`) clears it.

Inspect it any time:

```bash
docker volume inspect n8n_data
```

## Backup & Restore

**Backup** the entire volume to a tarball:

```bash
docker run --rm -v n8n_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/n8n-backup-$(date +%F).tgz -C /data .
```

**Restore** into a fresh volume:

```bash
docker run --rm -v n8n_data:/data -v "$PWD":/backup alpine \
  sh -c "cd /data && tar xzf /backup/n8n-backup-YYYY-MM-DD.tgz"
```

## Configuration

All settings live in `.env` (copied from `.env.example`). Common ones:

| Variable | Default | Purpose |
|----------|---------|---------|
| `N8N_VERSION` | `latest` | Pin a specific n8n image tag |
| `N8N_PORT` | `5678` | Host port for the web UI |
| `GENERIC_TIMEZONE` | `UTC` | Timezone for Schedule/Cron nodes |
| `N8N_ENCRYPTION_KEY` | _(change me)_ | Encrypts stored credentials — **never change after first run** |
| `N8N_SECURE_COOKIE` | `false` | Keep `false` for local http; `true` only behind HTTPS |
| `WEBHOOK_URL` | `http://localhost:5678/` | Public URL used in webhook node addresses |

After editing `.env`, apply changes with:

```bash
docker compose up -d
```

## Troubleshooting

- **Port 5678 already in use** — change `N8N_PORT` in `.env` and re-run `docker compose up -d`.
- **"Secure cookie" / login loop** — ensure `N8N_SECURE_COOKIE=false` when using plain http.
- **Saved credentials show as broken after a restart** — your `N8N_ENCRYPTION_KEY` changed. Restore the original key.
- **Lost everything after `down`** — you likely ran `down -v`. Restore from a backup tarball above.

## Going to Production

This lab runs plain http on localhost. For a public deployment, put n8n behind a reverse proxy (Nginx/Traefik/Caddy) with a TLS certificate, set `N8N_PROTOCOL=https`, `N8N_SECURE_COOKIE=true`, and a proper `N8N_HOST`/`WEBHOOK_URL`.
