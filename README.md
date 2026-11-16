# renovate-config

Sequel's shared [Renovate](https://docs.renovatebot.com/) preset. Each repository
extends it from its own `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>sequelcore/renovate-config"]
}
```

Renovate reads `default.json` when a preset reference names no file
([shared presets](https://docs.renovatebot.com/config-presets/)).

## What the preset decides

- **No automatic merge.** Renovate opens the pull request and CI runs; the owner
  approves the merge.
- **Third-party minor and patch upgrades** wait 3 days after release and arrive
  grouped in one pull request, before 6 a.m. on Mondays (America/Tijuana).
- **`@sequelcore/*` packages** get one pull request each, as soon as they are
  published.
- **Major upgrades** are never grouped: one pull request per package and repository.
- Ranges are bumped (`rangeStrategy: bump`), and the lockfile is refreshed
  weekly.

Change a rule here, and every repository that extends the preset follows it on
Renovate's next run.

## Repositories that use it

The app needs to be installed on this repository and on each repository that
extends it.
