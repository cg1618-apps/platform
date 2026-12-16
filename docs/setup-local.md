# Local development setup

Last verified: 2026-10-09

This page takes a Windows machine with nothing on it to a working copy of the
whole project: the platform checkout, all five apps cloned inside it, the shared
development PostgreSQL, and each app running on its registered ports.

It covers what the apps have in common. Each app's own `docs/` holds what only
that app needs, and `media/docs/setup-local.md` is the full walkthrough for the
largest of them: its API keys, `credentials.json` and the rest. The box is not
set up this way. See [shared-stack.md](shared-stack.md) for that.

## 1. Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Python | 3.13 | Every app's `dockerfile` builds on `python:3.13-slim`, and CI uses it too. |
| Node.js | 20 | What CI and the frontend build stages use. A newer LTS also works locally. |
| Docker Desktop | current | Runs the development PostgreSQL. It is not optional. |
| Git | any | Its bundled Bash is what this repository's `bin/*` scripts and their tests run under. |
| Windows Terminal (`wt.exe`) | optional | The apps' `dev.ps1` scripts open their uvicorn and Vite panes with it. |

**`python3` must work in Git Bash, and by default on Windows it does not.**
`bin/deploy`, `bin/provision`, `bin/health`, `bin/rollback` and
`bin/check-exposure` all shell out to `python3 -c 'import yaml; ...'`, and
`tests/test_deploy.py` runs those scripts. Windows ships an App Execution Alias
named `python3.exe` that is not an interpreter: it prints "Python was not found"
and exits 49, and it sits in `WindowsApps`, ahead of the real Python on PATH. The
three deploy tests then fail with that message and nothing about the failure
names the cause.

Git Bash puts `~/bin` ahead of `WindowsApps`, so a shim there fixes it without
touching the Windows PATH:

```bash
mkdir -p ~/bin
printf '#!/bin/sh
exec "%s" "$@"
'   "C:/Users/<you>/AppData/Local/Python/pythoncore-3.13-64/python.exe" > ~/bin/python3
chmod +x ~/bin/python3
python3 -m pip install pyyaml      # the scripts parse apps.yml
```

`pyyaml` is the only thing those one-liners import. Check it with
`python3 -c "import yaml"` — in Git Bash, not PowerShell, because that is where
the scripts run.

**These scripts must work under Windows PowerShell 5.1.** It is what a stock
Windows 11 machine has, and it is not pwsh 7: 5.1 turns a native command's
stderr into ErrorRecords *when that stderr is redirected*, so with
`$ErrorActionPreference = 'Stop'` a `docker ... 2>&1` throws on output that is
merely progress. `dev-db.ps1` did that in three places and failed on a machine
with only 5.1 while working on one with 7. Anything new that redirects a native
command's stderr goes through that script's `Invoke-Native` helper; `pwsh` 7 is
not a prerequisite and must not become one.

**No native PostgreSQL.** A native server binds 5432 as well and usually wins
the race against the container, so the apps would talk to the native server's
separate, empty database while nothing looks wrong. `dev-db.ps1` and every app's
`dev.ps1` refuse to start while one is running. If one is installed, stop it
from an elevated PowerShell:

```powershell
Stop-Service postgresql-x64-17 -Force
Set-Service postgresql-x64-17 -StartupType Manual
```

## 2. Clone the platform, then each app inside it

```powershell
git clone https://github.com/cg1618-apps/platform.git cg1618
cd cg1618
git clone https://github.com/cg1618-apps/media.git media
git clone https://github.com/cg1618-apps/food.git food
git clone https://github.com/cg1618-apps/travel.git travel
git clone https://github.com/cg1618-apps/art.git art
git clone https://github.com/cg1618-apps/health.git health
```

**Every app sits at `cg1618\<app>`.** This repository's `.gitignore` ignores
those directories, which keeps the histories apart, and each app's `dev.ps1`
looks for `..\docker-compose.dev-db.yml`. It stops if the app is cloned
anywhere else.

Then write a `CLAUDE.local.md` at the platform root and one in each app, naming
the machine (see "Two Development Machines" in `CLAUDE.md`). These files are
gitignored and per-machine. Write new ones here rather than copying them from
the other machine.

### Pulling all of them at once

```powershell
.\pull-all.cmd              # git pull --ff-only in the platform and every app
.\pull-all.cmd -FetchOnly   # fetch everything; touch no checkout
```

The app list comes from `apps.yml`. Entries with `repo: null` are skipped.
Each repository is pulled **on the branch it has checked out**. The script
never switches branches, because that would move `HEAD` under any session
working there. The summary prints every branch and shows any that is not
`dev` or `main` in yellow.

A repository is fetched but not pulled when it has uncommitted changes, a
detached `HEAD` or no upstream. A pull that would need a merge is refused
(`--ff-only`). In every one of those cases the repository is left as it was,
the summary says why, and the exit code is 1.

