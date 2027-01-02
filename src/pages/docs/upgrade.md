---
title: Upgrade
description: Learn how to move to a new major version of Seatplus and what moving from a base-app installation of Seatplus 4 or older to Seatplus 5.2 means.
---

An upgrade moves you to a new major version of Seatplus. Installing the latest release within the same
major version is an {% link href="/docs/update" %}update{% /link %}. Use this page only if the major
version changes or you still run the old base-app installation.

{% .lead %}

---

## Which version are you on?

Open **Settings → Server Settings**. The version is shown at the right of **Available Settings**, for
example `Seatplus 5.2.0`.

If your instance has no version there, it is Seatplus 4 or older, installed from the base-app repository
with Traefik, MariaDB and a `src` directory.

---

## From Seatplus 4 or older to 5.2

{% callout type="warning" title="There is no upgrade to 5.2" %}
Seatplus 4 and older are end-of-life and receive no updates, including security fixes.

Seatplus 5.2 is a new start, not an update of 4.x. It stores its data in PostgreSQL and starts from a new database schema. Seatplus cannot read
the MariaDB database from a base-app installation, and no tool can convert that database. Moving to 5.2
means a new installation with an empty database.
{% /callout %}

What that means for your instance:

- **Every user logs in again**, with every character. The refresh tokens of the old installation stay in
  the old database.
- **You start over with configuration.** Set up your control groups, SSO scope requirements, schedules,
  job postings, and manual locations again. Write them down, or take screenshots, before you switch.
- **History that ESI no longer serves is not carried over.** Seatplus fetches what ESI still returns
  when the characters log in again, but old wallet journal entries, mails and expired contracts that ESI
  has dropped exist only in the old database.
- **Plugins** of the old installation are Composer packages in `src`. They do not carry over either; a
  plugin must support Seatplus 5.2 before you can use it again.

### How to switch

1. Keep the old installation and a backup of its database until you no longer need anything from it.
2. Install 5.2 as described in {% link href="/docs/installation" %}Installation{% /link %}. On the same
   server, stop the old stack first, because both want ports 80 and 443.
3. Keep the domain and the EVE application of the old installation. If the callback URL stays
   `https://your-domain/auth/eve/callback`, users log in as before.
4. Work through {% link href="/docs/first-run" %}First run{% /link %} and set up your configuration again.
5. Tell your users to log in again with all their characters.

---

## Between major versions of 5.x and later

From 5.2 on, the version is the tag of the image in `SEATPLUS_IMAGE`. `ghcr.io/seatplus/seatplus:5`
follows every 5.x release and never moves to 6. To move to a new major version later, read the release
notes for that version first. Then set the new tag and run `./seatplus.sh update`. As in every update,
the `migrate` container upgrades the database.
