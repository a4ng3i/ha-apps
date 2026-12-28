# ha-apps

Home Assistant **app repository** (apps were called add-ons before HA
2026.2). This is what you add to Home Assistant's App store. It carries
only what Supervisor needs to list and install each app: its
`config.yaml`, icon, logo, docs and changelog, pointing at pre-built,
publicly hosted container images.

## Installing

[![Open your Home Assistant instance and show the add app repository dialog with this repository pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fa4ng3i%2Fha-apps)

Or manually: **Settings > Apps > App store > ⋮ > Repositories**, and add:

```
https://github.com/a4ng3i/ha-apps
```

Then install any app listed below from the store.

## Apps in this repository

### HA Git Sync

Keeps `/config` in sync with a git repository, in both directions, without
ever picking a side for you.

- Syncs both ways: pushes local edits, pulls remote ones
- A file changed in both places goes to a Conflicts page with a 3-way
  diff, where you keep one side or merge by hand
- Sync policy per file or folder: manual, or automatic in, out or both.
  Default is manual, so nothing moves until you say so
- Every incoming change is shown as a diff before it is applied, and
  every pending local change before it is pushed
- Secrets stay out by default (`secrets.yaml`, `.storage` credentials,
  databases, keys, logs), and a secret scanner blocks pushes that look
  like they contain a token
- Code is held for review: changes to `custom_components`, `www/`,
  `shell_command` and similar are never applied automatically
- Every file is backed up before it changes, HA's config check runs, and
  the change is rolled back if the check fails
- Optional sensors and two safe actions for dashboards and automations

Runs entirely inside your HA instance and talks to your git remote over
SSH with a deploy key it generates itself. No third-party service in the
loop. Setup happens in the app's web UI.

Docs: [`ha-git-sync/DOCS.md`](ha-git-sync/DOCS.md). Changelog:
[`ha-git-sync/CHANGELOG.md`](ha-git-sync/CHANGELOG.md).

**Source code:** the app's source repository is private for now and will
be opened later. The images are public on GHCR and can be inspected.

**Not related** to other projects with a similar name.

### HA Git Sync (Beta)

Same app, built automatically from the source repo's `uat` (staging)
branch. It lets you install and run an upcoming release for real, side by
side with the production app, before it's promoted to `main`. Fully
independent install: its own slug, its own `/data`, its own SSH deploy
key. **Do not point both the production and beta apps at the same
GitHub repo with automatic sync enabled on both**: two independent sync
engines racing to push/pull the same `/config` is exactly the kind of
conflict this app exists to prevent. Use a separate test repo for the
beta instance, or leave its Sync policy on manual (the default).

### HA AI Assistant

Read-only health, security and insights analysis for Home Assistant:
reads logs, configuration, events and the recorder database, finds
bugs, misconfigurations and security gaps, and uses AI (Claude, or a
local OpenAI-compatible model) to explain fixes and what happens in your
house. Everything sent to the AI is redacted first and logged. See
[`ha-ai-assistant-beta/DOCS.md`](ha-ai-assistant-beta/DOCS.md).

### HA AI Assistant (Beta)

Same app, built from the source repo's `uat` branch. Independent
install from production: its own slug, its own `/data`. Treat it as a
preview, not something to depend on.

## Feedback

Bug reports and questions: [GitHub Issues](https://github.com/a4ng3i/ha-apps/issues).

## Updates

Each app's `config.yaml` here points at a pre-built image in GHCR
(`ghcr.io/a4ng3i/...`), published publicly. Installing/updating pulls
that image directly, nothing is built on your Home Assistant
instance.
