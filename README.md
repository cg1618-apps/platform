# cg1618 platform

The master repository for the cg1618 box. It owns `apps.yml` — the registry
every application is derived from — and, as later steps move them, the shared
PostgreSQL, the Cloudflare Tunnel ingress, the backup units and the deploy
pipeline.

It connects the applications by configuration, not by git pointers: it knows
about them and does not contain them. Each app is cloned inside this directory
and ignored by it, so the histories never meet.

- `apps.yml` — one entry per application; everything else derives from it.
- `schema/apps.schema.json` — the shape `apps.yml` must have.
- `bin/validate_apps.py` — the policy a schema cannot express.
- `docs/setup-local.md` — setting up a development machine: the platform,
  the apps inside it, and the shared development database.
- `docs/git-workflow.md`, `docs/sessions.md`, `docs/two-machines.md`,
  `docs/documentation.md` — how work is done here; `CLAUDE.md` holds the rules.
- `docs/registry.md` — what `apps.yml` guarantees, and how an app is added.
- `docs/shared-stack.md` — the PostgreSQL and tunnel every app shares, and
  the contract an app joins them on.
- `docs/logging.md` — what every app's logging must emit, and where it is
  read.
- `docs/observability.md` — reading the logs: the dashboard, the queries,
  and what each panel actually counts.
- `dev.cmd` — double-click it. Runs the log collector (Loki, Alloy, Grafana)
  on a development machine and opens Grafana on http://127.0.0.1:8008 with no
  login. A wrapper around `dev-logs.ps1`, which takes the same switches.
  Not the box: it starts neither the tunnel nor the shared PostgreSQL, and
  `tests/test_dev_logs.py` asserts it cannot.
- `docs/` — how the box is arranged and why.

`main` is production and moves only by a release pull request from `dev`.
