---
title: Installation
description: Install Seatplus with its Compose stack and seatplus.sh, from an empty Docker host to a running instance with an administrator.
---

This page takes you from an empty Docker host to a running Seatplus instance. Work through the steps in
order. Each step depends on the previous one.

{% .lead %}

{% callout type="note" title="Coming from Seatplus 4 or older?" %}
This installation replaces the base-app setup with Traefik, MariaDB and a `src` directory. There is no
migration from such an installation. Read {% link href="/docs/upgrade" %}Upgrade{% /link %} before you
start.
{% /callout %}

---

## Before you start

Check the {% link href="/docs/requirements" %}requirements{% /link %}: Docker Engine 25 and Compose v2.29
or newer, a domain name that already points to the server, and an EVE Online application with the
callback URL `https://seatplus.example.com/auth/eve/callback`. Use your own domain.

---

## 1. Download the files

Seatplus needs four files from the release: `compose.yaml`, `Caddyfile`, `seatplus.sh` and an example
`.env`. Put them in a separate directory. From that directory, run every command on this page and in the
rest of the administration documentation.

```shell
mkdir seatplus && cd seatplus
release=https://github.com/seatplus/core/releases/latest/download
for file in compose.yaml Caddyfile seatplus.sh; do curl -fsSLO "$release/$file"; done
curl -fsSL -o .env.example "$release/env.example"
chmod 755 seatplus.sh
chmod 644 Caddyfile
```

{% callout type="warning" title="Until 5.2.0 is released" %}
As long as there are only pre-releases, the `latest` address above does not work. Use the address of the
pre-release instead:

```shell
release=https://github.com/seatplus/core/releases/download/5.2.0-rc.1
```

{% /callout %}

---

## 2. Create `.env`

```shell
./seatplus.sh install
```

On the first run, the script finds no `.env` file. The script creates one with new random values for
`APP_KEY`, `DB_PASSWORD`, and `REDIS_PASSWORD`, then stops without starting anything.

---

## 3. Keep a copy of `APP_KEY`

Copy the `APP_KEY` line from `.env` to a safe place **outside this server**, for example a password
manager.

`APP_KEY` encrypts the EVE refresh tokens in the database. Backups do not contain the key. If the server
is lost and you have no copy of the key, the tokens in every backup are useless and every user has to log
in again with every character. See {% link href="/docs/admin#app-key" %}APP_KEY{% /link %}.

---

## 4. Fill in `.env`

Open `.env` and set three values:

```dotenv
APP_URL=https://seatplus.example.com
EVE_CLIENT_ID=your-client-id
EVE_CLIENT_SECRET=your-secret-key
```

`APP_URL` is the public address without a slash at the end. The EVE login sends users back to
`APP_URL/auth/eve/callback`, so this address must exactly match the callback URL registered for your EVE
application.

Then choose a reverse proxy. If nothing else runs on ports 80 and 443 of this server, use the included
Caddy and add:

```dotenv
TRUSTED_PROXIES=private_ranges
COMPOSE_PROFILES=proxy
```

If you already run nginx, Traefik or another proxy, see
{% link href="/docs/configuration#reverse-proxy" %}Reverse proxy{% /link %} instead.

---

## 5. Start Seatplus

```shell
./seatplus.sh install
```

This time `.env` exists, so the script starts the stack and waits until every container is healthy. On
the first start, the `migrate` container creates the database schema before the web interface and the
queue start.

If the script reports a problem, run:

```shell
./seatplus.sh doctor
```

The command checks Docker, `.env`, the reverse proxy settings, and every container. The output identifies
the problem and explains how to fix it.

---

## 6. Make yourself the administrator

Open `APP_URL` in your browser and log in with your EVE character. Then, on the server:

```shell
docker compose exec web php artisan seatplus:assign:superuser "Your Character Name"
```

The command lists the matching users. Enter your `user_id` and confirm.

---

## What runs now

| Container   | Does |
| :---------- | :--- |
| `web`       | Serves the web interface on `127.0.0.1:8080` without TLS |
| `horizon`   | Runs the queue workers that fetch data from ESI |
| `scheduler` | Starts the schedules you configure in Seatplus |
| `migrate`   | Upgrades the database on every start, then exits |
| `postgres`  | Runs the PostgreSQL 17 database |
| `redis`     | Stores the cache, sessions, and the queue |
| `proxy`     | Runs Caddy only with `COMPOSE_PROFILES=proxy` |

The database and Redis are on an internal network and have no published ports.

---

## Next: first run

You can now reach your instance, but nothing runs yet. A fresh Seatplus installation requires no ESI
scopes and has no schedules. Until you configure the instance, Seatplus fetches no data from EVE.

Continue with {% link href="/docs/first-run" %}First run{% /link %}, which covers the schedules and the
scopes you require.

{% callout type="note" title="Day-to-day administration" %}
Once you are up and running, {% link href="/docs/admin" %}Administration tasks{% /link %} covers backups,
restores, logs and the `APP_KEY`, and {% link href="/docs/update" %}Update{% /link %} covers new releases.
{% /callout %}
