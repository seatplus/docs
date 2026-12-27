---
title: Securing your installation
description: Learn how to protect the credentials of your Seatplus installation.
---

This page explains how to protect the credentials of your Seatplus installation.

## What is sensitive

Two kinds of data need protection: the `.env` files and the database.

The Docker setup uses two `.env` files:

* `.env` in the installation folder (for example `/opt/seatplus/.env`). It holds the EVE SSO client ID and secret (`EVE_CLIENT_ID`, `EVE_CLIENT_SECRET`) and the database password (`DB_PASSWORD`).
* `src/.env`. It holds the application key (`APP_KEY`).

The database stores an EVE SSO refresh token for every character that logged in. It also stores the most recent access token of each character. An access token is valid for about 20 minutes. A database dump therefore contains credentials.

A refresh token alone is not enough to get new access tokens. That also requires the client secret from `.env`. If an attacker gets a dump **and** the `.env` file, they can read the data of all your characters with the scopes those characters granted. Do not store the two together.

## Backups

* Encrypt backups before they leave the server. For example with [age](https://age-encryption.org):

    ```shell
    age -r <your-age-public-key> -o seatplus_backup.sql.gz.age seatplus_backup.sql.gz
    ```

    or with gpg:

    ```shell
    gpg --encrypt --recipient <your-key-id> seatplus_backup.sql.gz
    ```

* Restrict access to backup files and folders:

    ```shell
    chmod 600 seatplus_backup.sql.gz.age
    ```

* Keep backups of `.env` and `src/.env` separate from database dumps. Use a different location and, if possible, a different encryption key.
* Delete unencrypted dumps after you encrypt them.

## Never share

Do not post the following in Discord, GitHub issues or any other public place:

* The contents of `.env` or `src/.env`
* Database dumps, or parts of them that contain tokens
* Unredacted logs

When you ask for help, remove secrets, tokens and passwords from logs and screenshots first.

## If you suspect a leak

1. Go to the [EVE Online Developers portal](https://developers.eveonline.com/applications) and regenerate the secret of your application.
2. Put the new secret in `EVE_CLIENT_SECRET` in `.env`.
3. Restart the containers:

    ```shell
    docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
    ```

The old secret stops working. Leaked refresh tokens cannot be used without it.

If `src/.env` leaked too, rotate `APP_KEY`:

```shell
docker-compose exec php php artisan key:generate --force
```

Then restart the containers. All users are logged out and must log in again. Laravel can keep accepting the old key if you put it in `APP_PREVIOUS_KEYS`. This keeps sessions valid, but it also keeps the leaked key valid. After a leak, do not set `APP_PREVIOUS_KEYS`.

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

Plugins can need more scopes. Add them only when you install such a plugin.

Which of these scopes users are asked for is configured in Seatplus. See {% link href="/docs/concepts/sso-scopes" %}ESI scopes and compliance{% /link %}.

## Production settings

Set these values in `.env` in the installation folder:

```dotenv
APP_DEBUG=false
APP_ENV=production
```

The Docker setup passes them to the containers as environment variables. They override the values in `src/.env`, so changing them in `src/.env` has no effect. With `APP_DEBUG=true`, error pages can show configuration values and secrets.

Do not publish the database port to the host. Start the containers with `docker-compose.prod.yml`, not `docker-compose.dev.yml`. The dev file publishes the database and Redis ports. Check that no port is open:

```shell
docker-compose ps
```

The database and Redis rows must not show a mapping like `0.0.0.0:3306->3306/tcp`.

## Reporting a vulnerability

Do not open a public issue for a security vulnerability. Report it privately with the "Report a vulnerability" button in the Security tab of the affected repository. If you are not sure which repository is affected, use [github.com/seatplus/seatplus/security/advisories/new](https://github.com/seatplus/seatplus/security/advisories/new). Supported versions and the full process are described in the [security policy](https://github.com/seatplus/.github/blob/main/SECURITY.md).
