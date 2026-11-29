# Personal Infra

Docker Compose infrastructure for a small personal VPS on Vultr.

This repo is intended to own shared platform services:

- Postgres for app databases
- MongoDB for apps that need a document database
- Redis for caches and queues
- Caddy for HTTPS reverse proxying
- Authelia for shared login across personal apps
- Uptime Kuma for monitoring
- Restic for encrypted offsite backups

Application repos should stay separate and join the shared Docker network when
they need these services.

## Vultr Server

A small Vultr Cloud Compute instance is enough for several lightweight personal
apps. Start with Ubuntu LTS and resize later if CPU, memory, or disk pressure
become real.

Suggested baseline:

- Ubuntu 24.04 LTS
- 1-2 vCPU
- 2 GB RAM minimum, 4 GB if you expect heavier apps
- SSH key login
- DNS `A` records pointed at the instance IP
- Vultr firewall allowing inbound `22`, `80`, and `443`

A Vultr reserved IP is optional. It is useful if you expect to rebuild or move
the instance and want DNS to stay stable.

Vultr snapshots are useful for quick server rollback, but they are not a
replacement for Restic offsite backups.

## Server Prep

Install Docker and the Compose plugin on the VPS:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Create the host directories used by bind mounts. The Compose file uses
`HOST_DATA_ROOT`, which defaults to `/srv`:

```bash
sudo mkdir -p /srv/apps /srv/infra/authelia /srv/backups/database-dumps
sudo chown -R "$USER":"$USER" /srv/apps /srv/infra /srv/backups
```

For local macOS development, set `HOST_DATA_ROOT` in `.env` to a writable
directory under your home folder instead of using `/srv`:

```env
HOST_DATA_ROOT=/Users/you/personal-infra-data
```

## Configuration

Copy the example env file and replace every secret:

```bash
cp .env.example .env
```

Minimum values to set:

- `HOST_DATA_ROOT` if you are running locally somewhere other than `/srv`
- `POSTGRES_PASSWORD`
- `MONGO_INITDB_ROOT_PASSWORD`
- `REDIS_PASSWORD`
- `RESTIC_REPOSITORY`
- `RESTIC_PASSWORD`
- S3-compatible credentials if your Restic repository uses S3

The default Caddy config only responds on port `80` with a simple health
message. When you are ready to route real domains, copy the example:

```bash
cp caddy/Caddyfile.example caddy/Caddyfile
```

Then update the Compose mount or set `CADDYFILE_PATH=./caddy/Caddyfile` in
`.env`.

