# Deploying An App To This Stack

App repositories stay separate. They join the shared Docker network, store
runtime data under `/srv/apps/<app>/`, and deploy with a thin GitHub Actions
workflow that SSHes in, pulls, and runs `docker compose up`.

This document covers the **one-time** setup. Day-to-day deploys only need a
push to `main` (or `./deploy.sh` from the app repo).

## Prerequisites

- personal-infra is running on the VPS (`docker compose up -d`)
- A non-root `deploy` user exists and can run Docker
- `/srv/apps` is writable by `deploy`
- DNS `A` record for the app hostname points at the VPS
- Caddy route added for the hostname (see app-specific sections in the
  [README](../README.md))

One-time host prep as root (via your `infra` SSH host):

```bash
ssh infra 'id deploy >/dev/null 2>&1 || useradd --create-home --shell /bin/bash deploy'
ssh infra 'usermod -aG docker deploy'
ssh infra 'mkdir -p /srv/apps /home/deploy/.ssh && chmod 700 /home/deploy/.ssh'
ssh infra 'chown -R deploy:deploy /srv/apps /home/deploy/.ssh'
```

## Per-app SSH key

Generate a dedicated key on your laptop (no passphrase — GitHub Actions cannot
unlock one without extra setup):

```bash
APP=budget-importer   # change per app
ssh-keygen -t ed25519 -f ~/.ssh/${APP}_deploy -C "github-actions-${APP}"
```

Install the public key for the deploy user (as root via `infra`):

```bash
cat ~/.ssh/${APP}_deploy.pub | ssh infra \
  'cat >> /home/deploy/.ssh/authorized_keys && chown deploy:deploy /home/deploy/.ssh/authorized_keys && chmod 600 /home/deploy/.ssh/authorized_keys'
```

Test:

```bash
ssh -i ~/.ssh/${APP}_deploy -o IdentitiesOnly=yes deploy@$(ssh -G infra | awk '/^hostname / { print $2 }')
```

Optional `~/.ssh/config` entry:

```sshconfig
Host budget-deploy
  User deploy
  HostName 45.77.210.154
  IdentityFile ~/.ssh/budget-importer_deploy
  IdentitiesOnly yes
```

Prefer one key per app so a leaked GitHub secret only affects that app.

## One-time app checkout

As `deploy`, clone the repo and create the data directory. Replace names and
URLs for each app:

```bash
APP=budget-importer
REPO_URL=https://github.com/grantlonie/budget-importer.git
APP_DIR=/srv/apps/${APP}

ssh -i ~/.ssh/${APP}_deploy -o IdentitiesOnly=yes deploy@$(ssh -G infra | awk '/^hostname / { print $2 }') \
  "git clone '${REPO_URL}' '${APP_DIR}' && mkdir -p '${APP_DIR}/data'"
```

Seed runtime data if the app needs it (copy JSON, env files, etc. into
`${APP_DIR}/data`). Files under `/srv/apps` are included in Restic backups.

Ensure the app’s Compose file joins `personal-infra-shared` and that Caddy
proxies the hostname to the container. Then do a first manual deploy:

```bash
ssh -i ~/.ssh/${APP}_deploy -o IdentitiesOnly=yes deploy@$(ssh -G infra | awk '/^hostname / { print $2 }') \
  "cd '${APP_DIR}' && docker compose up -d --build && docker compose ps"
```

## GitHub Actions secrets

In the app repository: **Settings → Secrets and variables → Actions**.

| Secret | Required | Example | Notes |
|--------|----------|---------|--------|
| `REMOTE_HOST` | yes | `45.77.210.154` | VPS IP or hostname |
| `REMOTE_USER` | yes | `deploy` | SSH user |
| `REMOTE_SSH_KEY` | yes | contents of `~/.ssh/<app>_deploy` | Full private key, including `BEGIN`/`END` lines |
| `REMOTE_APP_DIR` | yes | `/srv/apps/budget-importer` | Absolute path to the git checkout |

Copy the private key into the secret:

```bash
pbcopy < ~/.ssh/${APP}_deploy
```

## Sample workflow

Copy [examples/github-deploy.yml](../examples/github-deploy.yml) to
`.github/workflows/deploy.yml` in the app repo. Replace the default
`REMOTE_APP_DIR` fallback path if you use one, or require the secret and drop
the fallback.

The workflow assumes the checkout already exists. It does **not** create users,
keys, or clone the repository.

## Local deploy script (optional)

App repos may keep a small `deploy.sh` that pushes the current branch and runs
the same remote commands as the workflow. It should also assume the checkout
already exists — see Recipes or Budget Importer for examples.

## Auth (Authelia)

Shared login is owned by personal-infra (Authelia + Caddy). App repos should not
invent a second owner password when the host is already gated.

- **Private app** (whole site is yours only): add `import authelia` on the
  hostname in the Caddyfile. Optional defense in depth: require `Remote-User`
  inside the container. Link sign-out to
  `https://auth.grantlonie.com/logout?rd=https://<host>/`.
- **Mixed app** (public reads + owner writes): keep public paths on a handle
  that strips `Remote-*` headers; put `import authelia` only on owner/mutating
  matchers. See recipes, worship, job-fit, and documents in
  `caddy/Caddyfile.example`.

DNS for `auth.grantlonie.com` must already point at the VPS.

## Checklist for a new app

1. [ ] App Compose joins `personal-infra-shared`
2. [ ] Caddy route + DNS for the hostname
3. [ ] Authelia: private host uses `import authelia`, or mixed host lists public bypass vs owner matchers
4. [ ] Deploy SSH key generated and installed for `deploy`
5. [ ] `/srv/apps/<app>` cloned; `data/` created and seeded
6. [ ] GitHub secrets set (`REMOTE_HOST`, `REMOTE_USER`, `REMOTE_SSH_KEY`, `REMOTE_APP_DIR`)
7. [ ] Workflow (or `deploy.sh`) copied from the sample
8. [ ] Manual `docker compose up` succeeds once
9. [ ] Push to `main` triggers a successful Actions deploy
10. [ ] Update `app-portal` (`public/apps.json`) so the new app appears on the portal
