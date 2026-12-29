---
title: Updating data from ESI
description: How Seatplus keeps its copy of EVE data fresh — the default schedules, the queue that runs them, and the on-demand update panel.
---

Seatplus does not read EVE's API when you open a page. It keeps its own copy of your characters' and
corporations' data and serves pages from that, refreshing it in the background. If a page looks
stale or empty, this is the machinery to look at.

{% .lead %}

---

## Schedules

A new installation already contains these schedules. See them in **Settings → Server Settings →
Schedules** (superuser only):

| Job | Schedule | What it does |
| --- | --- | --- |
| **UpdateCharacter** | every minute | Everything character-scoped: public info, corporation history, assets, corporation roles, contacts, wallet journal and transactions, balance, contracts, skills, skill queue, mail headers |
| **UpdateCorporation** | every minute | Corporation divisions, member tracking, corporation balance and wallet journal |
| **RoleMemberSync** | hourly | Reconciles control-group membership: adds and removes automatic-group members, and switches memberships to inactive when an account stops being ESI-compliant |
| **MaintenanceJob** | daily | Fills in reference data other jobs referred to but did not have: item types, groups and categories, constellations, regions, locations, characters seen only in member tracking, and missing mail bodies |
| **SdeImportJob** | weekly | Imports EVE's static data export |

{% figure src="/images/settings/schedules.png" alt="The Schedules tab listing scheduled jobs with their cron expressions" caption="Schedules. Each job has one entry with a cron expression." /%}

The schedule does not determine how often each character is updated. Each run of **UpdateCharacter**
starts updates for the characters that have waited the longest, at most one sixtieth of all characters.
Each character is then updated about once per hour, and the load on ESI stays even.
**Keep UpdateCharacter at every minute.**
A less frequent schedule leaves characters out.

**UpdateCorporation** also runs every minute, but only one corporation update can start per hour due to
a rate limit.

{% callout type="warning" title="Keep RoleMemberSync scheduled" %}
RoleMemberSync makes the permission model behave as documented. The job adds people who joined
your corporation to automatic groups, removes people who left, and deactivates members whose ESI scopes
are
no longer sufficient. Without the schedule, a user's groups change only when that user logs in, when a
character first gets a corporation, or when an administrator changes the group.
{% /callout %}

Each job takes a cron expression, and the screen offers presets from every minute up to monthly. Each
job has one schedule: saving a second schedule for the same job updates the first.

{% callout type="note" title="The job dropdown shows class names" %}
The create form lists jobs by their PHP class names, such as
`Seatplus\Eveapi\Jobs\Seatplus\UpdateCharacter` and `Seatplus\Auth\Jobs\RoleMemberSync`. Use the
last part of the name to identify the job.
**SdeImportJob** is not in the list, so do not delete its schedule.
{% /callout %}

Seatplus also runs these tasks without a schedule entry:

- Character affiliations are refreshed every five minutes.
- A Horizon metrics snapshot is taken every five minutes.
- Horizon workers are restarted every hour.
- Characters that wait behind an update that can no longer finish are released every hour.
- Old queue batches are deleted every day.

---

## The queue is not optional

Every update runs as a queued job, so **Seatplus needs Laravel Horizon and Redis running**. If the queue
is not being worked, schedules fire and nothing happens — jobs pile up unprocessed and every page
stays stale.

The **Server Settings** page shows Horizon's worker load, error count and status at the top. If the
status reads anything other than active, fix that before investigating any data problem.

{% figure src="/images/administration/server-settings.png" alt="Server Settings showing Horizon worker stats with worker load, error count and status" caption="Horizon's worker load, error count and status. This is the first place to look when data stops updating." /%}

Jobs run in three queues: `high`, `default` and `low`. One worker runs only `high`, so urgent work
starts at once even when a large update is running. Urgent work includes the role check after a login,
the update of a new character, and the updates users start with the **Update** button. The other workers
run all queues, `high` first. Their number comes from `QUEUE_WORKERS`; see
{% link href="/docs/configuration#queue-workers" %}Configuration{% /link %}.

The Horizon dashboard is open to superusers and to users with the `queue.manager` permission.

To update a single character immediately from the command line, run:

```shell
docker compose exec web php artisan seatplus:update-character <character_id>
```

---

## Updating one entity on demand

Every character and corporation page has an **Update** button in its header. It opens a panel listing
the entities you could refresh for that page's data, split into two sections:

- **Your characters** / **Your corporations** — entities you own, loaded immediately.
- **Affiliated characters** / **Affiliated corporations** — entities you have access to through a
  control group or an in-game role, loaded only when you expand the section.

{% figure src="/images/administration/dispatch-owned-character.png" alt="The dispatch update panel listing the user's own characters with a ready state" caption="The update panel for your own characters. A row shows ready when a job can be dispatched." /%}

{% figure src="/images/administration/dispatch-affiliated-character.png" alt="The dispatch update panel with the affiliated characters section expanded" caption="Affiliated entities are fetched only when you expand the section, so the panel opens fast even with a wide affiliation." /%}

{% figure src="/images/administration/dispatch-owned-corporation.png" alt="The dispatch update panel listing corporations available for a corporation-scoped update" caption="On a corporation page the panel lists corporations instead, filtered to those where you hold the required in-game role." /%}

Each row shows a state: **ready**, **pending** while a batch runs, **finished**, or **failures**.
Clicking a ready row queues the update and the row then polls for progress.

The panel only offers entities that can actually be updated for that page — a character whose token
lacks the relevant scope is not listed, and a corporation is only listed if you hold the in-game role
its data requires. Re-clicking within an hour reports that the job is already queued rather than
duplicating it.

---

## Why data is missing

Work through these in order:

1. **Is Horizon running?** Check the worker stats on Server Settings. No workers, no updates.
2. **Are the schedules still there?** Check that all five entries in the table above exist and that
   UpdateCharacter runs every minute.
3. **Does the token carry the scope?** Without the scope the job is never even queued, so the data
   was never requested. See [ESI scopes and compliance](/docs/concepts/sso-scopes).
4. **For corporation data, does the right character have the scope?** Member tracking needs a
   Director's token; the corporation wallet needs an `Accountant` or `Junior_Accountant` token.
   Requiring the scope of everyone does not help if no qualifying character granted it.
5. **Has enough time passed?** Each character is updated about once per hour, and ESI caches most
   endpoints for at least an hour. To update one entity now, use the **Update** button.

**Settings → Server Performance** lists completed update batches and their statistics, which is the
quickest way to confirm whether updates are running at all.

{% callout type="warning" title="Do not press Clear Cache to fix stale data" %}
**Clear Cache** on Server Settings is far more destructive than its name suggests. The button deletes
all of Seatplus's keys in Redis, which also holds the queue. Seatplus then deletes the job batches and
the pending batch-update records.

In practice that means it **destroys every queued and in-flight ESI job**, all Horizon metrics, and
the record of which updates were running. It also re-fetches nothing, so it cannot fix stale EVE
data.

It has legitimate uses when something is genuinely wedged, but it is not a routine tool. To pick up a
permission or scope change, just wait out the five-minute permission cache.
{% /callout %}
