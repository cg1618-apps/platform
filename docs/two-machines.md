# Two development machines

Work is developed on two machines, **company** and **personal**, and is often
stopped halfway on one and continued on the other. `CLAUDE.local.md` says which
one you are on: it is gitignored, each machine writes its own, and it is never
copied across or committed.

- **`personal` names the machine, not the place it is in.** It is a laptop and
  is often away from home. "Home" means the house the box stands in and its
  network.
- **The box is neither of the two** and never takes part in a handover. It is
  production: it takes code from `main` and data from its own dumps.

## What travels, and how

- **Code travels by git (`origin`). Nothing else does.** `.env`,
  `credentials.json`, `CLAUDE.local.md`, virtual environments, `node_modules`
  and build output are per-machine and are recreated where they are needed.
- **Database contents travel by whatever channel that app defines**, and each
  app documents its own. `media` uses a Google Sheet, written by an admin
  action and read back by another. An app with no channel moves data by dump
  and restore, or not at all.

## Reaching the box

**Only personal can.** `ssh homelab-tunnel` goes through Cloudflare and works
wherever the laptop is. `ssh homelab` is the direct LAN route and works only at
home, so a timeout on it usually means the laptop is elsewhere, not that the
box is down. Company has no SSH access, by choice: work that needs the box is
done on personal.

## Before switching away

1. Push your commits.
2. Write any half-done state into `docs/`. The next session starts blank, and
   the branch name is the first thing it cannot guess.
3. Run whatever backup the app defines, if data changed.

## After switching in

1. `git fetch origin` and check out the branch you left work on. A bare
   `git pull` leaves you on the wrong branch with the right-looking history.
2. Start the development database.
3. Install dependencies if they moved.
4. Run migrations **before** restoring any data.
5. Build whatever the app serves from a build directory.

`media`'s per-machine detail is in its `docs/switching-environments.md`. Read
the state from the machine rather than from memory.

Personal also keeps a clone of the archived `cgentle1618/anime_site`, for
nothing but the gitignored `static/covers/` it holds.
