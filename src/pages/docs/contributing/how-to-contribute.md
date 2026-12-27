---
title: How to contribute
description: Where the code lives, what skills are useful, and how to get a change from an idea into a merged pull request.
---

Seatplus is a hobby project by [Herpaderp Aldent](https://evewho.com/character/95725047). Help with
development, testing and documentation is genuinely wanted, and there is useful work at every level of
experience.

{% .lead %}

---

## Start here, whatever your background

| If you | Start with |
| --- | --- |
| Have not written code and do not intend to | File bug reports and feature requests on [GitHub](https://github.com/seatplus/seatplus/issues), and talk to us on [Discord](https://discord.gg/3UR5uDDMjK) |
| Want to help without setting up an instance | [Writing docs](/docs/contributing/writing-docs) — no PHP, no database, no EVE application needed |
| Know PHP and Laravel | The backend modules in `seatplus/core`: `modules/eveapi`, `modules/auth`, and `modules/web` |
| Know Vue but not PHP | The Vue pages and components under `resources/js` in `seatplus/core` |
| Can write JavaScript tests | Frontend test coverage, which is the thinnest part of the project |
| Are learning either stack | Ask on Discord for something small and scoped — this is a good project to learn on |

The stack is Laravel with Inertia, Vue 3 and Tailwind CSS. Knowing any one of those is enough to be
useful.

Do not report security vulnerabilities in public issues. See {% link href="/docs/security#reporting-a-vulnerability" %}Reporting a vulnerability{% /link %}.

---

## How the code is organised

Since 5.2, Seatplus has been developed in one repository, [seatplus/core](https://github.com/seatplus/core).
The repository contains the Laravel application, the three modules, the frontend, the browser tests,
the container image, and the files operators install.

| Path in `seatplus/core` | Contains |
| --- | --- |
| `modules/eveapi` | The data layer: models, ESI jobs, and scope definitions |
| `modules/auth` | EVE SSO, roles, permissions, control groups and scope compliance |
| `modules/web` | Controllers and services for the web interface |
| `resources/js` | The Vue frontend: Inertia pages and components |
| `tests/Browser` | Browser tests against the assembled application |
| `docker/`, `deploy/` | The production image, `compose.yaml`, `Caddyfile` and `seatplus.sh` |
| `docs/` | Developer documentation: installation, plugins, and releases |

Dependencies go in one direction. `web` uses `auth`, and `auth` uses `eveapi`, never the reverse.

A few repositories stay separate:

| Repository | Contains |
| --- | --- |
| [esi-client](https://github.com/seatplus/esi-client) | A standalone ESI client library |
| [esi-schema](https://github.com/seatplus/esi-schema) | ESI schema handling |
| [docs](https://github.com/seatplus/docs) | This documentation site |

{% callout type="warning" title="Do not open pull requests against web, auth or eveapi" %}
The repositories [seatplus/web](https://github.com/seatplus/web),
[seatplus/auth](https://github.com/seatplus/auth) and [seatplus/eveapi](https://github.com/seatplus/eveapi)
still exist, but only as read-only copies. CI pushes the modules to these repositories
on every change to `main` and on every release so plugins can require the modules with Composer.
Change the code in `seatplus/core`.
[base-app](https://github.com/seatplus/base-app) is the Seatplus 4 installation and is no longer used.
{% /callout %}

---

## Getting a change merged

For the rules, see [CONTRIBUTING.md](https://github.com/seatplus/core/blob/main/CONTRIBUTING.md) in
`seatplus/core`. In short:

1. **If the change is more than a small one, discuss it first.** Open an issue or ask on Discord to avoid building something
   that will not be accepted and to find out whether someone is already working on the change.
2. **Branch from `main`** and open the pull request against `main`.
3. **Write small [conventional commits](https://www.conventionalcommits.org)**, for example
   `fix(auth): …`. Mark a breaking change with `!`. The release notes are generated from these commits.
4. **Write tests.** The suites use [Pest](https://pestphp.com). Type coverage is enforced in CI.
5. **Run `composer test`** before you push. The command runs Pint, PHPStan, type coverage, Rector,
   and all test suites. A pull request needs a green `ci` check.
6. **Describe what you changed and how you tested the change.** CI posts screenshots from the browser
   tests in a comment on your pull request to help reviewers assess interface changes.

{% callout type="note" title="Changes to the database schema" %}
During an update, migrations run while the old containers still use the database. Follow these strict
rules. Do not use `down()` or application code. Never edit a released migration. Expand first and contract
in the next minor release. Read the
[Migrations section](https://github.com/seatplus/core/blob/main/CONTRIBUTING.md#migrations) before you
touch the schema.
{% /callout %}

---

## What makes a good bug report

Because Seatplus mirrors EVE's API into its own database, "it does not work" is nearly always one of a
few distinct things — and telling them apart in your report saves a round trip:

- **Is the queue running?** Check the Horizon worker stats on **Settings → Server Settings**. See
  [Updating data from ESI](/docs/updating-data).
- **Do schedules exist?** A fresh instance has none, so nothing updates.
- **Does the character's token carry the scope?** Without it the data was never fetched, so an empty
  page is expected. See [ESI scopes and compliance](/docs/concepts/sso-scopes).
- **Is it a permission problem?** Permissions are cached for about five minutes, and a member whose
  account is not compliant silently loses their group's permissions. See
  [Permissions and control groups](/docs/concepts/permissions).

Include your Seatplus version, whether you are running in production mode, and what the logs say.
Several behaviours — scope enforcement in particular — only apply in a production environment.

---

## Where to talk

| Channel | Purpose |
| --- | --- |
| [GitHub issues](https://github.com/seatplus/seatplus/issues) | Bug reports, feature requests |
| [Discord](https://discord.gg/3UR5uDDMjK) | Questions, support, deciding what to work on |
