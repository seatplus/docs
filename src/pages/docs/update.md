---
title: Update
description: Update a running instance to a new release with seatplus.sh — what the script does, how to choose versions, the manual alternative, and how to go back.
---

Each Seatplus release comes as a new container image. To update Seatplus, `seatplus.sh` first makes a
backup, then pulls the new image, upgrades the database, and replaces the containers.

{% .lead %}

To hear about releases, watch [seatplus/core](https://github.com/seatplus/core/releases) on GitHub or
join the [Seatplus Discord](https://discord.gg/3UR5uDDMjK). Read the release notes for the versions you
skip, so an intentional breaking change does not arrive as a surprise.

---

## Update with seatplus.sh

```shell
./seatplus.sh update --check   # is there a newer version?
./seatplus.sh update
```

`update` works through these steps:

1. It saves the database, `compose.yaml` and `seatplus.sh` to `backups/`, as `./seatplus.sh backup`
   does.
2. It downloads the new image.
3. It replaces `compose.yaml` and `seatplus.sh` with the files from the new version. See
   [New compose.yaml and seatplus.sh](#new-compose-yaml-and-seatplus-sh).
4. It stops the queue and waits for running jobs. Jobs can take up to 15 minutes. The web interface stays
   up while they finish.
5. It upgrades the database with the new image.
6. It replaces the containers. The web interface is unavailable for only a few seconds.

If the database upgrade fails, the old version keeps running, and `update` puts the old `compose.yaml`
and `seatplus.sh` back. If the new version does not become healthy, `update` prints the exact commands
to restore the old version. Run `./seatplus.sh doctor` to see why the new version failed.

---

## Which versions you get

`SEATPLUS_IMAGE` in `.env` decides:

| Value | `update` installs |
| :---- | :---------------- |
| `ghcr.io/seatplus/seatplus:5` | every 5.x release |
| `ghcr.io/seatplus/seatplus:5.2.0` | nothing; you stay on 5.2.0 until you change the value |

To move to a specific release, set it in `SEATPLUS_IMAGE` and run `./seatplus.sh update`.

---

## New compose.yaml and seatplus.sh

Each image contains `compose.yaml` and `seatplus.sh` for that version. `update` copies both files from
the new image to your directory. `update` never changes `.env` or `compose.override.yaml`. Put your own
Compose settings into `compose.override.yaml`.

`update` replaces a file only if it matches a version from a Seatplus release. If you changed `compose.yaml` or
`seatplus.sh` yourself, `update` keeps your file and saves the new version next to it, as
`compose.yaml.new` or `seatplus.sh.new`. Add the changes from the new file to your file.

{% callout type="note" title="Installed from 5.2.0-rc.4 or older" %}
The `seatplus.sh` script in these release candidates does not replace any files. Repeat
{% link href="/docs/installation#1-download-the-files" %}step 1 of the installation{% /link %} once in
the same directory, without the `mkdir` line, then run `./seatplus.sh update`. You can delete the old
`Caddyfile`; Seatplus no longer uses it.
{% /callout %}

---

## Update without the script

You can also update the whole stack with Dockhand or with the following command:

```shell
docker compose pull && docker compose up -d
```

Neither method creates a backup or replaces `compose.yaml` and `seatplus.sh`, so run
`./seatplus.sh backup` first. Compose removes the old containers
before the database upgrade, so Seatplus is down until running jobs have finished. If the database
upgrade fails, Seatplus stays down until you set the old version in `SEATPLUS_IMAGE` and run
`docker compose up -d`.

{% callout type="warning" title="Update the whole stack" %}
A tool such as Dockhand or Watchtower must update every container in the stack. If the tool replaces only
`web`, that container becomes unhealthy. The included Caddy then returns 503, but other proxies keep
forwarding requests to the unhealthy container. Run `docker compose up -d --wait` to repair the stack.
{% /callout %}

---

## Verify the update

1. **The app loads and shows the new version.** Open **Settings → Server Settings**; the version is at the
   right of **Available Settings**.
2. **The queue is processing jobs.** On the same page, Horizon must report an active status. If it does
   not, nothing updates from ESI even though every page loads. See
   {% link href="/docs/updating-data" %}Updating data from ESI{% /link %}.
3. **Nothing else is wrong.** `./seatplus.sh doctor` should answer "No problems found."

---

## Go back to the previous version

Set the previous version in `SEATPLUS_IMAGE`, for example `ghcr.io/seatplus/seatplus:5.2.0`. Then copy
the old files back and restore the backup that `update` took:

```shell
cp backups/<the backup update took>/compose.yaml backups/<the backup update took>/seatplus.sh .
./seatplus.sh restore backups/<the backup update took>
```

To go back, you need both the backup and the old image. The newer image upgraded the database, and the
old image refuses the upgraded database. If `update` failed, the output listed the exact image and backup
to use. To get updates again later, set `SEATPLUS_IMAGE` back to its old value, for example
`ghcr.io/seatplus/seatplus:5`. See {% link href="/docs/admin#backups" %}Backups{% /link %}.
