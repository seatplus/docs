---
title: Requirements
description: What you need before installing Seatplus — a Linux server with Docker, a domain name, an EVE Online application, and enough CPU, memory and disk for the number of characters you track.
---

Seatplus ships as a container image with a Docker Compose stack. Every instance runs the same image the
project builds and tests. Using a single image makes support possible for a project this size.

{% .lead %}

---

## Software

| Type           | Requirement        |
| :------------- | :----------------- |
| Operating system | Linux            |
| Docker Engine  | 25 or newer        |
| Docker Compose | v2.29 or newer     |
| curl           | any current release |

Follow the [official Docker Engine instructions](https://docs.docker.com/engine/install/) for your
distribution. The Docker Engine packages include the Compose plugin, which you call as `docker compose`
with a space. The old standalone `docker-compose` with a dash is not supported.

You do not need Git, PHP, Composer or Node.js on the server. Everything Seatplus runs is inside the
image.

{% callout type="note" title="Check what you have" %}

```shell
docker version --format '{{.Server.Version}}'
docker compose version
```

{% /callout %}

---

## Network

- **A domain name** that points to the server, for example `seatplus.example.com`. The DNS record must
  already resolve before you start.
- **Ports 80 and 443 reachable from the internet**, if you use the Caddy reverse proxy that ships with
  Seatplus. Caddy automatically obtains the TLS certificate for your domain. The certificate authority
  must be able to reach Caddy. If you run your own reverse proxy, only that proxy needs these ports. See
  {% link href="/docs/configuration#reverse-proxy" %}Reverse proxy{% /link %}.

---

## An EVE Online application

Seatplus signs users in with EVE SSO and reads their data from ESI as an application you own. Register
the application on [developers.eveonline.com](https://developers.eveonline.com/applications) with the
callback URL `https://seatplus.example.com/auth/eve/callback`, using your own domain. The steps are in
{% link href="/docs/configuration#esi" %}Configuration{% /link %}.

---

## Hardware

The figures below are a starting point, not a hard limit. The left column shows estimates for a small
corporation running Seatplus for its own members. The right column shows estimates for an alliance-sized
instance tracking several hundred characters.

| Type        | Up to 25 characters      | Up to 500 characters     |
| :---------- | :----------------------- | :----------------------- |
| CPU         | 2 cores                  | 2 cores                  |
| Memory      | 2 GB of RAM (incl. swap) | 4 GB of RAM (incl. swap) |
| Local space | 8-10 GB                  | 15-20 GB                 |

The queue workers that fetch data from ESI use most of the memory and CPU. Resource use depends on how
many characters you update and how often. Disk usage grows with the number of characters you track and
the amount of history you keep. Seatplus stores assets, wallet journals, and mail for each character.
These records accumulate over time, so plan for continued database growth.

{% callout type="warning" title="Watch your disk" %}
Running out of disk space is the most common cause of Seatplus failures. Monitor free space on the volume
that holds your Docker data and size the volume for your expected needs in a year. Backups also take up
space in the installation directory. See {% link href="/docs/admin#backups" %}Backups{% /link %}.
{% /callout %}

Once all of this is in place, continue with
{% link href="/docs/installation" %}Installation{% /link %}.
