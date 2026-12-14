---
name: sync
description: Bring behavior specs in .specs/ and the code back in line after one changed without the other - after direct code edits, after direct spec edits, or as an audit of an area. Use when code and specs may have drifted apart, or to check that they have not.
argument-hint: [area | diff or commit range | "audit <area>"]
---

# Sync

What to sync: $ARGUMENTS

Specs that have drifted from the code are worse than no specs, because people trust them. This skill finds drift
and closes it, in whichever direction it runs. With no argument, look at the uncommitted changes and work out which
case applies.

Load the `specmarshal:format` skill first if its content is not already in your context. If the repo has no
`.specs/` directory, there is nothing to sync against: say so, and suggest `specmarshal:bootstrap` to write the
first specs.

## Code changed, specs did not

For a diff, a commit range, or uncommitted code changes:

1. **Find the behavior changes.** Read the diff for what an outsider could observe: new or changed outcomes,
   conditions, limits, messages, order, timing. A change that only moves or renames code changes no behavior, and
   then there is nothing to sync: say so and stop.
2. **Find the areas.** Use the area index in `.specs/README.md` and read the area files it points to. Behavior
   that no area covers is a finding of its own: it belongs in an existing area, or in a new one, or under "Not yet
   specified" in the README.
3. **Edit the specs** to say what the code now does, as in steps 3 and 4 of `specmarshal:change`, including the
   review by the `specmarshal:spec-reviewer` agent.
4. **Write the review page** (`${CLAUDE_PLUGIN_ROOT}/skills/change/review-page.md`). Say in "In short" that the
   code has already changed, and end the page with the after-the-fact wording given there.
5. **Stop for approval.** If it is approved, update the page as in step 6 of `specmarshal:change`. If the approver
   does not want the behavior, mark the page "rejected", delete the `.before/` copies, and keep the spec edits: they
   are true of the code as it stands. Changing the code back, or further, is a new request through `specmarshal:change`.
6. **Tests and verification.** Check that each new or changed scenario has a test carrying its ID, add the missing
   ones, and verify as in step 9 of `specmarshal:change`.

## Specs changed, code did not

For spec files that were edited directly:

1. **Find what changed** in `.specs/`: which rules and scenarios were added, changed or removed.
2. **Check the edit as a spec change.** Run the review from step 4 of `specmarshal:change`. Ask the user whether
   the edit was approved by whoever owns the behavior. If it was not, write the review page and stop for approval.
3. **Bring the code in line**, following `specmarshal:change` from step 7.

## Audit

For an area, or all areas, with nothing known to have changed:

1. Spawn the `specmarshal:spec-reviewer` agent for each area, asking for a review against the code in both
   directions and a check of test coverage. Areas can be audited in parallel: reviewers change nothing.
2. Check the README against reality: behavior in the code that no area covers, areas whose behavior is gone, parts
   in the table that no area defines.
3. Report the findings grouped by kind: rules with no code behind them, rules the code contradicts, behavior with
   no rule, scenarios with no test, coverage gaps.
4. Do not fix anything silently. For each mismatch, one side is wrong, and which one is the user's call: if the
   spec is wrong it gets corrected (no behavior change, shown on a review page under "Corrections to the spec"); if
   the code is wrong it is a bug fix through `specmarshal:change`.
