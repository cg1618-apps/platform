# Git workflow

How a change travels from a branch to production, in every repository. The
rules themselves are in `CLAUDE.md`, "Git Branches"; this page holds the
procedure and the reasons.

`origin` is `https://github.com/cg1618-apps/<repo>.git` for every repository in
the organisation, this one included.

## Starting a task

```bash
git checkout dev && git pull origin dev && git checkout -b <type>/<short-topic>
```

If you have already started editing on `dev`, `git checkout -b` carries the
uncommitted changes onto the new branch. Do that rather than undoing them.

**Check who else is in the directory first.** `HEAD` belongs to the working
tree, not to the session, so `checkout -b` moves the branch under every other
session there, mid-edit, and tells none of them. Their work may be fully
committed, so a clean `git status` shows nothing.

```bash
git reflog -8          # HEAD moves you did not make = someone else is here
git worktree list      # who has already moved out
```

Unfamiliar entries in either, or uncommitted files you do not recognise, mean
take a worktree: [sessions.md](sessions.md#worktrees).

The branch and its commits should agree about what kind of change it is:
`feat/role-locks`, `fix/guest-pipeline-409`, `docs/git-workflow`. Several small
commits on a branch are fine; so is one commit covering several modifications.

## Into `dev`

`dev` is the integration branch. A feature branch reaches it by pull request so
that the repository's checks run **before** the work lands. CI does not run on
a push to a branch, so a branch that was never PRed has been checked by nothing
but you.

Creating the branch, committing, pushing, opening the PR and merging it need no
approval: CI checks the work, and `dev` reaches production only through a
release.

### While a PR is open

Check its full status about every 10 minutes, even while a background wait is
running:

```bash
gh pr view <n> --json state,mergeable,mergeStateStatus,statusCheckRollup
gh api graphql -f query='{repository(owner:"cg1618-apps",name:"<repo>"){mergeQueue(branch:"dev"){entries(first:20){nodes{state pullRequest{number}}}}}}'
```

A PR rarely fails by closing. It fails by staying open: it turns `CONFLICTING`
when a sibling lands, drops out of the queue as `UNMERGEABLE`, or sits on a red
check. A wait loop that exits only on "no longer `OPEN`" sees none of those, so
it must also exit on `CONFLICTING`, `DIRTY`, `UNMERGEABLE` or a failed check,
and wake at least every ~10 minutes to report. When the status changes, act on
it (fix the conflict, re-queue) and tell the owner.

When several PRs touch the same files, expect the later ones to conflict once
the earlier ones land, and recheck each one after each merge.

### Why PRs are not stacked

Every branch comes off `dev`. When work B needs work A's unmerged code, put
both on **one branch with two commits**. Stack only when the two must be
reviewed separately, and then the parent merges **first** and the child is
rebased onto `dev` and re-pushed **before** it is merged.

A branch that conflicts with another is loud: git refuses and you fix it. A
stacked PR merged in the wrong order is silent. GitHub merges the child into
its base branch instead of retargeting it, so `dev` never receives it and
nothing says so. `git merge-base --is-ancestor` answers whether the work
landed.

## Into `main`: the release

`main` is production. It moves only by a PR merged from `dev`, and that merge
is the only thing that deploys.

1. Check whether the release adds or modifies a migration. In an app:

   ```bash
   git fetch
   deploy/migrations added origin/main origin/dev    # any output = gated
   ```

   If the check cannot be run, the deploy is unclassifiable, which takes the
   gated lane anyway. The platform repository has no gated lane.
2. Show the owner the title and body, **and say whether the release will need
   their approval after the merge**. Say so when the answer is no, too. Wait.
3. When the text is approved, open the PR. Give the link and its CI status, and
   say again whether it is gated. **Stop.** Approving the text is approval to
   open, never to merge, and a plan that went on to merge is not approved
   because the step before it was.
4. The owner merges it by hand.
5. **On a gated release the merge is not the end.** The deploy waits for the
   owner's approval in the app's `production` environment, and nothing reaches
   the box until they give it. When they say "merged" or "done", remind them of
   that before anything else, with the link to the waiting run:

   ```bash
   gh run list -R cg1618-apps/<app> -w deploy.yml -L 1
   ```

6. What follows a release (pulling the platform on the box,
   `docker compose up -d`, watching the deploy) waits for the owner to say it
   is merged, and on a gated release for the deploy to go green.

Promoting `dev` to `main` is its own decision, and the owner asks for it in
words. Do not infer it from a merge.

In a coordinated multi-session run the manager decides the order the release
PRs are opened in and tells the owner, who merges them. A merge into `dev`
needs no sequencing.

## After a merge: "merged" and "done"

Both mean the merge succeeded. They differ in whether the branch is finished
with.

- **"merged"**: there is more to do on this work. Keep the branch, its worktree
  and its database. Pull `dev` if you need the merge.
- **"done"**: the branch is finished with, whichever branch the PR went into.
  Tear it down without being asked:

  ```bash
  git checkout dev && git pull origin dev
  git branch -d <branch> && git push origin --delete <branch>
  git worktree remove ../<repo>_<topic>              # if it had one
  # and drop the scratch database that worktree was given, if it had one
  ```

  **The database goes with the branch**, because one left behind is one
  somebody later has to guess about. Ask first if there is a reason to keep it:
  another tree points at it, or follow-up work would only rebuild it.

When the owner says neither word, ask which it is. On a `dev` PR you merged
yourself, make the same call unprompted: tear down unless the work continues.

## Migrations and branches

**The database does not follow the branch.** Files switch instantly; the
migration version table does not. Leaving a branch whose migrations you have
run leaves the local database *ahead* of the code you switched to, and the app
fails on a column its models still declare. Every session on the machine that
uses that database sees the same failure. **Downgrade before you leave a branch
whose migration you ran**, and upgrade after switching in. If you are the one
seeing `column <x> does not exist`, suspect an unmerged migration on somebody
else's branch before you suspect the data.

**A clean git merge proves nothing about the revision graph.** Two migrations
that never touch the same file still collide when both name the same parent:
two children of one revision is two heads, and a migration tool refuses to run
with more than one. Git merges them cleanly, GitHub reports no conflict, and
merging `dev` into your branch has nothing to resolve. Run the tool's heads
command after rebasing or merging `dev` in, whenever your branch adds a
revision and another branch has landed since you branched.

**Fix by reparenting, not renumbering**: point the new revision's parent at the
new head. The revision id may already be applied to a database, and changing it
strands that row in the version table.

Two variants the heads command does not catch:

- **A stale parent written in prose.** A spec or plan naming the head it was
  drafted against is invisible to a tool that reads revision files. Re-check a
  plan's revision id when you execute it, not when you wrote it.
- **Heads plus an incremental upgrade is not proof the chain builds.** Both run
  against a database that already holds the earlier revisions. The from-zero
  proof is a test that runs the real command against a scratch database. Say
  which of the two you ran.

Each app names its own tool and commands in its own docs.

## Nothing in git mentions AI

The history records what changed and why; who or what typed it is not part of
that record. The rule is written in `CLAUDE.md` rather than left to a session's
memory because a memory is one machine's and these repositories are developed
on two.

If a commit already carries such a trailer and its branch is unmerged, fix it
in place with `git commit --amend` (or a rebase for an older one) and
`git push --force-with-lease`, which updates an open PR. Once the commit has
reached `dev` or `main`, history is not rewritten.

## Executable files

`core.fileMode` is false on the development machines, so the executable bit is
never picked up from disk. `git commit -- <pathspec>` also re-diffs the named
files against the working tree and can silently reset a mode that was just set.
A deploy script committed non-executable fails on the box with `Permission
denied` and nowhere else.

```bash
git update-index --chmod=+x <path>
git commit ...
git ls-tree HEAD -- <path>     # reads the commit: the only check that answers
```

`git ls-files` reads the index and can show `100755` while the commit holds
`100644`. An app's CI should assert the mode as well.
