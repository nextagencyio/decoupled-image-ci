# decoupled-image-ci

Shared GitHub Actions workflows for **custom (one-off) decoupled.io source
images** — a client's own Drupal codebase that still gets nightly security
updates, PHP/OS refreshes, and fleet rollouts like the built-in image.

Each client repo (created from `nextagencyio/decoupled-client-template`)
calls these with a few lines. Fix a workflow here and every client repo picks
it up on its next run.

| Workflow | Called by the client repo on | Does |
| --- | --- | --- |
| `build.yml` | push to `main` | `fly deploy --remote-only` to the client's `img-*` source app |
| `install-test.yml` | pull requests, and inside `drupal-security.yml` | real `drush site:install <profile>` against MariaDB |
| `drupal-security.yml` | nightly cron | `composer audit` → update → install test → land on `main` → rebuild |
| `php-refresh.yml` | daily cron | rebuild when the FrankenPHP base ships new PHP/OS fixes, or weekly |

Rollout to tenants is NOT here: decoupled-dashboard's `fly-fleet-deploy`
picks up every active `img-*` app from the `source_images` table.

## Client repo contract

- Repo variable `FLY_SOURCE_APP` — the `img-<client>` Fly app
- Repo variable `INSTALL_PROFILE` — default `dc_core`
- Repo secret `FLY_API_TOKEN` — Fly token that can deploy to that app

Public on purpose: reusable workflows from a public repo can be called by
private client repos on a personal account. Nothing secret lives here.
