---
title: Securing your installation
description: Learn how to protect the credentials of your Seatplus installation.
---

This page explains how to protect the credentials of your Seatplus installation.

## What is sensitive

Two kinds of data need protection: the `.env` file and the database.

The `.env` file in the installation directory holds all secrets of your installation, including the EVE
SSO client ID and secret (`EVE_CLIENT_ID`, `EVE_CLIENT_SECRET`), the application key (`APP_KEY`), and the
database and Redis passwords (`DB_PASSWORD`, `REDIS_PASSWORD`). Only you may read the file:

```shell
chmod 600 .env
```

`./seatplus.sh doctor` warns when other users can read `.env`.

For each character that has logged in, the database stores an EVE SSO refresh token encrypted with
`APP_KEY`. A database dump therefore contains credentials. Access tokens are valid for about 20 minutes
and are stored only in the Redis cache.

A refresh token alone is not enough to get new access tokens. You need `APP_KEY` to decrypt the refresh
token and the client secret to use the token. If an attacker gets a dump **and** the `.env` file, they
can read the data of all your characters with the scopes those characters granted. Do not store the two
together.

## Backups

`./seatplus.sh backup` writes each backup to a directory under `backups/` with the files `database.dump` and `VERSION`. See {% link href="/docs/admin#backups" %}Backups{% /link %}.

* Encrypt backups before they leave the server. For example with [age](https://age-encryption.org):

    ```shell
    tar -C backups -cz 20270101T120000Z-5.2.0 | age -r <your-age-public-key> -o 20270101T120000Z-5.2.0.tar.gz.age
    ```

    or with gpg:

    ```shell
    tar -C backups -cz 20270101T120000Z-5.2.0 | gpg --encrypt --recipient <your-key-id> -o 20270101T120000Z-5.2.0.tar.gz.gpg
    ```

* Restrict access to the backup directory:

    ```shell
    chmod -R go-rwx backups
    ```

* Store the key separately because backups do not contain `APP_KEY`. Keep a copy of `.env`, or at least a
  copy of `APP_KEY`, away from the backups. Use a different location and, if possible, a different
  encryption key.

## Never share

Do not post the following in Discord, GitHub issues or any other public place:

* The contents of `.env`
* Database dumps, or parts of them that contain tokens
* Unredacted logs

When you ask for help, remove secrets, tokens and passwords from logs and screenshots first.

## If you suspect a leak

1. Go to the [EVE Online Developers portal](https://developers.eveonline.com/applications) and regenerate the secret of your application.
2. Put the new secret in `EVE_CLIENT_SECRET` in `.env`.
3. Apply the change:

    ```shell
    docker compose up -d --wait
    ```

The old secret stops working. Leaked refresh tokens cannot be used without it.

If `.env` leaked too, replace `APP_KEY` as well. Create a new key:

```shell
docker compose exec web php artisan key:generate --show
```

Put the new key in `APP_KEY` in `.env`, store a copy outside the server, and run
`docker compose up -d --wait`. All users are logged out.

Normally, you would move the old key to `APP_PREVIOUS_KEYS`. See
{% link href="/docs/admin#app-key" %}APP_KEY{% /link %}. Keeping the old key there preserves access to
the refresh tokens but also keeps the leaked key valid. After a leak, do not set `APP_PREVIOUS_KEYS`. The
refresh tokens encrypted with the old key then become unreadable, and every user has to log in again with
every character. Backups from before the change also need the old key.

Affected characters may have to log in again. Players who want to be sure can revoke access for your application on the [third-party applications page](https://community.eveonline.com/support/third-party-applications/) and then log in to Seatplus again.

## Least privilege for the CCP application

Register your application on the EVE Online Developers portal with only the scopes Seatplus uses. All of them are read-only:

```
publicData
esi-alliances.read_contacts.v1
esi-assets.read_assets.v1
esi-assets.read_corporation_assets.v1
esi-characters.read_contacts.v1
esi-characters.read_corporation_roles.v1
esi-characters.read_titles.v1
esi-contracts.read_character_contracts.v1
esi-contracts.read_corporation_contracts.v1
esi-corporations.read_contacts.v1
esi-corporations.read_divisions.v1
esi-corporations.track_members.v1
esi-mail.read_mail.v1
esi-search.search_structures.v1
esi-skills.read_skillqueue.v1
esi-skills.read_skills.v1
esi-universe.read_structures.v1
esi-wallet.read_character_wallet.v1
esi-wallet.read_corporation_wallets.v1
```

Some plugins need additional scopes. Add those scopes only when you install a plugin that needs them.

In Seatplus, you configure which of these scopes users are asked to grant. See
{% link href="/docs/concepts/sso-scopes" %}ESI scopes and compliance{% /link %}.

## Production settings

The image sets `APP_ENV=production` and `APP_DEBUG=false`. `compose.yaml` does not pass these variables from `.env`, so a line for them in `.env` has no effect. Do not override them in a `compose.override.yaml`: with `APP_DEBUG=true`, error pages can show configuration values and secrets.

The database and Redis run on an internal Docker network and publish no ports. The web interface listens on `127.0.0.1:8080` by default. Check that nothing else is open:

```shell
docker compose ps
```

Only `web` may show a port. By default, the port is bound to `127.0.0.1`. If you use your own proxy, the
port is bound to `0.0.0.0`. In that case, use a firewall outside the server to block internet access to
the port because Docker bypasses `ufw`. If you use the included Caddy, `proxy` may also show ports 80 and
443. The containers run with a read-only file system, without Linux capabilities, and with
`no-new-privileges`.

## Reporting a vulnerability

Do not open a public issue for a security vulnerability. Report it privately with the "Report a vulnerability" button in the Security tab of the affected repository. If you are not sure which repository is affected, use [github.com/seatplus/seatplus/security/advisories/new](https://github.com/seatplus/seatplus/security/advisories/new). Supported versions and the full process are described in the [security policy](https://github.com/seatplus/.github/blob/main/SECURITY.md).
