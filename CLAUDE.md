# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A self-hosted [Ghost](https://ghost.org/) blog deployed with Docker Compose. There is no application code — the repo is infrastructure config only:

- `docker-compose.yml` — seven services: `ghost` (custom image), `mysql` (MySQL 8), `caddy` (reverse proxy / TLS), self-hosted web analytics for Ghost 6's native Analytics screens: `tinybird-local` (custom thin image over `tinybirdco/tinybird-local`, internal only), `tinybird-deploy` (one-shot: `tb` CLI + Ghost's Tinybird project, re-run on every `up`) and `traffic-analytics` (Ghost's official page-hit proxy) — runbook + gotchas: **`docs/analytics-tinybird.md`** — plus `social-publisher` (Facebook auto-share: Ghost's signed `post.published` webhook → Graph API `POST /{page}/feed`; internal only). Runbook: **`docs/social-facebook.md`**.
- `ghost/Dockerfile` — extends `ghost:6-alpine`; adds bash, curl, tzdata, mariadb-client and a healthcheck
- `social-publisher/` — `server.js` (plain Node 22, no deps: webhook HMAC check, dedupe state in `data/social-publisher/shared-posts.json`, Graph API call; sub-commands `serve` / `check` / `token`), `server.test.js` (`make social-test`), Dockerfile (drops to uid 1000)
- `tinybird/` (deploy image + `entrypoint.sh` with `deploy` / `tokens` / `tb …` sub-commands), `tinybird-local/` (ClickHouse memory override + supervisord trim)
- `caddy/Caddyfile` — single site block; the address comes from `CADDY_SITE_ADDRESS` (default `:80` for local, a domain in prod → automatic Let's Encrypt). Two analytics routes inside it: `/.ghost/analytics/*` → traffic-analytics, `/.ghost/tinybird/v0/pipes/*` → tinybird-local (everything else under `/.ghost/tinybird/` is 403).
- `Makefile` — `dev`, `prod` (validates `.env` before launching; both end with `scripts/analytics-init.sh`), `analytics-init`, `analytics-check`, `facebook-token`, `social-check`, `social-test`, `down`, `logs`, `ps`
- `scripts/analytics-init.sh` — idempotent analytics bootstrap: waits for `tinybird-deploy`, writes `TINYBIRD_WORKSPACE_ID/ADMIN_TOKEN/TRACKER_TOKEN` into `.env`, recreates ghost + traffic-analytics when they change; `scripts/analytics-check.sh` — read-only health check (ClickHouse memory budget / parts + the `api_kpis` pipe queried like Ghost does); `scripts/analytics-recover-prod.sh` — unwedge a ClickHouse stuck above its memory budget (drop its system log tables, restart with the repo config)
- `scripts/social-webhook.sh` — creates the Ghost `post.published` webhook through the Admin API (JWT from an integration's Admin API key); `scripts/social-deploy-prod.sh` — prod rollout of the publisher (generates `SOCIAL_WEBHOOK_SECRET`, recreates ghost, verifies, prints/creates the webhook)
- `.env` (from `.env.example`, git-ignored) — `GHOST_URL`, `CADDY_SITE_ADDRESS` + MySQL credentials (compose fails fast if passwords are unset) + the generated `TINYBIRD_*` values (never hand-edit) + `TINYBIRD_MEMORY_LIMIT` (default 4g) + `SOCIAL_WEBHOOK_SECRET`, `FACEBOOK_PAGE_ID`, `FACEBOOK_PAGE_ACCESS_TOKEN` (optional: `FACEBOOK_DRY_RUN`, `FACEBOOK_GRAPH_VERSION`, `SOCIAL_SKIP_TAG`)

## Architecture

Four Docker networks isolate traffic: `web` (caddy ↔ ghost), `internal` (ghost ↔ mysql), `analytics` (caddy ↔ traffic-analytics/tinybird-local, traffic-analytics + tinybird-deploy ↔ tinybird-local) and `social` (ghost → social-publisher, webhook only; the publisher has no Caddy route and no published port, just outbound HTTPS to graph.facebook.com). MySQL is never exposed to caddy, the host or the analytics services. Ghost waits on mysql's healthcheck before starting; it does NOT depend on the analytics or social services (they must never block the site). Caddy is the only service publishing ports (80/443).

Ghost webhooks to the publisher (`post.published` = share on publish; `post.published.edited` = share an older post saved with the internal tag `#facebook`, other edits ignored; `#no-facebook` opts out): `security__allowWebhookInternalIPs=true` on the ghost service (Ghost's SSRF guard otherwise refuses private targets) **and** a dotted alias `social-publisher.lfi.internal` (Ghost's URL validator rejects single-label hosts). Ghost drops a webhook after 2 s with no retry, so the publisher answers 202 at once and posts in the background.

Ghost reaches Tinybird through its **own public URL** (`tinybird__stats__endpoint=$GHOST_URL/.ghost/tinybird`) — on purpose: in production Ghost's outbound HTTP client refuses single-label hosts / private IPs (SSRF guard) unless the host is the site's host, and the Ghost Admin browser uses the same endpoint. In prod the host Caddy does TLS, so `docker-compose.apps.yml` maps `adour-en-commun.fr` to `host-gateway` in the ghost container (`extra_hosts`) — verified that the ghost container reaches `https://adour-en-commun.fr/` through it.

All persistent state lives in bind mounts under `./data/` (git-ignored): `data/ghost-content`, `data/mysql`, `data/caddy/data`, `data/caddy/config`, `data/tinybird/{clickhouse,redis}`, `data/traffic-analytics`, `data/social-publisher` (its entrypoint fixes the owner itself). Keep the Ghost dir pre-created — if Docker creates it it's owned by root and Ghost (uid 1000) can't write its content dir (the tinybird/traffic-analytics containers run as root, so Docker may create theirs).

MySQL runs with `--default-authentication-plugin=mysql_native_password` because Ghost requires the classic auth plugin — don't remove it.

## Commands

```bash
make dev                         # build & start locally (requires .env), then analytics bootstrap
make prod                        # production launch — checks GHOST_URL/CADDY_SITE_ADDRESS first, then analytics bootstrap
make analytics-init              # (re)deploy Ghost's Tinybird pipes + write TINYBIRD_* tokens into .env
make analytics-check             # Analytics shows 0 visitors? ClickHouse memory budget + api_kpis probe (docs/analytics-tinybird.md → Troubleshooting)
make logs / make ps / make down
docker compose config --quiet    # validate compose file (needs MYSQL_* vars set)
docker compose pull && docker compose build --pull && docker compose up -d   # update (tinybird-deploy re-syncs pipes on `up`)
docker compose run --rm tinybird-deploy tb --local sql "select count() from analytics_events"   # poke Tinybird
make facebook-token              # Meta short-lived user token -> FACEBOOK_PAGE_ID + permanent Page token (.env lines)
make social-check                # Page token valid? + the webhook URL/secret to enter in Ghost Admin
make social-test                 # social-publisher tests (node --test in a throwaway container)
docker compose logs -f social-publisher   # what was shared on Facebook / skipped and why
```

Site: `http://localhost/` — admin: `http://localhost/ghost`.

Going to production: currently IP-only — `GHOST_URL=http://<public-ip>` in `.env`, `CADDY_SITE_ADDRESS` unset (plain HTTP on :80), `make prod`. Once a domain exists: `GHOST_URL=https://<domain>` + `CADDY_SITE_ADDRESS=<domain>`, open ports 80/443 (see readme.md for the full procedure, plus backup commands).

## Production server

- **Host:** `142.44.138.69` (OVH dedicated, `ns551077`), the shared **apps server** of landes-insoumises.fr (Seafile, Postiz, Keycloak, Penpot, Chatwoot, Vikunja, Stalwart… each in `/opt/<app>`). Its config is versioned in the private repo **`Mat40100/infra`** (sops-encrypted secrets; this stack's server-only files are in `server/lfi/`, Discourse's `app.yml` in `server/var/discourse/`). Domain **`adour-en-commun.fr`** (+ `www`, `forum.`), DNS on OVH nameservers. Previous domain `landes-insoumises.fr` (+ `www`, `forum.`) 301-redirects to it.
- **Server migration done 2026-12-07:** the whole stack (Ghost + MySQL + Tinybird + social-publisher + Discourse, all data) moved from the former box `37.59.103.153` (4 vCPU / 7.7 GB, RAM+swap saturated) with `scripts/cutover-adour.sh` of the infra repo (cold copy of `data/` and `/var/discourse/shared`, ~5 min downtime). The old box is kept stopped-but-intact as a rollback until everything is validated; the hot-copy rehearsal data is in `/opt/lfi-data-rehearsal-*` and `/var/discourse-shared-rehearsal-*` on the new server (delete once validated).
- **Domain cutover done 2026-09-23** (`landes-insoumises.fr → adour-en-commun.fr`) with `scripts/domain-cutover-adour.sh` (idempotent; runbook + gotchas in `docs/forum-discourse.md` → "Domain migration"). Rollback material: `~/domain-cutover-backup-20260923-*/` on the server. Ghost's Mailgun newsletter domain is still `landes-insoumises.fr` (operator step, see docs).
- **URL:** served over **HTTPS** — `GHOST_URL=https://adour-en-commun.fr`, `CADDY_SITE_ADDRESS=adour-en-commun.fr www.adour-en-commun.fr`. Caddy auto-manages the Let's Encrypt cert; `www` and `:80` redirect to the apex HTTPS site.
- **Ghost is public** (private mode OFF; newsletter signup open to all). Toggle in Ghost Admin → Settings → Access. Ghost members and forum accounts are unrelated — the forum is standalone (see below).
- **Box size:** 8 vCPU / 31 GB RAM / 410 GB disk (software RAID, `/dev/md3`), shared with the other apps. This stack: Discourse (~1.7 GB) + Tinybird Local (~1.6 GB idle, capped at 4 GB) + Ghost/MySQL (~0.5 GB).
- **Umami incident (2026-09-23):** the former Umami container (`ghcr.io/umami-software/umami:mysql-v2.16`, Next.js 15.0.4, exposed on :8080) was compromised through the React Server Components RCE and ran a cryptominer (`/tmp/.ICEi-unix/javae`, `/tmp/dashboard`) as the container's `nextjs` user for ~5 days (4 GB RAM, all CPUs). Confined to the container (unprivileged, no binds; host cron/ld.so.preload/authorized_keys clean). Umami was **removed from the stack** the same day (`scripts/analytics-deploy-prod.sh`: container + image removed, leaked `umami` MySQL user dropped, tracker `<script>` stripped from Ghost's `codeinjection_head`; the `umami` MySQL database was kept — drop it when no longer wanted). Ghost's own Analytics (Tinybird) replaces it. Never re-expose an app on a bare port; put it behind a Caddy site block and keep images patched.
- **SSH:** `ssh ubuntu@142.44.138.69` — login user is `ubuntu`, key-only auth (workstation default key). The `lfi-prod` alias in `~/.ssh/config` still targets the old box (`adour-en-commun.fr` hostname, now resolving to the new server — check which key it pins before relying on it).
- If you hit `Too many authentication failures`, the client is offering too many keys before the right one — force it with `-o IdentitiesOnly=yes -i <key>`.

### Prod-only config not in this repo

The live stack lives in **`/opt/lfi`** on the server (a clone of this repo, run with `sudo docker compose …`). It tracks this repo, plus a few **server-only additions** — so edit prod config **on the server**, recreate there (`sudo docker compose up -d <svc>`), then run `scripts/collect.sh` in the infra repo; don't assume a local `make prod` reproduces it:

- **No stack Caddy in prod.** The host's systemd Caddy (`/etc/caddy/Caddyfile`, shared by all apps) terminates TLS; it `import`s **`/etc/caddy/adour-en-commun.caddy`**, which holds this site (with the two analytics routes), `www`, `forum.` and the `landes-insoumises.fr` redirects. After an edit: `sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile && sudo systemctl reload caddy`. The repo's `caddy/Caddyfile` is not used in prod.
- **`docker-compose.apps.yml`** (server-only, enabled by `COMPOSE_FILE=docker-compose.yml:docker-compose.override.yml:docker-compose.apps.yml` in `.env`): disables the `caddy` service (`profiles: [disabled]`), publishes on loopback only — ghost `127.0.0.1:2368`, traffic-analytics `127.0.0.1:3070`, tinybird-local `127.0.0.1:7181` — and adds the `host-gateway` hairpin for the site's own hostname. Never publish on `0.0.0.0` (see the Umami incident below).

- **Transactional email (SMTP)** is configured via a server-side `docker-compose.override.yml` that adds `mail__*` env to the `ghost` service; values live in the server `.env` (`MAIL_FROM`, `SMTP_HOST/PORT/SECURE/USER/PASS`). Provider: **Mailjet** (`in-v3.mailjet.com:465` SSL), sending as `noreply@adour-en-commun.fr` (sender domain must be SPF+DKIM-validated in Mailjet — Ghost's member magic-links go out as `noreply@<GHOST_URL host>`). This covers staff invites + member magic-links (NOT bulk newsletters — that's Mailgun-only in Ghost). The domain is SPF+DKIM authenticated (`spf.mailjet.com`, `mailjet._domainkey`); bulk newsletters (Mailgun EU) still use the `landes-insoumises.fr` Mailgun domain until a new one is verified. Secrets are only in the server `.env` — never commit them.
- **Forum (Discourse, standalone)** — a private team forum at `forum.adour-en-commun.fr`, installed OUTSIDE this compose stack via Discourse's own launcher in `/var/discourse` (standalone container, Postgres+Redis embedded), published on `127.0.0.1:8095` (`expose` in `containers/app.yml`) and proxied by the host Caddy (`forum.` block in `adour-en-commun.caddy`). After editing `app.yml`: `sudo /var/discourse/launcher rebuild app`. Accounts are Discourse-native: `login_required` + `invite_only` (admins invite people from Discourse). The former Ghost-SSO bridge (Discourse-on-Ghost connector, Équipe tier gate, team invite console) was **removed on 2026-09-05** — do not reintroduce a Ghost↔forum link. Runbook: **`docs/forum-discourse.md`**.
- **Facebook auto-share** — `social-publisher` service of this repo, **live on prod since 2026-10-28** (`scripts/social-deploy-prod.sh`): posts go to the Page *l'Adour en commun* (id `1273835645808453`, Meta app `4573195109567373`, permanent Page token + `SOCIAL_WEBHOOK_SECRET` in the server `.env`), fed by the webhook of the Ghost custom integration "Facebook" (created with `scripts/social-webhook.sh`). Runbook: **`docs/social-facebook.md`**; `.env` backup from the rollout in `~/.env.pre-social-*` + `~/social-deploy-backup-*` on the server. The API needs a Facebook *Page*; a profile in "professional mode" cannot be used. Instagram is not covered — the n8n plan in `docs/n8n-social-publishing.md` remains the option for it.
- **Analytics incident (2026-10-29):** Ghost Admin showed 0 visitors for ~10 days — ClickHouse inside `tinybird-local` had grown past its memory budget (its own `system.query_views_log`/`query_log`/`part_log` tables: 27k parts), every merge and pipe query failed with `MEMORY_LIMIT_EXCEEDED`, Tinybird answered 429, Ghost logged `Error in Tinybird API request … 429` and rendered zeros; ingestion was unaffected. Recovered with `scripts/analytics-recover-prod.sh`; budget now 2 GiB + 3-day TTL on those logs. When numbers look wrong, run `make analytics-check` before anything else (`docs/analytics-tinybird.md` → Troubleshooting).
- **Web analytics rollout (2026-09-23)** via `scripts/analytics-deploy-prod.sh` (idempotent; backups + Umami forensic copies in `~/analytics-deploy-backup-<ts>/` on the server). Since the 2026-12-07 migration the analytics routes live in the host Caddy (`/etc/caddy/adour-en-commun.caddy`); `scripts/analytics-deploy-prod.sh` and the other `*-prod.sh` scripts were written for the old box (`~/lfi`, stack Caddy) — review paths before re-running one.
- **Theme** = the stock Source bundled with the Ghost image, via symlink `data/ghost-content/themes/source -> /var/lib/ghost/current/content/themes/source` (translated since Ghost 6; the fr locale works out of the box). Historical note: under Ghost 5 a manual Source v1.6.1 copy was needed for French — leftovers `source-161.manual` / `source-171.broken` next to the symlink are safe to delete.

### Recovery via OVH rescue mode (locked out of SSH)

> Written for the former box `37.59.103.153` (single disk). The new server uses software RAID (`/dev/md*`): check `lsblk` in rescue mode and mount the md root instead of `sda1`.

1. OVH Manager → server → **Boot → Rescue → reboot**. OVH emails temporary `root` rescue credentials (short-lived — don't commit them).
2. SSH in as rescue `root`. If the client won't reach the password prompt, force password-only: `ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new root@37.59.103.153`.
3. Disk layout: `sda1` = real root (`cloudimg-rootfs`), `sda16` = `/boot`, `sda15` = EFI, `sdb1` = the rescue OS (ignore). Mount + chroot:
   ```bash
   mount /dev/sda1 /mnt && mount /dev/sda16 /mnt/boot && mount /dev/sda15 /mnt/boot/efi
   for d in dev proc sys run; do mount --rbind /$d /mnt/$d; done
   chroot /mnt /bin/bash
   ```
4. Fix auth (add pubkey to `/home/ubuntu/.ssh/authorized_keys`, `chown ubuntu:ubuntu`, `chmod 700` dir / `600` file; or `passwd ubuntu`).
5. `exit`, `umount -R /mnt`, then OVH Manager → **Boot → Hard disk → reboot**.

## Clipboard

To copy text to the local clipboard, pipe data to the appropriate command.

### Local shells
- macOS: `echo "text" | pbcopy`
- Linux (X11): `echo "text" | xclip -selection clipboard`
- Windows: `echo "text" | clip`
- WSL2: `echo "text" | clip.exe`

### SSH / remote shells
When running over SSH, use OSC 52 to write to the local clipboard:

`echo "text" | printf '\e]52;c;%s\a' "$(base64 | tr -d '\n')"`
