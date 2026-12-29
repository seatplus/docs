---
title: Configuration
description: The variables in your .env file, the reverse proxy choices, and how to register the EVE application Seatplus authenticates against.
---

Configure Seatplus through the `.env` file in the installation directory. During
{% link href="/docs/installation" %}installation{% /link %}, `./seatplus.sh install` created the file and
filled in the secrets. This page explains every variable in the file.

{% .lead %}

After editing `.env`, apply your changes:

```shell
docker compose up -d --wait
```

Compose recreates only the containers whose settings changed.

---

## The variables

| Variable            | Purpose | Default |
| :------------------ | :------ | :------ |
| `APP_URL`           | Public address, without a slash at the end | — |
| `EVE_CLIENT_ID`     | Client ID of your EVE Online application | — |
| `EVE_CLIENT_SECRET` | Secret key of your EVE Online application | — |
| `APP_KEY`           | Encrypts the EVE refresh tokens. Created by `seatplus.sh install` | — |
| `APP_PREVIOUS_KEYS` | Old values of `APP_KEY` after a key change, separated by commas | empty |
| `DB_PASSWORD`       | Database password. Created by `seatplus.sh install` | — |
| `REDIS_PASSWORD`    | Redis password. Created by `seatplus.sh install` | — |
| `SEATPLUS_IMAGE`    | Image and version to run | `ghcr.io/seatplus/seatplus:5` |
| `HTTP_PORT`         | Port of the web interface on this server | `8080` |
| `HTTP_BIND`         | Address that port listens on; `0.0.0.0` for your own proxy | `127.0.0.1` |
| `TRUSTED_PROXIES`   | Reverse proxies whose forwarded headers Seatplus believes | empty |
| `COMPOSE_PROFILES`  | `proxy` starts the included Caddy | empty |
| `QUEUE_WORKERS`     | Number of jobs that run at the same time (at least 2) | `4` |

{% callout type="warning" title="DB_PASSWORD cannot be changed in .env" %}
The database keeps the password set on the first run. Changing `DB_PASSWORD` afterward locks Seatplus out
of its own database.
{% /callout %}

The callback URL is not a variable of its own: Seatplus always uses `APP_URL/auth/eve/callback`.
`APP_ENV=production` and `APP_DEBUG=false` are set in the image.

---

## Reverse proxy

Seatplus itself serves plain HTTP on port 8080 and needs a reverse proxy for HTTPS. Choose one of two
options.

### Option 1: the included Caddy

Use this option if you have no proxy. Caddy handles HTTPS and automatically obtains the TLS certificate
for `APP_URL`. Ports 80 and 443 must be free and reachable from the internet. Set:

```dotenv
COMPOSE_PROFILES=proxy
TRUSTED_PROXIES=private_ranges
```

While the database and image do not match, for example, during an update, Caddy returns 503 instead of
forwarding requests to the web interface.

If another program already uses port 80 or 443, Caddy fails to start. `./seatplus.sh doctor` reports the
problem. Stop the other proxy or follow option 2 to use that proxy.

### Option 2: your own proxy

Use this option if you already run nginx, Traefik, or another proxy. Forward your domain to port 8080 on
this server and set:

```dotenv
HTTP_BIND=0.0.0.0
TRUSTED_PROXIES=private_ranges
```

`HTTP_BIND=0.0.0.0` publishes the port on all server addresses. A proxy running in a container or on
another machine on the private network can then reach the port. If port 8080 is taken, set `HTTP_PORT` to
a free port.

The proxy must send the `X-Forwarded-*` headers. For nginx on this server:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

{% callout type="warning" title="Docker bypasses ufw" %}
Docker bypasses host firewalls such as `ufw` when publishing ports, so a `ufw deny` rule does not protect
port 8080. To block internet access to the port, use a firewall outside this server, such as your hosting
provider's firewall. Otherwise, anyone can reach Seatplus without TLS.
{% /callout %}

### Without `TRUSTED_PROXIES`

Seatplus ignores the forwarded headers and creates `http` links. `./seatplus.sh doctor` warns about these
links when `APP_URL` uses `https`.

---

## QUEUE_WORKERS

Every piece of data Seatplus holds is fetched by a queued job, so this variable directly controls how
fast your instance updates. Increase the worker count if update batches are backing up. Decrease the
count if the host is struggling. Adding workers slows updates when the host cannot keep up.

One worker runs only urgent jobs, such as the role check after login and updates users start with the
**Update** button. The other workers run all jobs, starting with urgent jobs. Set the value to at least
`2`. Even with `1`, Seatplus starts one worker for all jobs in addition to the worker for urgent jobs.

Check the queue's health before you touch this number. See
{% link href="/docs/updating-data" %}Updating data from ESI{% /link %}.

---

## SEATPLUS_IMAGE

This variable determines which versions `./seatplus.sh update` installs:

| Value | You get |
| :---- | :------ |
| `ghcr.io/seatplus/seatplus:5` | every 5.x release |
| `ghcr.io/seatplus/seatplus:5.2.0` | exactly this release, no automatic updates |
| `ghcr.io/seatplus/seatplus:nightly` | nightly builds. See {% link href="/docs/admin#nightlies" %}Nightlies{% /link %} |

---

## ESI

To read EVE Online data, Seatplus authenticates as an application you own. Register the application in
the [EVE Online Developers portal](https://developers.eveonline.com/applications).

1. Register your application for both authentication and API access.
   - Set the connection type to `Authentication & API Access`.
   - Select only the scopes Seatplus uses. You find the list in
     {% link href="/docs/security#least-privilege-for-the-ccp-application" %}Securing your
     installation{% /link %}. Later, you configure which of these scopes Seatplus asks members to grant.
     See {% link href="/docs/concepts/sso-scopes" %}ESI scopes and compliance{% /link %}.
   - Set the callback URL to `APP_URL` followed by `/auth/eve/callback`, for example
     `https://seatplus.example.com/auth/eve/callback`.
2. Put the client ID and the secret key into `.env`:

   ```dotenv
   EVE_CLIENT_ID=your-client-id
   EVE_CLIENT_SECRET=your-secret-key
   ```

{% callout type="warning" title="Use your own values" %}
Replace `https://seatplus.example.com` with *your* fully qualified URL, the one reachable from the
internet. The callback URL registered with CCP must match `APP_URL/auth/eve/callback` exactly, or SSO
refuses the login.
{% /callout %}

---

## Settings outside `.env`

`compose.yaml` passes only the variables in the table above to the containers. Earlier versions also
read `ONBOARDING`, `LOGO_PATH` and `ICON_PATH` from `.env`; in 5.2 a line for them in `.env` has no
effect.

### Onboarding

To turn on the {% link href="/docs/server-settings#the-onboarding-wizard" %}onboarding wizard{% /link %},
create `compose.override.yaml` next to `compose.yaml`:

```yaml
services:
  web:
    environment:
      ONBOARDING: "true"
```

Docker Compose and `seatplus.sh` read this file automatically, and a new `compose.yaml` from a later
release does not overwrite it. Apply the override with `docker compose up -d --wait`.

### Custom logo and favicon

The 5.2 stack has no supported way to replace the logo and the favicon. The image is read-only, and
files under `public/img` are part of it.
