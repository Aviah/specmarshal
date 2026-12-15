<p align="center">
  <img src=".claude-plugin/icon.png" alt="SpecMarshal icon" width="140">
</p>

<h1 align="center">SpecMarshal</h1>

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

## Install

```
/plugin marketplace add Aviah/specmarshal
/plugin install specmarshal@specmarshal
```

## Getting started

Open Claude Code in your repo and ask for a change you actually want:

```
/specmarshal:change <the behavior you want, in your own words>
```

You do not have to spec the codebase first. The first run in a repo goes like this:

1. **Setup, once per repo.** Claude creates `.specs/README.md`. It also shows you a short section it would like to
   add to the repo's `CLAUDE.md`, so that everyone working there, with or without the plugin, knows that behavior
   changes start in the specs. It asks before writing it.
2. **A spec for what exists.** The part of the system your change touches has no spec yet, so Claude reads the code
   and writes one, as `.specs/<area>.md`. This makes the first change to an area slower than later ones. Claude
   tells you what it found on the way, such as comments or tests that contradict the code.
3. **Questions.** Claude asks about anything your request leaves open about the behavior.
4. **The review page.** Claude writes `.specs/reviews/<date>-<name>.md`, tells you where it is, and stops.
5. **Your answer.** Read the page and reply "approved", or say what should be different. Claude updates the specs
   and the page until you approve. If you reject the change, the specs go back to what they were.
6. **Code and tests.** Claude implements the change and reports what it verified and what it could not.

Specs, code and tests belong to one change, so commit them together.

**When the approver is someone else.** A product person does not need the repo or Claude Code. Set the review
format to `html` (see [Review pages](#review-pages)) and send them the file, or use `artifact` to give them a link
they can comment on. Bring their answer back to the session.

## Commands

| Command | Use it to |
|---|---|
| `/specmarshal:change <what you want>` | Make a behavior change, a bug fix, a port or a refactor, specs first |
| `/specmarshal:sync` | Bring specs and code back in line after one changed without the other, or audit an area |
| `/specmarshal:bootstrap <area>` | Write specs for existing code: one area, or the whole system |

Some examples:

```
/specmarshal:change members with an overdue loan cannot renew other loans
/specmarshal:change port the reminder sender from the polling loop to the job queue
/specmarshal:bootstrap the checkout flow
/specmarshal:sync
/specmarshal:sync audit lending
```

- `sync` with no argument looks at your uncommitted changes. Use it after editing code directly, to bring the
  specs up to date, and get the behavior change reviewed after the fact.
- `sync audit <area>` checks an area's spec against the code in both directions and reports the mismatches. It
  fixes nothing on its own.
- `bootstrap` writes a spec without changing anything. Use it to read what an area really does before deciding
  what to change.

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

## Ports

Because the specs describe behavior and not implementation, they are the contract for moving a system to another
technology or architecture. `/specmarshal:change` handles a port as a change in which no rule may change its
meaning: every rule the port touches is checked against the current code first, and anything that looks like a bug
is reported instead of being quietly fixed.

## Credits

The spec format draws on [OpenSpec](https://openspec.dev), the [EARS](https://alistairmavin.com/ears/) rules syntax,
and the discussion of spec-driven development tools on
[Martin Fowler's website](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html).

## License

MIT
