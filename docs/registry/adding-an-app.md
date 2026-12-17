# Adding an app

## `repo: null` — an entry the platform itself owns

Every other entry in `apps.yml` is an application in `cg1618-apps/<name>`. **`logs` is not.**
Grafana, Loki and Alloy are services in this repository's
`docker-compose.prod.yml`, so there is no repository to clone, no deploy
workflow, nothing for `bin/provision` to do and no schema to migrate. `repo:
null` says exactly that, the way `database: null` says "no database".

**Why it is in the registry at all**, when the apex page — also infrastructure,
also in this repository — deliberately is not:

`bin/check-exposure` iterates `apps.yml`. A `cloudflare-access` hostname that
is absent from `apps.yml` is a hostname **nothing probes**, and a DNS record
with no Access application behind it looks identical to a working one from
everywhere except the open internet. That is precisely what happened to `art`.
An unauthenticated Grafana is worse than an unauthenticated anything else here,
because it holds every application's logs — so the argument that keeps the apex
page out (it is a rendering of the registry, it authenticates nobody, nothing
is at stake) is the argument that puts this one in.

It also reserves the port. `apex` listens on **8007** and has no entry, so
nothing stops a future app claiming 8007 and colliding with it; `logs` at 8008
cannot be taken that way.

`bin/validate_apps.py` refuses three things alongside a null `repo`, rather
than ignoring them:

| Also declared | Refused because |
| --- | --- |
| `migrations: true` | there is no `deploy/migrations` hook and nothing would ever run one |
| a `database` | `bin/provision` finds the checkout via `repo`, so it cannot provision this entry |
| a `path` | there is nothing to check out |

The `repo` **pattern** still applies when the value is present: an exemption
for null is not an exemption for a wrong name. `bin/provision` refuses such an
entry by name before it looks at anything else, because "declares no database"
would also be true and would send the reader after the wrong thing.

Two alternatives were rejected. A made-up `cg1618-apps/logs` would put a
repository in the registry that does not exist, so `bin/provision` would clone
nothing and the entry would lie. Emitting the hostname unconditionally from
`bin/generate_ingress.py`, like the apex rule, would route it while leaving it
outside the only check that asks whether the gate is real.

The apex page renders every entry, so it lists `logs`. That costs nothing:
every hostname with a Cloudflare certificate is already in the public
Certificate Transparency logs, so hiding it from the apex page would hide it
from nobody.

## Adding an application

1. A pull request to this repository adding its `apps.yml` entry, with
   `status: planned`. The hostname, port and database are reserved from that
   moment; nothing is routed yet.