Set up Authelia before exposing protected hosts (see [Shared Auth](#shared-auth)):

```bash
cp authelia/configuration.yml.example authelia/configuration.yml
cp authelia/users_database.yml.example authelia/users_database.yml
```

Replace the JWT, session, and storage secrets in `configuration.yml` (`openssl rand -hex 32`). Generate a password hash and put it in `users_database.yml`:

```bash
docker compose run --rm authelia authelia crypto hash generate argon2 --password 'your-password'
```

Point a DNS `A` record for `auth.grantlonie.com` at the VPS.

## Start The Stack

```bash
docker compose pull
docker compose up -d
docker compose ps
```

MongoDB and Redis are optional Compose profiles and do not start by default.
Start them only when an app needs them:

```bash
docker compose --profile mongo --profile redis up -d
```

Databases are only exposed on the private Docker network. Do not add public
`5432`, `27017`, or `6379` port mappings unless you have a specific secured
use case.

## Shared Auth

Authelia is the single login for personal apps. The portal lives at
`https://auth.grantlonie.com`. Caddy uses `forward_auth` so a session cookie on
`.grantlonie.com` unlocks protected hosts. Authelia copies `Remote-User`,
`Remote-Groups`, `Remote-Email`, and `Remote-Name` onto the upstream request.
Public routes on mixed apps strip those headers so clients cannot spoof them.

| Host pattern | Caddy behavior |
| --- | --- |
| Private (`listen`, `vehicles`, `budget`, `apps`) | Entire host requires Authelia |
| Mixed (`recipes`, `worship`, `job-fit`, `documents`) | Public reads stay open; owner/mutating APIs require Authelia (`documents` comment scripts use `OWNER_API_TOKEN` instead of Authelia) |

Caddy snippets in the Caddyfile:

- `(authelia)` — `forward_auth` to `authelia:9091`
- `(strip_remote_identity)` — drop client-supplied `Remote-*` headers on public handles

**New private app:** add the hostname block with `import authelia` before
`reverse_proxy`, plus a DNS `A` record. No app-level login form.

**New mixed app:** keep public paths on a handle that strips `Remote-*`, and put
`import authelia` only on owner/mutating matchers. In the app, treat
`Remote-User` (or `Remote-Email`) as the owner identity. Guest/public features
stay inside the app (for example Documents magic links).

Sign-out URL: `https://auth.grantlonie.com/logout?rd=https://<app-host>/`.

TOTP is disabled in the example config (`totp.disable: true`). Enable it later
in Authelia without changing the apps.

## App Repository Integration

Each app repo should define its own Compose file and join the shared network:

```yaml
services:
  my-app:
    image: example/my-app:latest
    networks:
      - shared
    environment:
      DATABASE_URL: postgres://my_app:change-me@personal-infra-postgres:5432/my_app
      REDIS_URL: redis://:change-me@personal-infra-redis:6379/0

networks:
  shared:
    external: true
    name: personal-infra-shared
```

Use one database and one database user per app.

For first-time app deploys (SSH deploy user/key, clone under `/srv/apps`,
GitHub Actions secrets, and a sample workflow), see
[docs/app-deploy.md](./docs/app-deploy.md). The sample workflow lives at
[examples/github-deploy.yml](./examples/github-deploy.yml).

## Recipes

The Recipes app stores data on its own filesystem mount rather than in the
shared Postgres service. Its Compose service should join the external
`personal-infra-shared` network and listen internally on port `8000`.

Expose Recipes through Caddy with the recipes subdomain:

```caddyfile
recipes.grantlonie.com {
	reverse_proxy recipes:8000
}
```

## Listen

This stack creates a dedicated Postgres database and user for Listen:

- database: `listen`
- user: `listen`
- password: `LISTEN_POSTGRES_PASSWORD`
- host from app containers: `personal-infra-postgres`
- port: `5432`

Set this value in the Listen app repository:

```env
DATABASE_URL=postgresql+psycopg://listen:<same value as LISTEN_POSTGRES_PASSWORD>@personal-infra-postgres:5432/listen
```

The Listen Compose services should join the external
`personal-infra-shared` network. Caddy should route API traffic to
`listen-backend:8000` and frontend traffic to `listen-frontend:80`:

```caddyfile
listen.grantlonie.com {
	reverse_proxy /api/* listen-backend:8000
	reverse_proxy /health listen-backend:8000
	reverse_proxy listen-frontend:80
}
```

The Postgres init script only runs when the data directory is first created. If
Postgres is already initialized, run the equivalent user/database creation
commands manually with `psql`.

For Postgres, copy `postgres/init/01-create-app-databases.sql.example` to a
non-example `.sql` file before the first Postgres startup, or create users and
databases manually later with `psql`.

For MongoDB, copy `mongo/init/01-create-app-users.js.example` to a non-example
`.js` file before the first Mongo startup, or create users manually later with
`mongosh`.


## Budget Importer

Budget Importer stores JSON config on its own filesystem mount rather than in
the shared Postgres service. Its Compose service joins the external
`personal-infra-shared` network and listens internally on port `3001`.

First-time checkout and GitHub deploy secrets: [docs/app-deploy.md](./docs/app-deploy.md).

Host data path (included in Restic backups of `/srv/apps`):

```text
/srv/apps/budget-importer/data/
  accounts.json
  categories.json
  categorization-rules.json
```

Expose it through Caddy:

```caddyfile
budget.grantlonie.com {
	reverse_proxy budget-importer:3001
}
```

## Vehicles

Vehicle maintenance tracker for service/repair reminders (seasonal + odometer),
logs with attachments, and owner export. Data is SQLite + files under the app
data mount (not shared Postgres). Compose joins `personal-infra-shared` and
listens on port `3002`.

Repo: `vehicle-maintenance` (sibling to this infra repo).

Host data path (included in Restic backups of `/srv/apps`):

```text
/srv/apps/vehicles/data/
  app.db
  attachments/
  vehicles/
```

Requires outbound HTTPS from the container for Frankfurter CAD→USD rates.
Auth is Authelia via Caddy `forward_auth` on the whole host.

Expose it through Caddy:

```caddyfile
vehicles.grantlonie.com {
	reverse_proxy vehicles:3002
}
```

First-time checkout and GitHub deploy secrets: [docs/app-deploy.md](./docs/app-deploy.md)
with `APP=vehicles` and the vehicle-maintenance git remote.

## Job Fit

Career accomplishments DB, Fireworks JD matching, and employer share packs.
Repo: `job-fit`. Compose joins `personal-infra-shared` as container `job-fit`
(port 3004). Data under `/srv/apps/job-fit/data` (SQLite + uploaded images).

Expose it through Caddy:

```caddyfile
job-fit.grantlonie.com {
	reverse_proxy job-fit:3004
}
```

First-time checkout and GitHub deploy secrets: [docs/app-deploy.md](./docs/app-deploy.md)
with `APP=job-fit`.

## App Portal

Static directory of personal apps (title, icon, short description grid). Repo:
`app-portal` (sibling to this infra repo). Compose serves static files with
nginx on the shared network as container `apps` (port 80). Catalog lives in
`public/apps.json` in that repo — not derived from this Caddyfile. When you
build a new app, update that catalog (and redeploy `app-portal`) so it shows
up on the portal.

Expose it through Caddy:

```caddyfile
apps.grantlonie.com {
	reverse_proxy apps:80
}
```

First-time checkout and GitHub deploy secrets: [docs/app-deploy.md](./docs/app-deploy.md)
with `APP=app-portal`.

## Documents

Markdown documents with tags, comments, and email sharing. Prose lives in git
(`content/`); tags/comments/sharing live in SQLite under the app data mount.
Repo: `documents`. Compose joins `personal-infra-shared` as container
`documents` (port 3005).

Host data path (included in Restic backups of `/srv/apps`):

```text
/srv/apps/documents/data/
  app.db
```

The checkout's `content/` and `.git` are bind-mounted into the container so
content deploys and rename detection work after `git pull`.

Expose it through Caddy:

```caddyfile
documents.grantlonie.com {
	reverse_proxy documents:3005
}
```

First-time checkout and GitHub deploy secrets: [docs/app-deploy.md](./docs/app-deploy.md)
with `APP=documents`.

## Backups

Restic stores encrypted, deduplicated snapshots in remote storage such as
Backblaze B2, Cloudflare R2, AWS S3, Wasabi, or an SFTP target.

Files and databases share the **same Restic repository and the same snapshot**
per backup run. They are different paths inside that snapshot:

| What | Path in each snapshot |
| --- | --- |
| App files | `/srv/apps` |
| Infra files | `/srv/infra` |
| Database dumps | `/srv/backups/database-dumps` |

Live Postgres/Mongo/Redis data directories are excluded. `backup.sh` creates
logical dumps first, then Restic backs those dumps up with the files.

Initialize the Restic repository once:

```bash
docker compose run --rm --entrypoint restic restic-backup init
```

Run a backup:

```bash
./backups/backup.sh
```

The backup script:

- Creates a Postgres `pg_dumpall` logical dump.
- Creates a MongoDB archive dump (skipped if Mongo is not running).
- Backs up `/srv/apps`, `/srv/infra`, and `/srv/backups/database-dumps`.
- Applies retention for 7 daily, 4 weekly, and 6 monthly snapshots.

Schedule it with cron or a systemd timer. A simple cron example:

```cron
15 3 * * * cd /srv/infra/personal-infra && ./backups/backup.sh >> /var/log/personal-infra-backup.log 2>&1
```

### Verify backups

From `/srv/infra/personal-infra` on the VPS:

```bash
# Recent snapshots exist?
docker compose run --rm --entrypoint restic restic-backup snapshots

# Repository integrity
docker compose run --rm --entrypoint restic restic-backup check

# Cron job output
tail -n 100 /var/log/personal-infra-backup.log
```

You want recent daily snapshots and a clean `check`. Older calendar days may
already be pruned by the retention policy.

## Restore

List snapshots and note the ID for the day you want:

```bash
docker compose run --rm --entrypoint restic restic-backup snapshots
```

Restore the latest snapshot into a review directory:

```bash
./backups/restore.sh /srv/restore/latest
```

Restore a specific snapshot (replace `abc12345` with an ID from `snapshots`):

```bash
./backups/restore.sh /srv/restore/2026-07-15 abc12345
```

Restored content lands under the target directory, for example:

- Files: `/srv/restore/.../srv/apps` and `/srv/restore/.../srv/infra`
- DB dumps: `/srv/restore/.../srv/backups/database-dumps`
  (e.g. `postgres/pg_dumpall-....sql`, `mongo/mongodump-....archive`)

Review restored files before copying them back into `/srv/apps` or `/srv/infra`.
For databases, restore from those logical dumps — not from live DB volume
directories.

Test restore early. A backup that has never been restored is only a backup
theory.

## Security Notes

- Keep database ports private to Docker.
- Use strong unique passwords in `.env`.
- Do not commit `.env`, `backups/restic.env`, or real Caddy configs with
  private domains/secrets.
- Keep the VPS patched.
- Protect personal apps with Authelia via Caddy `forward_auth` (see
  [Shared Auth](#shared-auth)). Keep Uptime Kuma and other admin UIs off the
  public internet or behind the same gate.
- Monitor disk usage. Databases and uploads can fill small VPS disks quickly.

## Layout

Host data is organized around bind mounts:

```text
/srv/
  apps/
    app-name/
      data/
      uploads/
  infra/
    postgres/
    mongo/
    redis/
    caddy/
    uptime-kuma/
  backups/
    database-dumps/
```

Repo layout:

```text
personal-infra/
  docker-compose.yml
  .env.example
  authelia/
  caddy/
  backups/
  postgres/
  mongo/
  monitoring/
```
