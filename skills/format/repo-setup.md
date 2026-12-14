# Setting up a repo

Do this the first time the change or bootstrap skill runs in a repo that has no `.specs/` directory.

1. Create `.specs/README.md` from the template below. Fill in the narrative; leave the tables with their headers.
2. Offer to add the snippet below to the repo's `CLAUDE.md` (create the file if there is none). Show the snippet and
   ask before writing. If the user declines, carry on: the skills work without it, but people and agents working
   without the plugin will not know the specs exist.

Specs are extracted one area at a time, when a change first touches an area. Nobody has to spec the whole system
before starting.

## README template

```markdown
# <System name>: specs

<One paragraph: what the system does, for someone who has never seen it.>

## Invariants

**SYS-R1** <something that holds everywhere>

## Parts

| Part | What it is | Defined in |
|---|---|---|

## Areas

| Area | Prefix | Covers |
|---|---|---|

## Inactive

<Features that exist but cannot be reached, each with a pointer to its area file.>

## Not yet specified

<Behavior known to exist that no area covers yet, one line each.>
```

Leave out a section that would be empty.

Notes on the README:

- The parts table has one line per part. State and life are in the area file that defines the part, and only
  there, so that the two cannot drift apart.
- "Covers" says in a phrase what behavior the area owns. Together with the parts table this is the lasting record of
  who owns what. Keep it current: when a change adds an area, or moves a part or a behavior from one area to
  another, the README changes in the same change.
- With subsystems, the top README keeps the narrative, the invariants and a subsystem index; each subsystem README
  has its own parts table and area index.

## The CLAUDE.md snippet

```markdown
## Specs

Behavior specs live in `.specs/` (start at `.specs/README.md`). They say what the system does, never how.

- A behavior change starts in the specs: update them, get the change approved on its review page, then change the
  code. With the SpecMarshal plugin: `/specmarshal:change <what you want>`.
- If code was changed directly and behavior changed with it, update the specs in the same change
  (`/specmarshal:sync`).
- If specs were edited directly, bring the code in line with them before the work is done.
- Review format: markdown
```

The last line sets how review pages are produced in this repo: `markdown`, `html` or `artifact`. A request can
override it for one change ("review as html").
