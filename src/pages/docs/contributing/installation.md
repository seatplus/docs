---
title: Dev environment
description: Set up a local development checkout of seatplus/core with PHP, PostgreSQL, and Redis, run the application, and run the test suites and browser tests.
---

You develop Seatplus in a checkout of [seatplus/core](https://github.com/seatplus/core). The application
runs directly on your machine with PHP. You can run PostgreSQL and Redis wherever you like, for example,
locally or in containers.

{% .lead %}

This page follows the [README of seatplus/core](https://github.com/seatplus/core#development). If the
two disagree, the README is right.

---

## Requirements

| Tool | Version |
| :--- | :------ |
| PHP | 8.5, with the extensions `pgsql`, `redis`, `pcntl`, `posix` and `sockets` |
| Composer | 2 |
| Node.js | 22 |
| PostgreSQL | 17 |
| Redis | 7 |

You also need an EVE Online application for development, with a callback URL that points to your local
instance, for example `http://localhost:8000/auth/eve/callback`. See
{% link href="/docs/configuration#esi" %}Configuration{% /link %}.

---

## Set up the checkout

```shell
git clone https://github.com/seatplus/core.git seatplus-core
cd seatplus-core
composer install
npm ci
cp .env.example .env
php artisan key:generate
```

Set `APP_URL` and the `EVE_*` values in `.env`. If your database or Redis uses nondefault settings, also
set the `DB_*` and `REDIS_*` values. `EVE_CALLBACK_URL` must match your EVE application's callback URL.
Then create the schema and start the frontend:

```shell
php artisan migrate
npm run dev
```

Run the application and the queue worker in two more terminals:

```shell
php artisan serve
php artisan horizon
```

Open the address that `php artisan serve` prints, log in, and make yourself a superuser:

```shell
php artisan seatplus:assign:superuser "Your Character Name"
```

Continue with {% link href="/docs/first-run" %}First run{% /link %} to create the schedules and the scope
requirements.

---

## A database from before 5.2

Seatplus 5.2 starts from a new baseline of migrations. A database created before that baseline cannot be
migrated: `php artisan migrate` stops with `Duplicate table: … already exists`. Recreate the database.
Doing so deletes all data in the database:

```shell
php artisan migrate:fresh && php artisan permission:cache-reset
```

Until the first 5.2 release, schema changes are made in the baseline migrations themselves, so you may
need the same command after pulling `main`. From the 5.2 release on, every change is a new migration.

---

## Run the tests

The suites use four databases: `<DB_DATABASE>_web_test`, `<DB_DATABASE>_auth_test`,
`<DB_DATABASE>_eveapi_test` and `<DB_DATABASE>_test`. Create them once, for example:

```shell
for suffix in web_test auth_test eveapi_test test; do createdb "seatplus_$suffix"; done
```

Because the tests wipe the database they use, they refuse to run unless the database name ends in `_test`.

```shell
composer test                 # lint, types, type coverage, rector, all suites
scripts/test.sh suite web     # one suite: web, auth, eveapi or core
scripts/test.sh lines auth    # line coverage of auth or eveapi, needs pcov or Xdebug
```

### Browser tests

The browser tests need a frontend build and Chromium. They also save the screenshots used in
this documentation to `tests/Browser/Screenshots/`.

```shell
npm run playwright:install    # once
php artisan wayfinder:generate && npm run build
composer browser              # or composer browser:debug to watch it
```

---

## Differences from production

Some behavior differs outside a `production` environment. In particular, the check that blocks pages
until a user has granted every required ESI scope **short-circuits outside `production`**. With
`APP_ENV=local`, you are never prompted and everything looks compliant. Validate scope configuration
against an instance with `APP_ENV=production`, for example the image built with
{% link href="/docs/installation" %}the production installation{% /link %}.

To write a plugin rather than change Seatplus itself, continue to
{% link href="/docs/contributing/packages" %}Plugin development{% /link %}.