2. `bin/provision <app>` once, when it exists.
3. A new repository in `cg1618-apps` satisfying **the app contract**. Every
   item is something `bin/deploy`, `bin/health` or `bin/rollback` assumes, and
   an app that differs fails in a way that says nothing about the cause:

   - **A container on the port `apps.yml` assigns**, answering the
     `health_path` declared here.
   - **`docker-compose.prod.yml` at the repository root.** All three scripts
     name that exact path — `bin/health` refuses outright when it is missing,
     which at least says so; `bin/deploy` and `bin/rollback` reach it through
     compose and fail later and less clearly.
   - **The app's image is built as `<app>-app:local`.** `bin/deploy` tags the
     outgoing image `<app>-app:previous` before it pulls, and `bin/rollback`
     swaps that tag back. An app whose service builds to some other name
     prints "no current image - first deploy" on **every** deploy and freezes
     on **every** rollback, with nothing else wrong and nothing pointing at
     the name.
   - **`DATABASE_URL` from the environment**, and a `main` branch that is
     production.
   - **A `production` environment in the app's repository, with the owner as a
     required reviewer.** This is the approval gate the deploy workflow's
     migration lane waits at, and it is the only item of the contract that
     exists nowhere in either repository's files. Referencing an environment
     that does not exist **does not fail**: GitHub creates it on first use,
     with no protection rules, and runs the job immediately — so an app that
     skipped this would deploy a schema migration unattended, in a green run,
     with the gate present in the workflow and meaning nothing.

     `bin/provision` arms it, and prints the command rather than failing when
     `gh` is missing or not logged in on the box. To do it by hand — and it
     must be this command, reviewers included, because a bare `PUT` creates
     the environment with **zero** protection rules, which is exactly the
     state this item exists to prevent:

     ```bash
     gh api -X PUT repos/cg1618-apps/<app>/environments/production        -F 'prevent_self_review=false'        -F 'reviewers[][type]=User' -F "reviewers[][id]=$(gh api user --jq .id)"
     ```

     `-F` rather than `-f` on every one of them: `-f` sends each value as a
     JSON string, and `prevent_self_review` is a typed boolean, so the API
     answers 422.

     **Both halves of this have now been observed rather than read.** The
     `PUT` was run on 2026-09-20 against `cg1618-apps/platform`, a repository
     with no environments at all, and created one from nothing:

     ```
     before  {"count": 0, "names": []}
     after   {"name":"production","rules":[{"type":"required_reviewers",
              "prevent_self_review":false,"reviewers":["cgentle1618"]}]}
     ```

     — then deleted again, because the platform has no deploy workflow and
     should not carry an environment. It was tested there rather than on an
     app precisely so that no app's gate was disarmed, even for seconds.

     And `verify-gate`'s `GET` of the same endpoint ran for real in `food`'s
     and `travel`'s releases, both of which took the gated lane and reported
     `verify-gate: success`. Neither call is reasoning from documentation any
     more. The workflow's `verify-gate` job asks the API
     whether the environment really has required reviewers and refuses the
     deploy when it does not, so an app that was never armed fails loudly
     instead of deploying.
   - **An executable `deploy/migrations` if — and only if — its `apps.yml`
     entry says `migrations: true`.** The two must agree: `bin/deploy` refuses
     when the registry declares migrations and the commit being deployed
     carries no runnable hook, and refuses just as loudly when it declares none
     and a hook exists anyway.

   `deploy/migrations` is how the platform asks an app about its own schema,
   because reading a version table, deciding what a deploy adds and reversing a
   migration are all specific to the tool an app chose. The platform does not
   run the migration tool itself, even where every app happens to use the same
   one: which revisions are irreversible, and how that is marked, is the app's
   knowledge, and a platform running `alembic downgrade` directly would have to
   carry every app's marker convention and would get it wrong silently the
   first time an app chose a different one. The hook answers three
   subcommands:

   - **`current`** prints the revision the database is at, read from the
     database rather than from the image. **An app whose schema has never
     been migrated has no version table at all, and the answer there is
     `base`, not an error** — that is every app's first deploy, and a hook
     that fails instead refuses the very deploy that would create the schema.
     `base` is Alembic's name for the point before the first revision and a
     real `downgrade` target, so a rollback recorded against it reverses the
     whole schema and restores a dump that was taken empty.
   - **`added <from> <to>`** lists the migration files a deploy would add, and
     prints nothing when there are none. Printing nothing and failing are
     opposite answers: the platform refuses on a non-zero exit rather than
     reading it as "none".
   - **`downgrade <target>`** reverses to that revision, and **must refuse —
     non-zero, having reversed nothing — any revision whose author declared it
     irreversible.** This is the one part of the contract that protects data
     rather than availability. Reversing such a migration does not restore
     what it removed; it invents something in the shape of it, and it does so
     unattended, on the box, in the minute after a failed deploy. A partial
     downgrade is worse again, because the schema then matches neither image.

     The media tracker's marker is the literal line `irreversible = True` in
     the revision file, and its hook greps the revisions between the current
     head and the target for it before running anything. Another app may mark
     it another way; what the platform requires is that the hook knows the
     marker and stops.

   **On a `--ci` deploy the hook is read from the commit being deployed, not
   from the checkout on the box.** Both questions asked before the pull are
   about the incoming code, and the outgoing hook has no better claim on
   either: `added HEAD origin/main` asks which revision files arrive, and
   `current` asks the database, which no version of the hook changes. Reading
   the checkout's copy instead breaks two things that matter — an app's first
   deploy, whose checkout was cloned to provision it and so predates its own
   hook, and any fix TO a hook, which would have to be carried to the box by
   hand before the run that ships it could use it. `bin/deploy` writes the
   incoming copy to `deploy/.migrations-incoming` beside the real one, because
   the hook finds its app root from its own path, and removes it on exit. A
   manual run has no such gap and uses the checkout in front of you.

   The hook is called with **`PLATFORM_DIR` exported**, naming the platform
   checkout. A hook that needs the shared PostgreSQL — `current` does — reaches
   it through `${PLATFORM_DIR}/docker-compose.prod.yml` rather than guessing a
   path that is right until the checkout moves. `bin/deploy`, `bin/rollback`
   and the workflow's `classify` job all export it.

   **`added` must answer from the git checkout alone — no database, no
   containers.** Only `current` and `downgrade` may touch the database.
   `added` is asked on a **GitHub-hosted runner** as well as on the box, where
   there is no PostgreSQL, no compose project and no `.env`. The first app
   whose `added` shells into compose would fail there on every push, `classify`
   would gate on the failure, and every one of that app's deploys would need
   an approval for good — correct, in a green run, and permanent.

   An app whose entry says `migrations: false` has no hook and needs none:
   `bin/deploy` skips both the recorded revision beside the dump and the
   approval gate, and `bin/rollback` goes straight to the image swap.

   - **A deploy workflow that calls the platform's, and does nothing itself.**
     `.github/workflows/deploy.yml` in the app repository is one decision and
     nothing else — copy it exactly:

     ```yaml
     name: Deploy

     # main only. main is production, and the box's checkout of this app
     # tracks main, so this trigger and that checkout are the same decision
     # stated twice.
     on:
       push:
         branches:
           - main

     jobs:
       deploy:
         uses: cg1618-apps/platform/.github/workflows/deploy-app.yml@main
         with:
           app: travel
     ```

     `app:` is the name spelled exactly as `apps.yml` spells it; everything
     else — the classify job, the approval gate, the per-app concurrency
     group, the exit-2-only rollback — lives in the reusable workflow and is
     not an app's to restate. One optional input exists, `runs_on`, a JSON
     array of runner labels. A checkout that is not at `<apps dir>/<name>` is
     the registry's `path:` key, not a caller's input — see above.

     **The app's workflow must not name the self-hosted runner itself**, and
     must not carry a `pull_request` trigger anywhere near this job. The
     reusable workflow is `workflow_call` only for that reason; a caller that
     adds a trigger of its own hands the same catastrophe back.

     **Nothing enforces that, and it is worth being exact about why.**
     `tests/test_deploy_workflow.py` can only read the workflows in *this*
     repository; the platform cannot see, let alone fail, what an app repo
     commits. A fork's pull request against an app repository runs in the base
     repository's context, so a `pull_request` trigger there would reach the
     box. Today the rule is **honour-system: a line in this document and a
     line in the workflow's header comment.**

     Three things would actually enforce it, none of them done:

     - a **runner group restricted to selected repositories**, so a repo that
       was never listed cannot resolve the `homelab` label at all;
     - an **organisation Actions policy requiring approval for all outside
       collaborators**, so a fork's pull request does not run unattended;
     - **shipping the trigger test to app repositories** as a reusable CI
       workflow, so each app fails its own pull request the way the platform
       fails its own.

     The first two are settings rather than code, and the third is the only
     one this repository can make true by itself.

4. When it can actually serve, one line: `status: live`. That is the change
   that routes its hostname and links it from the apex page.

It never touches `media` or any other app.
