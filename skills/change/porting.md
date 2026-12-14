# Ports and refactors

A port (to another technology or architecture) and a refactor change how the system works. What it does stays the
same. The specs are the contract that says what "the same" means, so this is the change loop with one extra
promise: **no rule changes its meaning.**

It follows the steps of the change loop, with these differences:

| Loop step | In a port |
|---|---|
| 3. Edit the specs | Replaced by "Verify, then correct" below. No rule changes its meaning. |
| 4. Review | Unchanged: the reviewer checks the corrected specs. |
| 5. Review page | Uses the port sections below. One page can cover several areas. |
| 7. Implement | Area by area, as below. |
| 8. Tests | No scenario changes its outcome, so no test should need to. Missing tests are written first. See below. |

## Verify, then correct

Work area by area, never rule by rule across files: an area's rules, flows and scenarios depend on each other.
Start with the areas that most others hand off to.

1. **Read** all of the area's rules, flows and scenarios.
2. **Verify against the current code** every rule the port touches. When a whole area is ported, that is all of
   them. Read the code once and check the rules together. This is where a spec's mistakes surface:
   - The code does something else: correct the rule.
   - There is no code behind a rule: remove the rule. Do not build behavior that never existed.
   - The code does something no rule mentions: add the rule.

   These are corrections to the spec. They describe what the system already does, so they are not behavior changes,
   but the approver sees each one.
3. **Look for mechanism in the wording.** A rule that would become false after the port, although nothing an
   outsider could observe changes, was describing mechanism. Reword it to say only what is observable, and keep its
   ID. In a spec without such leaks, a port changes no rule text.

Before correcting or rewording anything, make the `.before/` copies described in step 3 of the loop. Do all of
this for every area the review page will cover, before writing the page.

## Porting an area

After approval, for each area in turn:

1. **Secure the baseline.** Every scenario of the rules the port touches, including scenarios added by a
   correction, needs a test that carries its ID and passes on the current code. Write the missing ones before
   porting anything. Without them there is no evidence that the port changed nothing.
2. **Port it.**
3. **Run its tests.** The tests for its scenarios must pass without being modified. If a test has to
   change, either it was testing internals (rewrite it to test the behavior, under the same scenario ID) or the
   behavior changed (stop: that is not a port). When the tests themselves move to another language, write each one
   again from its scenario, with the same ID; do not translate assertions about internals.
4. **Check the handoffs** against the receiving areas, and the invariants, before moving to the next area.

When the whole port is done, verify as in step 9 of the loop, ask the `specmarshal:spec-reviewer` agent for a
review across all areas, and search the specs for wording that still refers to mechanisms that no longer exist.

## Bugs found on the way

Verification often turns up behavior that is accurately specified and looks wrong. Keep it. The port reproduces it,
and the review page lists it under "Findings". Fixing it changes behavior, which is a separate change with its own
review, when the user wants it. This keeps "no behavior changes" true and checkable.

The same goes for improvements: a port adds no behavior.

## The review page for a port

The status line says **port: no behavior changes**. The page keeps "In short", "Corrections to the spec",
"New specs for existing behavior", "Questions" and "To approve" from the usual layout. It drops "What changes", "What stays the same" and "Parts and
areas", and has these sections instead:

```markdown
## No behavior changes
<Which rules were verified against the current code, and that no rule changes its meaning.>

## Wording only
<Rules reworded to remove mechanism. Before and after, and one sentence on why the meaning is unchanged.>

## Findings (not changed here)
<Behavior that looks unintended and was kept. One line each, with the separate change it would take.>
```

An example is [the reminders port](../format/example/specs/reviews/2026-04-20-reminders-to-job-queue.md).
