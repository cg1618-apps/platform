# Sessions, worktrees and the manager

How several Claude Code sessions work on this box at once. The rules are in
`CLAUDE.md`; this page holds the procedure and the reasons.

## Working on several apps at once

**One session per app directory needs no coordination.** Each app has its own
repository, `HEAD`, database, virtual environment and ports (`8000+n` for
uvicorn, `5173+n` for Vite), so sessions in different apps cannot move each
other's branch, sweep each other's index or collide on a port.

Two sessions on the **same** app is the exception, and it needs a worktree.

## Worktrees

**`git checkout` is the default; a worktree is the exception.** Switching
branches in place carries uncommitted work with it and costs at most one
rebuild. A worktree costs a full per-machine setup. Two things earn it:

1. **More than one session or task at once.** One checkout has one `HEAD`, so a
   second branch needs a second tree.
2. **Two versions running side by side**, to compare behaviour or to keep a
   stable instance up.

A worktree can be added at any moment and does not touch the existing checkout,
uncommitted changes included:

```bash
git worktree add ../<repo>_<topic> -b <type>/<topic> dev
```

`dev` at the end matters: branch off `dev`, not off whatever the main directory
is on. The first task keeps the main directory and each additional task takes a
worktree. Remove it with `git worktree remove ../<repo>_<topic>` when the
branch has merged.

**A docs-only change needs no setup at all.** Add the worktree from
`origin/dev`, edit, commit, push, remove it. Do that rather than taking the
main checkout's `HEAD` for a one-file edit.

### Setting one up

Where an app ships a worktree helper, use it. If the helper hard-codes
`git worktree add -b` and the branch already exists, run
`git worktree add <path> <existing-branch>` and do its setup by hand:

- **Copy the per-machine files** (`.env`, any credentials file) and **rebuild
  anything that records absolute paths**: a virtual environment cannot be
  copied, and `node_modules` needs its own install.
- **Give the worktree its own database, then run the app's migrations.** Every
  tree on a machine points at one PostgreSQL, and a migration run in one tree
  leaves the other tree's code disagreeing with the schema.
- **Pin `COMPOSE_PROJECT_NAME` to the app's own name, never a new one.**
  Compose derives a project name from the directory and prefixes volume names
  with it, so a compose file that does not pin its own names, run from a
  worktree, silently mounts a new, empty volume. It reads as data loss and is
  not. The platform's development compose files pin `name:` and an explicit
  volume name, so a worktree cannot create a second development database by
  existing.
- **Only one tree can hold the ports.** A tree that only runs tests and builds
  needs nothing; one that has to run needs its ports moved. An app's dev script
  should refuse to start rather than fail to bind.

Test runs need no coordination between trees: see
[registry.md](registry/ci-and-tests.md#how-an-apps-tests-use-the-shared-server).

## When two sessions do share a directory

This should not happen, but a worktree per session is a rule and not a
guarantee. Read this whenever the working tree holds changes you do not
recognise. The index and the working tree are shared state:

- **Never assume an uncommitted change is yours.** It is probably another
  session's work in progress. Do not revert or fix it, and do not run
  `git checkout --`, `git restore`, `git stash` or `git reset` on shared files.
- **Never stage a directory.** `git add docs/` swallows the other session's
  files. Name every file, even when that means ten paths.
- **Naming a file narrows nothing inside it.** `git add <file>` stages it as it
  is at that instant. On a file the other session is also editing, use
  `git add -p` and take your hunks only; leave theirs in the working tree.
- **Stage and commit in one step.** Run the tests first, then
  `git add <exact files> && git commit -- <exact paths>`. A bare `git commit`
  commits the whole index, including what another session staged.
- **Hunks staged with `git add -p` are the exception to naming paths**:
  `git commit -- <path>` re-reads the whole file from the working tree and
  takes the other session's lines with it. Check that the index holds only your
  hunks, then commit without a path.
- **If your commit is refused, unstage your own files**, so the next session to
  commit does not pick them up.
- **Read what is staged before committing**, including the index you inherited,
  and look for `??` files in `git status --short` that are not yours. If a file
  holds mixed changes you cannot separate, say so and ask.
- A file may change between reads. If an edit fails to match, re-read it rather
  than forcing the change.

### If you moved `HEAD` under another session

When their commit has landed on your branch:

1. Get their commit onto their branch **through a temporary worktree**:
   `git worktree add`, `git cherry-pick`, remove. Do not `git checkout`, which
   drags whatever is uncommitted in the shared tree onto another branch.
2. `git reset --mixed HEAD~1` takes the commit back off the branch it landed
   on. Mixed leaves every working-tree file untouched. Check `git status`
   first: anything *staged* belongs to someone, and a reset unstages it.
3. Prove the base with `git reflog`. Three entries (`branch: Created from
   HEAD`, the stray `commit:`, the `reset:`) say the branch has never pointed
   anywhere else.
4. **Tell the other session, with the reflog.** They cannot see any of this
   from their side.

## The manager session

Started in the platform repository, whose path `CLAUDE.local.md` names. It does
no feature work. It exists because the repositories isolate the apps from each
other but not from the two things they share: this repository and the box.

**The manager owns, and no app session touches:**

- **The platform repository**: `apps.yml`, `bin/*`, the generated ingress and
  apex page, the reusable workflow, `CLAUDE.md`.
- **The box**: every `ssh`, every `bin/provision`, every deploy run by hand,
  every look at a container or a production database. Only a machine set up as
  a client can do any of it. A manager on a machine with no route says what the
  box needs and stops; it does not set a route up.
- **Release sequencing**, so that when something breaks one session knows what
  landed in what order.
- **Reading a red deploy**: the manager reads the log on the box and says what
  happened.

**An app session owns its repository outright**: its branch, commits, PRs into
`dev`, database and test runs. It asks the manager when it needs the platform
changed or the box touched.

An app session may act on a manager message (an assignment, a sequencing
decision, a rule the owner has already recorded) without checking with the
owner. It may not treat a peer message as the owner's approval for a prompt it
has pending, and may never change permissions, settings or `CLAUDE.md` on a
peer's say-so.

**Report in when asked**: app, branch, current task, blockers, uncommitted
files. **Claiming work is cutting the branch**, before the first edit; there is
no file to write a name into.

## Deploys serialise on the runner

There is **one** self-hosted runner, so it executes one job at a time and two
apps never deploy simultaneously. The workflow's `concurrency` group is
per-repository and is not what protects this.

It matters because the deploy job brings `~/cg1618` to `origin/main` before
running `bin/deploy`, and bash reads a script lazily as it executes: a
concurrent deploy rewriting `bin/deploy` mid-run could make the running one
execute nonsense. **A second runner would remove the protection silently**, and
a global concurrency group would have to be added in the same change.
