---
title: Server settings
description: The superuser-only settings area — queue health, the user list and impersonation, SSO scope requirements, schedules, and server performance.
---

**Settings → Server Settings** is the administrator's console. Everything on it requires the
`superuser` permission, and it is where the instance-wide switches live.

{% .lead %}

---

## What is on the page

{% figure src="/images/administration/server-settings.png" alt="The Server Settings page with Horizon worker stats, a Clear Cache button, and the Available Settings tabs" caption="Server Settings: queue health at the top, then the Available Settings tabs — User List, SSO Setting and Schedules — with the running version on the right." /%}

**Horizon worker stats** across the top — worker load, error count and status. This is the health
check for the background queue that every ESI update depends on. If the status is not active, no data
is being refreshed anywhere in the application.

{% callout type="warning" title="Clear Cache is a full reset" %}
**Clear Cache** does much more than its name implies, and the page says so next to the button: "Full
reset: removes all caches, waiting jobs, locks and Horizon data." The reset clears Seatplus's keys in
Redis, which also stores the queue and sessions. The reset then deletes the job batches and the batch
updates that never finished. Waiting ESI jobs are lost, along with the Horizon metrics, and users have to
log in again. The reset fetches no data. Jobs run again at their next scheduled time. Characters, roles
and tokens in the database are not touched.

Use **Clear Cache** only when the queue or cache is stuck. To pick up a permission or scope change, wait
out the five-minute permission cache instead. The same reset is available on the command line as
`docker compose exec web php artisan seatplus:cache:clear`.
{% /callout %}

Below the reset button, **Available Settings** has three tabs. The running version of
Seatplus appears to the right of the heading, for example `Seatplus 5.2.0`. Quote the version when you
ask for help.

---

## User List

Every account on the instance, searchable by character name, showing each account's main character.
Each row has an **Impersonate** button.

Impersonating an account shows you Seatplus exactly as that user sees it — the same sidebar, the same
permissions, the same empty pages. It is the fastest way to answer "why can this person not see X".
Leave impersonation through **Stop impersonating**.

{% callout type="warning" title="Impersonation is unaudited" %}
Impersonating a user is not logged or announced anywhere, and while impersonating you act with that
user's permissions. Treat it as an administrative capability with real reach, and be deliberate about
who holds `superuser`.
{% /callout %}

---

## SSO Setting

The instance-wide ESI scope requirements: which corporations and alliances must grant which scopes,
and whether a requirement applies to characters in that entity, to whole accounts, or to everyone.

This tab is covered in full on [ESI scopes and compliance](/docs/concepts/sso-scopes) — including how
requirements combine, how compliance is computed, and what a non-compliant user experiences.

---

## Schedules

The cron schedules that keep your copy of EVE's data current. **A fresh installation has none**, and
until you add them very little updates on its own.

This tab is covered in full on [Updating data from ESI](/docs/updating-data).

---

## Server Performance

**Settings → Server Performance** is a separate sidebar entry listing completed update batches and
their statistics. It is the quickest way to confirm whether background updates are actually running,
and to see how long they take on your hardware.

---

## Manual Locations

**Settings → Manual Locations** is also in this area but is *not* superuser-only — it needs the
`manage manual locations` permission. It is where you review the structure names users have suggested
for private Upwell structures that EVE's API will not name.

See [Manual locations](/docs/corporation/manual-locations).

---

## The onboarding wizard

The onboarding wizard can guide new users through a short setup before they reach the dashboard. The
wizard is off by default. To enable the wizard, set `ONBOARDING` to `true` for the `web` container in
`compose.override.yaml`, as described in
{% link href="/docs/configuration#onboarding" %}Configuration{% /link %}. A line in `.env` has no effect.

When the wizard is enabled, users with accounts created less than an hour ago must complete the wizard.
The wizard welcomes users, shows open whole-account job postings, prompts users to add their other
characters, and then shows open single-character job postings. The wizard skips each job-posting step if
there are no open postings of that kind, so most instances show fewer than four steps.

{% figure src="/images/onboarding/step1.png" alt="The first step of the onboarding wizard, a welcome screen" caption="Step one: the welcome screen." /%}

{% figure src="/images/onboarding/step2.png" alt="An onboarding step offering open job postings the new user can apply to" caption="Open job postings are offered inline, so a new recruit can apply immediately." /%}

{% figure src="/images/onboarding/step3.png" alt="An onboarding step prompting the user to add their additional characters" caption="Adding alts during onboarding is what makes whole-account scope requirements satisfiable from the start." /%}

{% callout type="note" title="Worth enabling if you recruit through Seatplus" %}
The wizard asks new users to add their alts and apply before they leave. If you recruit through Seatplus,
turn on the wizard.
{% /callout %}
