# The application registry

Last verified: 2026-11-19

`apps.yml` at the root of this repository is the one source of truth about which
applications exist on the box and what each one is allowed to claim. The
Cloudflare Tunnel ingress, the apex page's navigation and the list of databases
the backup job dumps are all derived from it — none of them is hand-edited.

## Pages

| Page | Sections |
| --- | --- |
| [What an app's CI and tests owe](registry/ci-and-tests.md) | What an app's CI needs; What runs when; How an app's tests use the shared server; One database per test run; Migration tests: what is permanent and what is retired; The round trip covers the release, not one step; A pull request that changes only docs passes in seconds |
| [Adding an app](registry/adding-an-app.md) | `repo: null` — an entry the platform itself owns; Adding an application |
| [Protection and deploys](registry/deploys.md) | Protection; The workflow runs on GitHub, never on the box; How a deploy runs; Exit codes, and the difference between them is load-bearing |

## The file

```yaml
apps:
  - name: media
    hostname: media.cg1618.com
    port: 8000
    database: media          # null is legal: an app need not have one
    repo: git@github.com:cg1618-apps/media.git   # null = the platform owns it
    exposure: public         # public | cloudflare-access | lan-only
    health_path: /api/health
    migrations: true         # does this app ship deploy/migrations?
    description: Media tracker & database
    path: "~/elsewhere"      # optional; only when the checkout is not <apps dir>/<name>
```

`status` separates a **claim** from a **running service**. An entry reserves the
hostname, the port and the database name the moment an app is planned — which is
what stops a second app taking them — but only a `live` app is routed by the
tunnel and linked from the apex page. Routing a planned app would publish a
hostname that answers 502, which is worse than one that does not resolve.

`path` is **optional and no app sets it today**: a checkout lives at
`<apps dir>/<name>` — `${APPS_DIR:-$HOME}/<name>` — so a checkout's
directory carries its app's name, or its entry sets `path` to say where it is
instead. A leading `~/` means `$HOME`;
anything else must be absolute, and the schema forbids whitespace in the
value.

The key stays, and so do its tests. An app whose checkout cannot live at
`<apps dir>/<name>` is a thing the registry has to be able to say, and the
day one arrives is the wrong day to find out the expansion never worked.

It lives here rather than being passed in because **everything else the deploy
scripts act on is registry-derived**. It was a workflow input once, and a
caller could then name `travel` and hand it media's checkout: the database name
came from the registry and the code came from the input, so `bin/deploy` would
dump one app and deploy another. One source cannot disagree with itself.
`--app-dir` still exists on all three scripts for running them by hand against
a checkout the registry knows nothing about.

`health_path` is declared rather than assumed because the applications do not
share a stack. `/api/health` is the media tracker's answer — it opens a real
database session and compares `alembic_version` to the head the running code
expects — not a platform fact. An app written against something else exposes
something else, so the app declares it and the deploy script reads it.

`migrations` is a **declaration**, and it is the reason a lost mode bit cannot
disable the approval gate. `true` means the app ships an executable
`deploy/migrations`; `bin/deploy` and `bin/rollback` refuse when it is missing
or not executable, rather than taking silence for "this app has no schema".
`false` means the schema never changes, and a hook present anyway is refused
too — the registry and the repository disagree, and which one is right is a
person's decision rather than a script's guess. Before the key existed, an
absent hook and a hook that had lost its `+x` were the same observation, and
the second one deploys an unapproved migration with no rollback target.

`gated_paths` is the same kind of declaration, for a `public` app's write
surface: the path prefixes that sit behind Access while the rest of the
hostname answers ungated. **The app owns the definition** — one constant its
routers derive their prefix from and its tests assert against, generated into
`deploy/gated-paths` beside `deploy/migrations`, one path per line, LF. The
registry carries a copy because `bin/check-exposure` runs from this repository
with no app checkout and needs the strings to have anything to probe.
`bin/deploy` compares the two as sets, reading the app's file from the commit
being deployed, and refuses when they disagree in either direction. A path in
the app that the registry lacks is a write surface nothing probes, and a path
in the registry that the app lacks is a gate nobody is behind; which one is
right is a person's call. `bin/validate_apps.py` refuses `gated_paths` on an
app that is not `public`, and refuses `/`. Why the app is the authority and
two copies are accepted:
[2026-09-19-gated-paths-defined-by-the-app.md](notes/decisions/2026-09-19-gated-paths-defined-by-the-app.md).

**`deploy/gated-paths` is data, not a hook, and its mode is `100644`.** Nothing
execs it, so none of the executable-bit rules around `deploy/migrations` apply,
however much the analogy invites them. A check asserting `100755` on it would
fail forever, reporting a permission problem that does not exist. Assert
`100644` and LF, with the same `git ls-tree HEAD` mechanism and a different
expected value.

Only things that **exist** are listed. An entry claims a hostname, a port and
a database; claiming them for something unbuilt is how a registry stops being
true.

Almost every entry is an application in a repository of its own. One is not —
`logs`, the box's observability, which lives in this repository and carries
`repo: null`. See "[`repo: null` — an entry the platform itself
owns](registry/adding-an-app.md#repo-null--an-entry-the-platform-itself-owns) for why it is
registered while the apex page is not.

## Two layers of validation, because they catch different things

**`schema/apps.schema.json`** describes one entry: the required fields, the
`exposure` enum, a hostname inside `cg1618.com`, a port in 8000–8099, and
`additionalProperties: false` so a typo'd key fails rather than being silently
ignored by every generator downstream.

**`bin/validate_apps.py`** checks what a schema structurally cannot:

- **Uniqueness**, which is relational. No two apps may claim the same hostname,
  port or database — and a schema validates entries one at a time, so it cannot
  see a pair. `database: null` is exempt: "no database" is not a collision.
- **Which values a particular app may hold.** `journal`, `health` and `money`
  are never `public`. They hold a different class of data, and the Cloudflare
  Access decision belongs *before* an ingress rule exists rather than after it
  has been serving.

  **That list is three apps, and deliberately not five.** `travel` and `art`
  are also private today — both are `cloudflare-access` — but they are expected
  to publish something eventually: a shared trip, a finished drawing. For them,
  `public` is a change the app is meant to want, once its own visibility checks
  exist. A rule that must be deleted to allow an intended change is a speed
  bump rather than a protection, and it gets deleted in a hurry, in the same
  pull request as the feature. The three on the list are the ones where
  `public` is never correct at any point in the future, which is what makes
  refusing it meaningful.
- **That each app names its own repository**, so a copy-pasted entry cannot
  point two apps at one repo.

`migrations` needs no rule in the validator: it is per-entry and boolean, so
the schema's `required` list is the whole check. What it protects lives
elsewhere — `bin/deploy` and `bin/rollback` compare it against what is actually
on disk, and refuse when the two disagree.

Both run in CI on every pull request, and the same validator is called again
inside `bin/deploy` when that arrives. Shifting a check left is not a reason to
trust that it ran.

### Testing the refusals, not just the acceptances

`apps.yml` holds one application, so every uniqueness rule is **vacuously
satisfied** by it — a refusal test written against the real file would pass
without the rule ever firing, and would keep passing through the change that
broke it. `tests/test_validate_apps.py` therefore builds its own two-app
registries for the collision cases, and asserts the mirror case on the same
fixture for the exposure rule, so a green means the rule did the refusing rather
than something incidental.

## What is generated from it

| File | Generator | Checked by |
| --- | --- | --- |
| `cloudflared/config.yml` | `bin/generate_ingress.py` | CI, `--check` |
| `apex/html/index.html` | `bin/generate_apex.py` | CI, `--check` |

Both are committed rather than built at deploy time, so what will be served
appears in the pull request diff where a person reads it. Neither is ever
hand-edited; CI fails when the committed output and `apps.yml` disagree.

**Not everything in `apex/html/` is generated.** `favicon.svg` and
`favicon.ico` sit beside the generated page as ordinary committed assets, and
are edited by replacing the file. Only `index.html` is generator output, and
only `index.html` is what `--check` compares. The `<link rel="icon">` tags that
point at them live in `bin/generate_apex.py`'s template, because the page they
appear in is generated — so changing the icon's *filename* is a generator
change, while changing the icon's *picture* is not.

**The apex page is not in the registry.** `cg1618.com` is a rendering of
`apps.yml` rather than an application, so it has no entry and its ingress rule
is emitted unconditionally. That it is infrastructure is *not* the reason —
`logs` is infrastructure too and is registered; the reason is in
[adding-an-app.md](registry/adding-an-app.md). The day it needs a backend, a database,
authentication or per-user state it becomes `cg1618-apps/landing` with its own
repository, its own port and an entry like any other app — that rule is what
keeps "no application code in the infrastructure repository" honest rather than
arbitrary.

## Exposure, and where the gate lives

| Value | Who authenticates | When it fits |
| --- | --- | --- |
| `public` | nobody, or the app itself | anything anyone may read. The app still needs its own gate on **writes**. |
| `cloudflare-access` | Cloudflare, before the request reaches the box | one user, no accounts, nothing to log into. Zero auth code in the app. |
| `lan-only` | nothing — there is no ingress rule at all | something that should never leave the house. |

**`cloudflare-access` is all-or-nothing per path**, which is what makes the URL
layout a decision rather than a detail. An app that may ever share part of
itself should keep shareable routes under their own prefix from the start, so
that opening them up later is an Access policy edit rather than a redesign. The
same applies in reverse to a `public` app: put the write surface under its own
prefix and protect that, or a public hostname is a public editor.

`apps.yml` says what an app's exposure should be, and Access is configured in
a dashboard this repository cannot see. **`bin/check-exposure` connects the
two by asking the open internet**, the only place an ungated hostname looks
different from a gated one. It is deliberately the opposite of `bin/health`,
which probes from inside the container so that a tunnel hiccup cannot roll
back good code.

**`bin/check-exposure` asks the question in both directions.** For each
declared prefix it probes the prefix itself and asserts the Access redirect is
there — and then probes the prefix's **parent** and asserts it is not.

The second one catches a policy that is too *wide*. An Access rule written as a
path prefix is one typo from covering `/api` instead of `/api/edit`, and the
result is a fully working application nobody can read without signing in: every
container healthy, the hostname answering, the declared prefix gated exactly as
the registry says. The person who finds out is whoever opens the site on a
phone.

The parent is **derived**, by stripping the last segment, rather than declared.
A list of an app's read paths would be a second list to drift, and a check
asserting a stale set goes green against paths nobody serves any more — worse
than no check. A single-segment prefix derives `/`, which the hostname probe
already covers.

Measured against production on 2026-09-20:

```
food: /api/edit gated by Access, as declared (302)
food: /api ungated, so the gate on /api/edit is not too wide (404)
```

The `404` there is food's own router refusing an unregistered `/api/...` path,
not a gate — which is exactly why this keys on the **redirect** and never on
the status code. That path will answer `405` or `422` as the app grows, and the
check will not notice.

**Moving an app from `cloudflare-access` to `public` moves the gate from
Cloudflare into code.** The app's own visibility checks must already work
before that change lands — and be tested for *refusal*, with fixtures that make
refusal possible, because a check over an empty set passes without ever firing.

## Development ports

Every app must be runnable at the same time on one laptop, so the ports are
derived rather than remembered:

**uvicorn = the app's registry port. Vite = 5173 + (port − 8000).**

| App | uvicorn | Vite |
| --- | --- | --- |
| `media` | 8000 | 5173 |
| `food` | 8001 | 5174 |
| `travel` | 8002 | 5175 |
| `art` | 8003 | 5176 |
| `health` | 8004 | 5177 |

`media` keeps the ports it has always had, which is what the rule was fitted
to. Two things each app's dev setup must do, because the failure modes are
quiet:

- **Refuse to start when its port is taken**, rather than falling back to the
  next one. A dev server that quietly takes 5176 has taken `art`'s slot, and
  two apps then fight over one port with nothing saying so. Vite needs
  `strictPort: true`; uvicorn needs the launcher to check first.
- **Proxy `/api` to its own uvicorn port**, not to 8000. A copied config that
  still points at `media` returns another app's data, which looks like a bug in
  this one.

## Development databases

One PostgreSQL container on the laptop with **one database per app**, named
after the app. That mirrors production, where one container holds one database
per app, and it avoids running four containers to develop four applications.

**It belongs to the platform**, not to any app: `docker-compose.dev-db.yml` in
this repository, container `cg1618-dev-db`, volume `cg1618_dev_pgdata`, started
by `.\dev-db.cmd`. Each app's `dev.ps1` brings that project up rather than
owning a compose file of its own.

```bash
.\dev-db.cmd                                         # start it
docker exec cg1618-dev-db createdb -U postgres travel  # add an app's database
```

**Ownership is the point, not the name.** A server inside an app's compose
project is removed by a `docker compose down` in any tree of that app, taking
every other app's database offline with it — `down` without `-v` leaves the
named volume, so nothing is lost, but it reads as data loss until someone
checks `docker events`. In a project of its own, nothing an app runs can
adopt, recreate or destroy the server.

The consequence to respect is the same one production has: a migration run in
one app's tree cannot affect another's database, but they share a server, so
stopping the container stops all of them.

**Per-app containers are a live option and were deliberately not taken here.**
The prize would not be isolation — apps are already isolated by database, and
nothing an app does can now touch the server — and parallel test runs, once
the other argument for it, are already had on one shared server by giving
every run its own database (see "How an app's tests use the shared server").
The cost is a port and a postgres process per app and dev diverging from
production. If it is ever done, the services are added to
`docker-compose.dev-db.yml` as `db-media`, `db-food` and so on.
