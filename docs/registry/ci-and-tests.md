# What an app's CI and tests owe

## What an app's CI needs

An app whose tests touch PostgreSQL — which is any app with a from-zero
migration test — needs a **service container in its workflow**, and a job-level
`env:` block to go with it. `ubuntu-latest` has PostgreSQL installed but not
running, and the runner has no `.env`, so without both the app's defaults apply
and authentication fails even once the service is up. The symptom is a required
check that can never go green, discovered on the first pull request.

`cg1618-apps/travel`'s workflow is the worked example.

Two more steps belong there for the same reason — they guard things a deploy
would otherwise discover: building the frontend (a bundle that does not compile
should fail the pull request, not the deploy) and `shellcheck` on any shell the
app ships.

### What runs when

An app's `test` job runs a different amount depending on what triggered it.
It stays **one job named `test`** whose steps are conditioned on the event and
the changed paths, so `test` remains the single required check and no ruleset
changes with it.

| trigger | runs |
| --- | --- |
| pull request into `dev` | the fast checks: one migration head, linters, unit tests, frontend lint, tests and build |
| …that touches migrations or models | the fast checks, plus the from-zero build, the release round trip and that revision's own tests |
| `merge_group` (the merge queue into `dev`) | the full suite |
| pull request into `main` (the release) | the full suite |

A docs-only change still skips everything, whatever the trigger (see "A pull
request that changes only docs passes in seconds" below).

**This is only safe where the app merges into `dev` through a merge queue**,
because the queue's run is where the full suite now happens before anything
lands. The queue is a `dev` ruleset of its own, covering `refs/heads/dev`
only, so a release into `main` is merged by hand as before. The workflow must
trigger on `merge_group` **before** the queue is enabled; otherwise a queued
pull request waits for a `test` that never runs. `media`'s `ci.yml` is the
worked example of a workflow that serves both events.

## How an app's tests use the shared server

Every app's tests run against one PostgreSQL server — the platform's dev
database on a laptop, a service container in CI. What makes two test runs
collide is not the shared server but a **shared database name**: a run that
drops and recreates `food_test` wipes every other run using `food_test`, and
the result is spurious "relation does not exist" and unique-constraint
failures that look like real breakage. A machine-wide pytest lock used to
serialise every run for that reason; it is retired now that every app meets
the rule below.

### One database per test run

- **A test session creates `<app>_test_<epoch>_<hex>`**, builds the schema in
  it, and drops it `WITH (FORCE)` when the session ends. The name is never
  fixed, and never read from `.env`.
- **At start, it drops any leftover `<app>_test_*` database that has no
  connections and is more than two hours old**, so a crashed or interrupted
  run leaves nothing behind for long. The age is what the epoch in the name is
  for: a database a neighbouring run has just created may have no connection
  yet — between `CREATE DATABASE` and its migration subprocess connecting —
  and must not be swept in that gap. A database with connections is never
  touched.
- **Connect on `127.0.0.1`, not `localhost`.** Windows resolves `localhost` to
  `::1` first, the dev database publishes on `127.0.0.1` only, and every new
  connection then waits about 21 s before falling back — which turns
  scratch-database tests from seconds into many minutes. Each app's
  `tests/databases.py` rewrites `localhost` when it builds a URL.
- **Every scratch database follows the same rule**, not only the main one. A
  from-zero migration test that builds into a fixed name such as
  `<app>_<topic>_migration_test` collides with itself in exactly the same way.
  Every app keeps this in `tests/databases.py`; `media`'s is the reference.

**Runs are isolated only when, besides the above:**

- no test writes outside `tmp_path` (a fixed file path is a fixed database
  name by another route), and
- no test creates a cluster-wide object — `CREATE ROLE`, a tablespace, a
  database with a fixed name — since those are shared by every database on the
  server.

**All five apps meet this, and a new test that breaks it is a defect.** One
fixed name brings the collisions back for every run of that app, and a session
cannot tell from the outside that it has happened.

One database per run is also the prerequisite for running tests in parallel
within one run (pytest-xdist, one database per worker). Whether to do that is
a separate decision, not part of this one.

### Migration tests: what is permanent and what is retired

Two kinds of test guard migrations, and they have different lifetimes.

**Generic guards stay forever:**

- the chain builds from zero and the result matches the models;
- there is exactly one head;
- the release round trip, below.

**A revision-specific test** — one that exercises what a particular revision
does to existing data — is written in the same branch as its revision. It is
deleted only once that revision is **deployed**, not merely held by `main`,
since the box can lag `main` (see "How a deploy runs"). The evidence is
**the latest Deploy run for `main`'s head commit finished green**
(`gh run list -R cg1618-apps/<app> -w deploy.yml -L 1`, its sha checked
against `main`'s). That needs no route to the box: `bin/deploy` runs the
migrations and reports success only once the health check answers, so a green
run for that commit means production is at its head revision. A run still
pending — the runner offline, or a gated release awaiting approval — is not
evidence. The deletion is a separate test-only pull request, swept once per
release — never the branch that adds the revision, and never on the strength
of a merge alone.

**A test finds the revision before its own through the migration tool's script
directory**, never by a hard-coded parent id. Reparenting a revision to fix
two heads (`CLAUDE.md`, "Git Branches") changes its parent, and a test with
the old id written into it would then test the wrong step without failing.

### The round trip covers the release, not one step

The round-trip test downgrades to **the revision `origin/main` is at** — what
a rollback of the release would do — then upgrades back to head and compares
the schema with the one it started from. When `dev` holds no revision beyond
`main`, it falls back to one step (`-1`).

One step is not enough, because concurrent sessions put several revisions into
one release, and a downgrade of only the head leaves every earlier one in the
release unexercised until the day it is needed. Each app implements this with
its own migration tool.

## A pull request that changes only docs passes in seconds

Every repository's `ci.yml` - this one and each app's - opens its `test` job
by classifying the pull request. If every changed file is under `docs/` or is
a Markdown file anywhere (`README.md` and `CLAUDE.md` included), every later
step is skipped and `test` passes at once; anything else, an empty diff
included, runs every step.

The job itself always runs, because `test` is the required check. A
workflow-level `paths-ignore` would skip the whole workflow, report nothing,
and leave a docs-only pull request blocked by a check that never arrives. The
classification is a `git diff` of the pull request's base and head, so it
fails the job rather than passing it if the diff cannot be computed. A
documentation change therefore merges as fast as review allows, and still
goes through a pull request.

The classifying step's log names every file it found that is not a doc, so a
run expected to be fast that ran everything says which file caused it.
