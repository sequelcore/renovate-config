# renovate-config

Sequel's shared [Renovate](https://docs.renovatebot.com/) preset. Every
repository in the organization follows it without a file of its own: the Mend
Renovate app applies `org-inherited-config.json` to each installed repository
([inherited config](https://docs.renovatebot.com/config-overview/)). That file
extends the preset, turns off onboarding pull requests and lets Renovate run in a
repository that has no `renovate.json`.

A repository adds a `renovate.json` only to change a rule for itself; it still
extends the preset:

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

All of them: the app is installed on every repository in the organization.
Mend enables the inherited config when it sees a commit to
`org-inherited-config.json`; after changing the app's install, push a commit to
that file if new repositories don't pick it up.
