# docker-opentodo

Docker Compose setup for [OpenTodo](https://open-todo.app), a self-hosted,
local-first task manager, served behind the existing [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy)
with automatic Let's Encrypt certificates from
[acme-companion](https://github.com/nginx-proxy/acme-companion) on Focus.

OpenTodo is one container with one SQLite database and no separate database
service. Browser and native apps keep a local copy of the tasks and sync when a
connection is available.

## What this repository contains

| File                             | Purpose                                              |
| -------------------------------- | ---------------------------------------------------- |
| `docker-compose.yml`             | The OpenTodo container, volume and proxy attachment  |
| `.env.example`                   | Template for hostname, certificate email and token   |
| `.github/workflows/validate.yml` | CI check that the Compose file renders               |
| `renovate.json`                  | Automated pull requests for new upstream releases    |
| `LICENSE`                        | MIT license for this deployment configuration        |

## Architecture

```
Browser / apps ──HTTPS──▶ nginx-proxy ──HTTP:8080──▶ opentodo ──▶ /data (SQLite)
                               ▲
                               └── acme-companion (certificates)
```

Both proxy containers and this stack share the external Docker network
`proxy_frontend`. nginx-proxy picks up `VIRTUAL_HOST`, creates the virtual host
and acme-companion requests the certificate. The container publishes no host
port; only the proxy reaches it on the Docker network.

OpenTodo speaks plain HTTP on 8080 and expects the proxy to terminate TLS.
`OPENTODO_BASE_URL` is set to `https://${VIRTUAL_HOST}` so cookies are marked
`Secure`, passkeys and push work, invitation links use the public address and
the origin check matches.

Live updates use the server-sent event stream `/api/v1/sync/events`. OpenTodo
sends `X-Accel-Buffering: no`, flushes every event and sends a heartbeat every
25 seconds, so the default nginx-proxy settings are sufficient (HTTP/2 is
enabled by the proxy, and the nginx default read timeout of 60 s is above the
heartbeat interval).

## Requirements

- Docker with the Compose plugin
- A running nginx-proxy + acme-companion stack attached to `proxy_frontend`
- DNS `A`/`AAAA` records for `VIRTUAL_HOST` pointing at the proxy host (Focus),
  ports 80 and 443 reachable for the HTTP-01 challenge

## Configuration

| Variable                 | Example              | Notes                                                        |
| ------------------------ | -------------------- | ------------------------------------------------------------ |
| `VIRTUAL_HOST`           | `todo.example.com`   | Public hostname; DNS must point at the proxy host            |
| `LETSENCRYPT_EMAIL`      | `admin@example.com`  | Let's Encrypt contact address                                |
| `OPENTODO_SETUP_TOKEN`   | random, 16+ chars    | Required to create the owner account; ignored afterwards     |
| `OPENTODO_TRUSTED_PROXIES` | empty              | Set to `cloudflare` only when a CDN sits in front of the proxy |

Set these in Portainer stack environment variables or in a local `.env` copied
from `.env.example`. The values in `.env.example` are placeholders, not
defaults.

`OPENTODO_ALLOW_SIGNUP=false` keeps public registration closed; add people with
single-use invitation links in **Settings → People → Users and invitations**.
The container enables its built-in daily backup preset (03:00, keep 14,
compressed) into `/data/backups` on first start; the owner can change this in
**Settings → Server → Backups**.

## Deployment

This repository is deployed as a Portainer GitOps stack on Focus:

- Stack name `opentodo`, repository `https://github.com/egoexpress/docker-opentodo`,
  branch `main`, compose path `docker-compose.yml`
- Stack environment: `VIRTUAL_HOST`, `LETSENCRYPT_EMAIL`, `OPENTODO_SETUP_TOKEN`
- A stack webhook is enabled and a matching GitHub push hook in the repository
  redeploys the stack on every push to `main`; there is no polling interval

To run it by hand instead:

```sh
git clone git@github.com:egoexpress/docker-opentodo.git
cd docker-opentodo
cp .env.example .env
$EDITOR .env        # set VIRTUAL_HOST, LETSENCRYPT_EMAIL and OPENTODO_SETUP_TOKEN
docker compose up -d
```

Check the container and certificate:

```sh
curl -fsS https://$VIRTUAL_HOST/api/v1/health
# {"app_sign_in":true,"app_sso":true,"status":"ok","version":""}
```

### First login

1. Open `https://todo.stierand.org` and enter the `OPENTODO_SETUP_TOKEN` from
   the stack environment.
2. Create the owner account.
3. Invite family members from **Settings → People → Users and invitations**.
4. Optionally install the OpenTodo app on phone and desktop and enable
   notifications there.

The setup token has no effect once the owner exists.

### Using it from apps

OpenTodo works in the browser and has native apps that sync via this server.
In the app, enter `https://todo.stierand.org` as the server address and sign in
with the account created above. Because the server is reachable over HTTPS,
offline mode, passkeys, web push and encryption are available.

## Data and backups

Everything lives in the named volume `data`, mounted at `/data`:

- `opentodo.db` and its WAL files
- attachments and generated secrets such as the web-push VAPID key
- local backup archives under `/data/backups`

The application takes consistent snapshots on its own schedule. In addition,
the existing Backrest plan `focus-docker-volumes` backs up the Docker volume.
Do not copy the raw SQLite database while the container is writing; prefer the
built-in snapshots for a restore.

Restore drill from the host (container stopped, then restore, then start):

```sh
docker compose stop app
docker compose run --rm --no-deps app restore /data/backups/<archive>.tar.gz
docker compose start app
```

## Logs

```sh
docker compose logs -f app
```

The service caps its `json-file` logs at 10 MB across 3 files.

## Updating

The stack pins the exact upstream release tag
`ghcr.io/opentodoapp/opentodo:1.22.2`. Renovate opens a pull request when a new
release is published; merging it and pushing to `main` redeploys through the
webhook and pulls the new image. Database migrations run automatically on
startup and there are no down-migrations, so take a backup before a major
upgrade and merge updates only after the backup is in place.

Manual update:

```sh
docker compose pull app && docker compose up -d app
```

## Validation

Every push to `main` and every pull request runs `docker compose config --quiet`
in GitHub Actions. Locally:

```sh
VIRTUAL_HOST=todo.example.com \
LETSENCRYPT_EMAIL=admin@example.com \
OPENTODO_SETUP_TOKEN=example-setup-token-0123456789 \
docker compose config --quiet
```

## Troubleshooting

- **`502 Bad Gateway`** — the proxy cannot reach the container. Check
  `docker compose ps` and that the container is on `proxy_frontend` and
  healthy.
- **`Could not find network named 'proxy_frontend'`** — the external network is
  missing; start the proxy stack first.
- **No certificate issued** — DNS for `VIRTUAL_HOST` must resolve to Focus and
  port 80 must be reachable for the HTTP-01 challenge.
- **`cross-site request rejected`** — `OPENTODO_BASE_URL` must match the exact
  hostname users open.
- **Container `(unhealthy)`** — run `docker compose logs app` and check for a
  failed startup or migration.
- **Live updates disconnected** — confirm the browser reaches
  `/api/v1/sync/events` without proxy buffering; default nginx-proxy should
  work, see upstream troubleshooting.

## License

The deployment configuration in this repository is released under the MIT
License. OpenTodo itself is AGPL-3.0; the image is pulled from GHCR and not
rebuilt here.
