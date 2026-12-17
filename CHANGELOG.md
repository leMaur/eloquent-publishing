# Changelog

All notable changes to `eloquent-publishing` will be documented in this file

## 5.0.0 - 2026-12-17

### What's Changed

* docs: update CHANGELOG for 4.0.3 by @github-actions[bot] in https://github.com/leMaur/eloquent-publishing/pull/55
* chore(deps): bump peter-evans/create-pull-request from 8.1.1 to 8.1.2 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/56
* chore(deps): bump peter-evans/create-pull-request from 8.1.2 to 8.1.3 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/57
* chore(deps): bump stefanzweifel/changelog-updater-action from 1.12.0 to 1.13.3 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/58
* Run Dependabot auto-merge on pull_request by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/60
* Drop PHP 8.2 support by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/61
* Drop Laravel 11 support by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/62

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/4.0.3...5.0.0

## 4.0.3 - 2026-10-21

### What's Changed

* chore(deps): upgrade to Rector 2, PHPStan 2 rules and PHPUnit 13 by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/53
* fix: analyse the Publishes trait and correct its event and scope types by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/54

Type information only, with no runtime change:

- The `publishing`, `published`, `unpublishing` and `unpublished` callbacks now use the type that Eloquent's own model events accept: `QueuedClosure|callable|array|class-string`. A class name must now be typed as a `class-string`, as it already is for Eloquent's own events.
- The scope methods (`onlyPublished()`, `latestPublished()` and the others) are typed as returning `Builder<static>`, so static analysis infers the model they are called on.

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/4.0.2...4.0.3

## 4.0.2 - 2026-06-01

### What's Changed

* docs: update CHANGELOG for 4.0.1 by @github-actions[bot] in https://github.com/leMaur/eloquent-publishing/pull/41
* chore(ci): add Composer 2.10 supply-chain audit workflow by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/42

### New Contributors

* @github-actions[bot] made their first contribution in https://github.com/leMaur/eloquent-publishing/pull/41

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/4.0.1...4.0.2

## 4.0.1 - 2026-05-27

### What's Changed

* chore(ci): pin actions to SHAs + gate dependabot auto-merge on tests by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/37
* chore: SHA-pin actions + least-privilege permissions + gate Dependabot auto-merge by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/38
* fix(ci): pint check-only (no codebase mutation) by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/39
* chore(ci): PR-based changelog + squash (branch-protection rollout) by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/40

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/4.0.0...4.0.1

## 4.0.0 - 2026-05-25

### What's Changed

* chore(deps): bump dependabot/fetch-metadata from 2.5.0 to 3.0.0 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/34
* chore(deps): bump dependabot/fetch-metadata from 3.0.0 to 3.1.0 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/35
* feat!: drop EOL Laravel 10 + PHP 8.1 (require L11+, PHP 8.2+) by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/36

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/3.3.0...4.0.0

## 3.3.0 - 2026-03-19

### What's Changed

* chore(deps): bump dependabot/fetch-metadata from 2.3.0 to 2.4.0 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/24
* chore(deps): bump stefanzweifel/git-auto-commit-action from 5 to 6 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/25
* chore(deps): bump aglipanci/laravel-pint-action from 2.5 to 2.6 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/26
* chore(deps): bump actions/checkout from 4 to 5 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/27
* chore(deps): bump stefanzweifel/git-auto-commit-action from 6 to 7 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/28
* chore(deps): bump actions/checkout from 5 to 6 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/29
* chore(deps): bump actions/cache from 4 to 5 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/30
* chore(deps): bump dependabot/fetch-metadata from 2.4.0 to 2.5.0 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/31
* chore(deps): bump ramsey/composer-install from 3 to 4 by @dependabot[bot] in https://github.com/leMaur/eloquent-publishing/pull/32
* Add support for Laravel 13 and PHP 8.5 by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/33

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/3.2.0...3.3.0

## 3.2.0 - 2025-02-23

### What's Changed

* Upgrade Laravel 12 by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/23

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/3.1.0...3.2.0

## Upgrade Laravel 11 - 2025-02-23

### What's Changed

* chore(deps): bump aglipanci/laravel-pint-action from 2.1.0 to 2.2.0 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/4
* chore(deps): bump dependabot/fetch-metadata from 1.3.6 to 1.4.0 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/5
* chore(deps): bump aglipanci/laravel-pint-action from 2.2.0 to 2.3.0 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/6
* chore(deps): bump dependabot/fetch-metadata from 1.4.0 to 1.5.1 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/7
* chore(deps): bump dependabot/fetch-metadata from 1.5.1 to 1.6.0 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/8
* chore(deps): bump stefanzweifel/git-auto-commit-action from 4 to 5 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/10
* chore(deps): bump actions/checkout from 3 to 4 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/9
* chore(deps): bump aglipanci/laravel-pint-action from 2.3.0 to 2.3.1 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/11
* chore(deps): bump aglipanci/laravel-pint-action from 2.3.1 to 2.4 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/15
* chore(deps): bump dependabot/fetch-metadata from 1.6.0 to 2.2.0 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/17
* chore(deps): bump ramsey/composer-install from 2 to 3 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/13
* chore(deps): bump actions/cache from 3 to 4 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/12
* chore(deps): bump dependabot/fetch-metadata from 2.2.0 to 2.3.0 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/18
* chore(deps): bump aglipanci/laravel-pint-action from 2.4 to 2.5 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/19
* Upgrade Laravel 11 by @leMaur in https://github.com/leMaur/eloquent-publishing/pull/20

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/3.0.1...3.1.0

## 3.0.1 - 2023-03-20

### What's Changed

- chore(deps): bump dependabot/fetch-metadata from 1.3.5 to 1.3.6 by @dependabot in https://github.com/leMaur/eloquent-publishing/pull/3

### New Contributors

- @dependabot made their first contribution in https://github.com/leMaur/eloquent-publishing/pull/3

**Full Changelog**: https://github.com/leMaur/eloquent-publishing/compare/3.0.0...3.0.1

## 1.1.1 - 2022-01-23

- update for Laravel 9

## 1.1.0 - 2021-03-21

- added Treeware on README.md

## 1.0.0 - 2021-01-23

- initial release
