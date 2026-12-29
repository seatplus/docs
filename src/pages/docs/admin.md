---
title: Administration tasks
description: The command-line tasks that keep a Seatplus instance running — doctor, logs, artisan commands, backup and restore, the APP_KEY, nightlies and a full reset.
---

Perform these tasks on the server, outside the web interface. Run every command from the installation
directory, which contains `compose.yaml`, `seatplus.sh` and `.env`.

{% .lead %}

---

## Check the installation

Start here whenever something misbehaves:

```shell
./seatplus.sh doctor
```

`doctor` checks that Docker runs, that `.env` is complete and readable only by you, that `APP_URL` and
`TRUSTED_PROXIES` fit together, that every container is healthy, that the database matches the image, and
that a backup exists. For each problem, the command prints instructions for fixing it.

---

## Read the logs

Seatplus writes its logs to the container output, not to files:

```shell
docker compose logs --tail 50 -f web horizon scheduler
```

Leave out the service names to follow every container. Each container keeps at most five log files of
10 MB.

The logs give little useful information about failed queue jobs. Horizon lists failed jobs with their
exceptions and lets you retry them. If data is not updating, check Horizon first. See
{% link href="/docs/updating-data" %}Updating data from ESI{% /link %}.

---

## Run an artisan command

Whenever documentation or a support thread tells you to run an `artisan` command, run it in the `web`
container:

```shell
docker compose exec web php artisan <command>
```

You never need to run `migrate` by hand. The `migrate` container upgrades the database on every start.

---

## Assign the superuser

When you set up a new instance, run this command exactly once. You cannot create the first administrator
from the web interface.

```shell
docker compose exec web php artisan seatplus:assign:superuser "Character Name"
```

The interactive command looks up accounts that match the character name you supplied and lists them with
their user IDs. The command asks you to choose the user ID for the superuser and confirm your choice
before making the change.

{% callout type="warning" title="It refuses to run twice" %}
If a superuser already exists, the command does not run. Instead, the command lists the accounts that
currently hold the `superuser` permission so you can see who to ask. To appoint more administrators, use
the web interface to add them to a control group with the permissions they need. See
{% link href="/docs/concepts/permissions" %}Permissions and control groups{% /link %}.
{% /callout %}

---

## Backups

Backups contain credentials. Read {% link href="/docs/security#backups" %}Securing your installation{% /link %}
before you store or move them.

```shell
./seatplus.sh backup
```

This command writes the database, its version, `compose.yaml` and `seatplus.sh` to a new directory under
`backups/`, for example `backups/20270101T120000Z-5.2.0`. `./seatplus.sh update` does the same before it changes anything.
Sessions, caches and waiting jobs are not included; Seatplus creates them again.

{% callout type="warning" title="A backup does not contain APP_KEY" %}
On the same server, `.env` still holds the key, so you can restore the backup as is. On a new server,
you also need your copy of `APP_KEY`. Store the copy separately from the server. You cannot use the EVE
refresh tokens in a backup without the key that encrypted them. See [APP_KEY](#app-key).
{% /callout %}

What the script does not do for you:

- **Copy the backups to another server.** A backup on the same disk is lost together with the server.
- **Delete old backups.** They stay in `backups/` until you remove them, and they take up disk space.
- **Run on a schedule.** A cron job on the host that runs `./seatplus.sh backup` is the minimum.
- **Verify that you can restore a backup.** Occasionally restore a backup into a test installation and
  confirm that you can log in and see your data.

---

## Restore

```shell
./seatplus.sh restore backups/20270101T120000Z-5.2.0
```

`restore` asks before it replaces the database. The command stops Seatplus, restores the backup into a
second database, and upgrades that database. Only then does the command swap in the second database. If
anything fails before the swap, the current database stays as it is.

- A backup from an **older** version is upgraded.
- A backup from a **newer** version than the image is refused. Set the matching version in
  `SEATPLUS_IMAGE` first.
- The EVE tokens stay readable only if `.env` holds the `APP_KEY` of the backup.

Waiting jobs and sessions are removed, so users log in again.

### Move to a new server

1. On the new server, follow {% link href="/docs/installation" %}steps 1 to 4 of the installation{% /link %}.
   In step 3, replace the new `APP_KEY` in `.env` with your copy of the old key.
2. Copy a backup into `backups/` on the new server.
3. Run `./seatplus.sh restore backups/<backup>`.
4. Point the domain to the new server.

---

## APP_KEY

`APP_KEY` encrypts the EVE refresh tokens in the database. **If you lose the key, the tokens are lost**,
and every user has to log in again with every character.

To replace the key, move the old one to `APP_PREVIOUS_KEYS` in `.env`:

```dotenv
APP_PREVIOUS_KEYS=base64:the-old-key
APP_KEY=base64:the-new-key
```

Create the new key with:

```shell
docker compose exec web php artisan key:generate --show
```

Store the new key outside the server too, and run `docker compose up -d --wait`.

Keep the old key in `APP_PREVIOUS_KEYS`: tokens stay encrypted with it until they are renewed, and backups
from before the change need it. Separate several old keys with commas. After a leak, the trade-off is
different — see {% link href="/docs/security#if-you-suspect-a-leak" %}If you suspect a leak{% /link %}.

---

## Nightlies

Nightlies and releases cannot share a database, and Seatplus refuses to switch between them. Install a
nightly in a second directory, with a project name of its own:

```shell
COMPOSE_PROJECT_NAME=seatplus-nightly ./seatplus.sh install
```

The command writes the project name to the new `.env` file. Set these values in the same file:

```dotenv
SEATPLUS_IMAGE=ghcr.io/seatplus/seatplus:nightly
HTTP_PORT=8081
```

The nightly also needs its own `APP_URL` and EVE application. Only one installation per server can use
the included Caddy. Then continue with
{% link href="/docs/installation#3-keep-a-copy-of" %}step 3 of the installation{% /link %}.

---

## Reset a stuck installation

```shell
docker compose exec web php artisan seatplus:cache:clear
```

This command performs a full reset. The reset removes all caches, sessions, waiting jobs, locks, batches,
and Horizon statistics. Users have to log in again, and jobs that were waiting run with their next
schedule. The database with characters, roles and tokens is not affected. The **Clear Cache** button on
{% link href="/docs/server-settings" %}Server settings{% /link %} does the same.

---

## Plugins

In Seatplus 5.2, plugins are installed when the image is built, never in a running installation. The
stock image contains no plugins, and there is no documented way yet to build an image with your own
selection.
