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

1. It saves the database to `backups/`, as `./seatplus.sh backup` does.
2. It downloads the new image.
3. It stops the queue and waits for running jobs. Jobs can take up to 15 minutes. The web interface stays
   up while they finish.
4. It upgrades the database with the new image.
5. It replaces the containers. The web interface is interrupted only for a few seconds.

If the database upgrade fails, the old version keeps running. If the new version does not become healthy,
`update` prints the exact commands to restore the old version. Run `./seatplus.sh doctor` to see why the
new version failed.

---

## Which versions you get

`SEATPLUS_IMAGE` in `.env` decides:

| Value | `update` installs |
| :---- | :---------------- |
| `ghcr.io/seatplus/seatplus:5` | every 5.x release |
| `ghcr.io/seatplus/seatplus:5.2.0` | nothing; you stay on 5.2.0 until you change the value |

To move to a specific release, set it in `SEATPLUS_IMAGE` and run `./seatplus.sh update`.

---

## New compose.yaml, Caddyfile or seatplus.sh

These three files are not part of the image, so `update` does not change them. If the release notes
mention one of them, download them again as in
{% link href="/docs/installation#1-download-the-files" %}step 1 of the installation{% /link %}. Your
`.env` and `compose.override.yaml` files stay unchanged.

---

## Update without the script

Stop the jobs and upgrade the database first:

```shell
docker compose pull && docker compose stop horizon scheduler \
  && docker compose run --rm migrate && docker compose up -d --wait
```

If `migrate` fails, `docker compose start horizon scheduler` starts the old jobs again. A manual update
does not create a backup. Run `./seatplus.sh backup` before updating.

{% callout type="warning" title="A plain pull and up" %}
`docker compose pull && docker compose up -d` also works, but Compose removes the old containers first.
Seatplus is then down until running jobs have finished. If the database upgrade fails, Seatplus stays
down until you set the previous version in `SEATPLUS_IMAGE` and run `docker compose up -d --wait`.
{% /callout %}

{% callout type="warning" title="Tools that update single containers" %}
Tools such as Dockhand or Watchtower must update the whole stack. If you replace only `web`, the
container becomes unhealthy. The included Caddy then returns 503, but other proxies keep forwarding
requests to the unhealthy container. Run `docker compose up -d --wait` to repair the stack.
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

Set the previous version in `SEATPLUS_IMAGE`, for example `ghcr.io/seatplus/seatplus:5.2.0`, and restore
the backup that `update` took:

```shell
./seatplus.sh restore backups/<the backup update took>
```

To go back, you need both the backup and the old image. The newer image upgraded the database, and the
old image refuses the upgraded database. If `update` failed, the output listed the exact image and backup
to use. To get updates again later, set `SEATPLUS_IMAGE` back to its old value, for example
`ghcr.io/seatplus/seatplus:5`. See {% link href="/docs/admin#backups" %}Backups{% /link %}.
