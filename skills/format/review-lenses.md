# Reviewing a spec

A review is a separate pass, done with a fresh context. It reports findings; it does not rewrite. Each finding names
the place (a rule or scenario ID, or a file and heading), says what is wrong, shows the evidence (for code, the file
and line), and suggests a fix.

Quality comes from this cycle, not from the first draft: review, fix, review again. The second review also checks
that the fixes broke nothing (a scenario left pointing at a removed rule, a reference to something renamed).

## The spec on its own

- **Implementation leaking in.** Class and function names, framework terms, storage or concurrency vocabulary. Also
  search the files for the code's own terms (identifiers, library names): writers echo the code they read.
- **A rule that is several rules.**
- **The wrong shape.** An event written as a state, or "If … then" used for normal behavior.
- **Vague wording** that cannot be checked.
- **A missing absence.** The system silently does not do something a reader would expect, and no rule says so.
- **Invented content.** A rule or scenario with no code and no stated need behind it.
- **A flow that does not connect.** A trigger whose outcome cannot be traced, or steps with no rule behind them.
- **A scenario that pins nothing down** (no concrete values); one that claims more than its rule states; one whose
  GIVEN cannot happen under the other rules.
- **A rule with no scenario**, or a scenario that names no rule.
- **A leftover marker** (`[open: …]`, `[unverified]`) that nobody was asked about.

## Across files

- A part is described the same way everywhere, and defined in full exactly once.
- Every part defined in an area file is in the README's parts table, and the reverse. The one exception is a part
  marked "not yet specified".
- Every "handoff out" has a matching "handoff in" that names the same thing passed.
- No two rules contradict (dropped vs. kept, blocked vs. allowed, in order vs. at once).
- No rule is stated twice, in one file or two.
- A flow's start and end conditions agree with the rules of the areas it touches.
- No area rule contradicts an invariant.
- The same concept has the same name everywhere. Reading the READMEs and the "Parts" sections back to back catches
  this.
- IDs are unique, and no retired number is back in use.

## Against the code

Check both directions.

- **Rule to code.** Find the code behind each rule. No code: the rule was invented, so it goes. Code that does
  something else: the rule is wrong, so it changes.
- **Scenario to code.** Run it through the code. A different outcome means the scenario is wrong.
- **Code to rule.** For each check, lock, branch and early return on the paths in scope, find the rule that
  describes it. None: there is a gap.
- **Coverage.** Behavior in scope that no area covers, and areas describing behavior that is no longer there.

Verifying every rule against the code is expensive. For a spec that was just extracted, do it. For an older spec,
it can wait until the area is next changed, when each rule is checked before it is implemented.

## Tests

- Each new or changed scenario has at least one test that carries its ID (in the test's name or its docstring).
- A removed scenario leaves no test behind that still asserts the old behavior.

## Done

A spec is done when a review comes back with no findings against the lists above, and:

- every rule is checkable and has a scenario;
- every flow can be followed from its trigger to its end;
- no marker remains unanswered;
- where code exists, rules and code map to each other in both directions.

A spec longer than the code it describes is a warning sign that it restates the code. It is not a failure by
itself: a small module can have a spec as long as its code.
