# SpecMarshal

A Claude Code plugin for spec-driven development. You ask for a change in behavior. Claude updates the behavior
specs, a person approves the change on a review page, and only then does Claude change the code.

The specs say what the system does and never how. They are written so that a product person can read and approve
them, and precisely enough that the system could be rebuilt from them on a different stack.

## The loop

```
/specmarshal:change add a 2-day grace period before late fees
```

1. Claude asks about anything the request leaves open about the behavior.
2. It finds the affected specs in `.specs/`. If that part of the system has no spec yet, it writes one from the
   code first.
3. It edits the rules and scenarios, and a reviewer agent with a fresh context checks them.
4. It writes a **review page**: what changes in plain words, every changed rule with its previous text, what was
   checked and stays the same, and the open questions.
5. **You approve**, or say what should be different. No code has been touched so far.
6. Claude changes the code, writes a test for every changed scenario, and verifies the result against the specs.

## Commands

| Command | Use it to |
|---|---|
| `/specmarshal:change <what you want>` | Make a behavior change, a bug fix, a port or a refactor, specs first |
| `/specmarshal:sync` | Bring specs and code back in line after one changed without the other, or audit an area |
| `/specmarshal:bootstrap <area>` | Write specs for existing code: one area, or the whole system |

You do not have to spec a whole codebase before starting. Specs are written one area at a time, when a change
first touches the area.

## What a spec looks like

```markdown
**FINE-R1** When a loan is returned more than 2 days late, an unpaid fine is charged to its member: $0.25 for each
day late after the first 2.

### FINE-S1 Three days late is charged for one day
Verifies: FINE-R1, FINE-R3
- GIVEN a loan of "Oliver Twist" to Ana, due 2026-03-10
- WHEN the copy is returned on 2026-03-13
- THEN a fine of $0.25 is charged to Ana, unpaid
```

A complete small example, with two spec files and the review pages of a change and of a port, is in
[skills/format/example/](skills/format/example/README.md). The format itself is described in
[skills/format/SKILL.md](skills/format/SKILL.md).

## Review pages

Each change gets one page under `.specs/reviews/`. By default it is a markdown file. A repo can switch to a
self-contained HTML page, or to a published Claude artifact page that people outside the repo can open and comment
on, with one line in its `CLAUDE.md`:

```
- Review format: html
```

## Install

```
/plugin marketplace add Aviah/specmarshal
/plugin install specmarshal@specmarshal
```

The first time a command runs in a repo, it creates `.specs/README.md` and offers to add a short section to the
repo's `CLAUDE.md`, so that everyone working there, with or without the plugin, knows that behavior changes start in
the specs.

## Ports

Because the specs describe behavior and not implementation, they are the contract for moving a system to another
technology or architecture. `/specmarshal:change` handles a port as a change in which no rule may change its
meaning: every rule the port touches is checked against the current code first, and anything that looks like a bug is reported
instead of being quietly fixed.

## Credits

The spec format draws on [OpenSpec](https://openspec.dev), the [EARS](https://alistairmavin.com/ears/) rule syntax,
and the discussion of spec-driven development tools on
[Martin Fowler's site](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html).

## License

MIT
