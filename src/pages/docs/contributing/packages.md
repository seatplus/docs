---
title: Plugin development
description: Seatplus plugins are Composer packages of the type seatplus-plugin. What the plugin contract covers, how to try a plugin in a development checkout, and where the full guide lives.
---

Seatplus plugins are Composer packages of type `seatplus-plugin`. Plugins can add pages, routes, sidebar
entries, migrations, and permissions. Plugins are installed when the application image is built, never in
a running installation.

{% .lead %}

For the complete guide and a working example plugin, see
[docs/plugins.md in seatplus/core](https://github.com/seatplus/core/blob/main/docs/plugins.md). CI installs
and tests the same example from `tests/Fixtures/example-plugin`. This page summarizes the guide. If the
two disagree, follow the guide.

---

## The contract

These parts stay stable for all 5.x releases:

- the package type `seatplus-plugin`
- the keys `display-name`, `docs` and `uninstall-command` under `extra.seatplus` in `composer.json`
- page names of the form `vendor/package::Page`
- `Seatplus\Web\Services\Sidebar\Sidebar::add()` with its parameter names
- `Seatplus\Web\Services\Plugins\InstalledPlugins::all()` and the public properties of `Plugin`
- the middleware `auth` and `permission:<name>`
- permission creation by inserting `name` and `guard_name` into the `permissions` table
- the default layout around a page

Everything else is internal and can change in any release, including the models, the config files and the
Vue components below `@/`. Before you support a minor release, build your plugin against that release.

---

## The package

A minimal `composer.json`:

```json
{
    "name": "acme/example-plugin",
    "type": "seatplus-plugin",
    "require": {
        "php": "^8.5",
        "seatplus/web": "^5.2"
    },
    "autoload": {
        "psr-4": {
            "Acme\\ExamplePlugin\\": "src/"
        }
    },
    "extra": {
        "laravel": {
            "providers": [
                "Acme\\ExamplePlugin\\ExamplePluginServiceProvider"
            ]
        },
        "seatplus": {
            "display-name": "Example Plugin",
            "docs": "https://example.com/docs",
            "uninstall-command": "example-plugin:uninstall"
        }
    }
}
```

`seatplus/web` is the read-only copy of `modules/web` that CI publishes from `seatplus/core`, so a plugin
can require the copy like any other Composer package. The service provider registers routes, Inertia
pages, the sidebar entry, and migrations. The guide shows each part.

---

## Try a plugin in your dev checkout

In a {% link href="/docs/contributing/installation" %}development checkout of seatplus/core{% /link %},
add the plugin as a Composer path repository and require it. With the plugin in `../example-plugin`:

```shell
export COMPOSER_ROOT_VERSION=5.2.x-dev
composer config repositories.example-plugin \
  '{"type": "path", "url": "../example-plugin", "options": {"symlink": false}}'
composer require acme/example-plugin:@dev
php artisan migrate
php artisan permission:cache-reset
npm run build
```

`COMPOSER_ROOT_VERSION` is needed because Composer derives the version of the checkout from the branch
name, and `dev-main` does not match the plugin's `seatplus/web: ^5.2`. The path repository copies the
plugin instead of linking it, just as `composer test:plugin` does. After changing the plugin, rerun
`composer update acme/example-plugin` and `npm run build`. Seatplus caches permissions for 24 hours,
so a new permission appears only after `permission:cache-reset`. `php artisan seatplus:upgrade`
automatically
resets the cache. `php artisan about` lists the installed plugins.
Do not commit changes to `composer.json` or `composer.lock` in `seatplus/core`.

---

## Test a plugin

```shell
composer test:plugin
```

In `seatplus/core`, this command installs the example plugin into a copy of the application, builds the
frontend, and runs its tests. Use this setup as a template for testing your own plugin. The
"Testing" section of the guide explains how to use `assertInertia` with plugin pages.

{% callout type="note" title="Operators cannot install plugins yet" %}
The stock image of Seatplus 5.2 contains no plugins, and there is no documented way yet for operators to
build an image with their own selection. See {% link href="/docs/admin#plugins" %}Plugins{% /link %}.
{% /callout %}
