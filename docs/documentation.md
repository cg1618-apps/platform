# Documentation and house style

What consistency between the apps covers, and how docs are organised. The rules
are in `CLAUDE.md`; this page holds the detail and the reasons.

## Why `media` is the reference

Apps written by different sessions at different times diverge unless something
says not to. Someone moving from `food` to `art` should recognise the layout,
the naming and the shape of the code. `media` is the oldest and largest, so it
is where a convention is looked up. Read the actual file rather than the
pattern you expect it to have: copying a convention you half-remember is how
two apps end up almost the same.

**The reference is read, not right.** Read it rather than the neighbours, since
three apps agreeing may be three inheritances of one decision nobody made, and
ask it why, because what reads as a convention may be a starting point that was
never revisited. An app that finds the reference wrong and says so is this rule
working. The instances are in
[the decision file](notes/decisions/2026-09-19-media-is-the-reference-because-it-is-read.md).

Copying `media`'s *conventions* is the default. Copying its *stack* is each
app's own decision. `art`'s stopwatch is the feature most likely to want a
different shape, so it is decided deliberately rather than by inheritance.

## What consistency covers

- **Backend**: project layout, module and package naming, route paths, request
  and response schema style, the error shape and which status codes mean what,
  settings, logging, migration naming.
- **Frontend**: directory layout, component and file naming, how state is held
  and data is fetched, routing, the shape of a list page and a detail page,
  forms, tables, and the loading, error and empty states. Also the visual
  language: spacing, typography, colour and control style.
- **Tests**: where they live, how fixtures are named and what they are for, what
  a test is called, and what a negative test has to set up to bite.
- **Tooling**: formatter and linter configuration, the dev script, the worktree
  helper, CI job names.

## Docs pages

- `media/docs/` is the shape to copy: API, data model, business logic,
  authorization, testing, `notes/decisions/`. An app need not have every page,
  but the ones it has are named and organised the same way.
- Docs describe what is true now, and land in the PR that changes the
  behaviour. A behaviour change with no doc change is unfinished, and its doc
  is never split into a PR of its own.
- **Keep pages small.** About 3,000 words is the limit. A topic that outgrows it
  is split into a folder beside the page: `api.md` stays as the index and says
  which page to read, and `api/` holds one page per sub-topic. Links to the
  original page keep working. Small pages are cheap to load, and two PRs are
  less likely to edit the same one.
- **One statement of each rule.** Other pages link to it. A claim worth stating
  once is usually stated twice, in a preamble and again in a table, and
  correcting one copy leaves the other asserting the old thing.
- **Do not narrate the code.** A page says what happens and why it must, not
  which timer is cleared on which line.

## Decisions

**One file each: `docs/notes/decisions/YYYY-MM-DD-<topic>.md`**, with a
`# Title`, the reasoning, and the alternatives that were rejected. This applies
to every repository.

- **Two PRs that each add a file cannot conflict.** Several PRs appending to one
  shared file conflict on every merge after the first, and each conflict costs
  another full CI run.
- **No index.** A list of entries is itself a file every PR appends to. The
  date-prefixed names are the index, and the directory's `README.md` explains
  the convention and lists nothing.
- **The why, not the what.** Present-tense behaviour, rules and schema go on the
  matching page, and procedure goes next to the thing it operates.
- **Delete a decision when it stops binding.** Git keeps the history. A reversal
  gets its own new file, and the file it overturns is deleted in the same
  commit.

## Work-tracking docs

A status document duplicates the branch, the PR and the commits, goes stale
between them, and becomes a file several sessions write to at once. So there is
none, and these three hold only what a branch cannot:

- **`docs/open-items.md`**: known defects and unmade decisions nobody is
  working on.
- **`docs/to-do-next.md`**: decided work nobody has started, **in the order it
  is to be built**. Each item is a short statement and a pointer to its design.
  The order is a decision too, and no branch records it. An app with nothing
  queued needs no such file.
- **`docs/switching-environments.md`**: machine state that is not derivable from
  the code, such as which database is at which revision and where the recovery
  dumps are. Read it from the machine when you update it.

None has a status column, claiming, dates, session labels or past-tense
entries. An item in the first two is closed by deleting it in the change that
settles it.

## Finishing a plan

Two edits, in the same commit:

1. **Move what is worth keeping out of the spec and plan**: rationales and
   rejected alternatives to a decision file, present-tense behaviour to the
   matching page, procedure next to the thing it operates. Write it as it ended
   up, not as it was designed.
2. **Delete the spec and the plan.** Documents under `docs/superpowers/` are
   working scaffolding. A surviving spec describes the system as it was
   imagined in the same confident tone as an accurate page, and nothing on its
   face says which it is.
