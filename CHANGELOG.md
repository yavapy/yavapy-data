# Changelog

## [Unreleased]

## [0.1.4] - 2026-12-23

- The workflows run the harvester's v0.1.4, which leaves a project unchecked when
  GitHub refuses its repository.
- The workflows use actions/checkout v7, not v5.

## [0.1.3] - 2026-12-15

- The data lives at github.com/yavapy/yavapy-data, not github.com/east-van-ai.
- The workflows run the harvester's v0.1.3, from github.com/yavapy/yavapy-harvester.
- A run queued behind another starts from the latest `main`.

## [0.1.2] - 2026-11-16

- The workflows run the harvester's v0.1.2.
- Harvest runs `refresh`, which looks again at projects with skills whose new release
  is waiting.
- The Update workflow runs `update` for one project, on demand.
- An outside cron starts Sync and Harvest on time. Their own schedules are an hourly
  fallback, and the Ping workflow is gone.

## [0.1.1] - 2026-11-07

- `index.csv` lists every PyPI project above serial 32,000,000, sorted by serial,
  with the columns of `projects.csv`. The serial in `marks.json` points into it.
- The Sync workflow runs `sync` every hour. The Harvest workflow runs `walkdown`,
  `catchup`, and `backfill` four times an hour. Both run on demand too, and push
  their commits to `main`.

## [0.1.0] - 2026-11-05

First release: `projects.csv`, with the columns the README lists.