## 3. The development database

One container holds one database per app, the same arrangement production has.
It belongs to this repository rather than to any app. See
[registry.md](registry.md), "Development databases", for the reason.

```powershell
copy .env.example .env      # set POSTGRES_PASSWORD
.\dev-db.cmd                # start it; .\dev-db.cmd -Down stops it and keeps the volume
```

| | |
| --- | --- |
| Compose file | `docker-compose.dev-db.yml`, project `cg1618-dev-db` |
| Container | `cg1618-dev-db`, `postgres:17`, on `127.0.0.1:5432` |
| Volume | `cg1618_dev_pgdata` |

This repository's `.env` also has the tunnel variables. Those are for the box
and stay empty on a development machine.

**The container creates only the maintenance database.** The first time it
starts, create each app's databases yourself:

```powershell
docker exec cg1618-dev-db createdb -U postgres media
docker exec cg1618-dev-db createdb -U postgres food
docker exec cg1618-dev-db createdb -U postgres travel
docker exec cg1618-dev-db createdb -U postgres art
docker exec cg1618-dev-db createdb -U postgres health
```

There are no `_test` databases to create. Every test run creates its own
`<app>_test_<epoch>_<hex>` database and drops it when it ends, so anything
named `<app>_test_*` belongs to a run and is never a place for real data.

## 4. Each app

Run these in each app's directory:

```powershell
py -3.13 -m venv venv
venv\Scripts\python.exe -m pip install -r requirements-dev.txt
copy .env.example .env                   # POSTGRES_DB is already the app's name; set the password
venv\Scripts\alembic.exe upgrade head
cd frontend; npm install; npm run build; cd ..
.\dev.ps1
```

- **The venv must be named `venv`.** `dev.ps1` and the test commands call
  `venv\Scripts\...` by path.
- **`dev.ps1` starts the development database itself** if it is not running,
  then uvicorn and Vite.
- **Run migrations before you restore any data** into an app's database.
- The app's `.env.example` lists every variable the app reads. `media` needs
  more than the database: its §4 in `media/docs/setup-local.md` lists the API
  keys and the Google service account.

### Ports

Every app's ports come from `apps.yml`, so they are allocated across the whole
machine:

| App | uvicorn | Vite |
| --- | --- | --- |
| `media` | 8000 | 5173 |
| `food` | 8001 | 5174 |
| `travel` | 8002 | 5175 |
| `art` | 8003 | 5176 |
| `health` | 8004 | 5177 |

When a port will not free, free it. Do not start the app on another port: the
next port up belongs to another app. [dev-ports.md](dev-ports.md) explains how
to find the process holding it.

## 5. This repository's own tooling

Only needed for work on the platform itself:

```powershell
py -3.13 -m venv venv
venv\Scripts\python.exe -m pip install -r requirements-dev.txt
venv\Scripts\python.exe -m pytest -q
venv\Scripts\ruff.exe check .
.\dev.cmd                   # the log collector locally; Grafana on http://127.0.0.1:8008
```

`dev.cmd` starts Loki, Alloy and Grafana and nothing else. See
[observability.md](observability.md).

### Claude Code skills

`.claude/skills/` in this repository holds skills for every app: `dev-up`
starts the current app's development servers through its `dev.ps1`, and
`dev-down` stops them, including the stranded reload workers described in
[dev-ports.md](dev-ports.md), and asks before touching any other app's.

A session started inside an app's directory **does not see them** where they
are. Claude Code loads `.claude/skills/` from the repository it is working in,
and each app is a repository of its own. So each machine links them into the
user-level skills directory once, from this repository's root:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
foreach ($s in 'dev-up', 'dev-down') {
    New-Item -ItemType Junction -Path "$HOME\.claude\skills\$s" -Target "$PWD\.claude\skills\$s"
}
```

A junction rather than a copy: the skills stay in git, and a `git pull` here
updates them on this machine with nothing else to do. A junction needs no
administrator rights, unlike a symbolic link. Run it from the main checkout,
not a worktree, because the junction keeps pointing at whatever directory it
was made from.

## 6. Checking it works

In each app:

```bash
venv/Scripts/python.exe -m pytest -q
venv/Scripts/ruff.exe check .
cd frontend && npm run lint
```

In this repository, `pytest -q` collects `tests/` only — `pytest.ini` pins
`testpaths`, because the apps are cloned inside this directory and a bare run
would otherwise walk into four other repositories and fail to import their
dependencies.

Every app shares one PostgreSQL, and test runs need no coordination: each
creates and drops its own database. See "Test runs are isolated by database"
in `CLAUDE.md`.

Each app should also answer on its health route at its uvicorn port:
`/api/health` for `media`, `travel` and `health`, `/health` for `food` and
`art`.
