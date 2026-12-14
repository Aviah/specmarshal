---
name: change
description: Make a behavior change spec-first - update the behavior specs in .specs/, get the change approved on a review page, then change the code and its tests. Use for any feature, behavior change, bug fix, port or refactor in a repo that has .specs/, or when the user wants to start working that way.
argument-hint: <what should change>
---

# Change

The request: $ARGUMENTS

Work through the steps in order. Do not touch code before step 7.

Load the `specmarshal:format` skill first if its content is not already in your context. If the repo has no
`.specs/` directory, set it up as described in `${CLAUDE_PLUGIN_ROOT}/skills/format/repo-setup.md`.

If `.specs/reviews/` already holds a page for this request, the work was interrupted. Read the page and pick up
where it stopped: at step 6 if its status is "awaiting approval", at step 7 if it is "approved".

## 1. Understand the request

Restate the change in one or two sentences of observable behavior. Where the request leaves the *behavior* open
(what happens at the edges, who is affected, what happens to existing data), ask the user. Leave questions about
how to build it for later. A question that does not block the specs can go onto the review page with the assumption
you made.

Decide what kind of change this is:

- **Behavior change or new feature.** Continue below.
- **Bug fix.** Continue below. Whether it needs approval depends on what the spec says, and step 2 decides that.
- **Port or refactor** (how it works changes, what it does must not). Follow [porting.md](porting.md), which says
  where it departs from these steps.

## 2. Find the affected areas

Read `.specs/README.md`, then every area file the change touches, in full. Also read the areas on the other side of
their handoffs.

If the change touches behavior that has no spec yet, write that spec first, from the code, with the
`specmarshal:bootstrap` skill ("One area"). The review page will present it separately as a description of existing
behavior, so the approver can tell it from the change.

**For a bug fix, decide now** which side is wrong:

- **The spec records the buggy behavior** (it was extracted from the code, bug included). Fixing it changes the
  specified behavior: continue with step 3.
- **A rule or scenario already states the right outcome.** The code is wrong and the spec is not, so there is
  nothing to approve. Tell the user which rule says so, write no review page, and go to step 7. In step 8, make sure
  a scenario pins the failing case and has a test that fails before the fix. Adding such a scenario to an existing
  rule is not a behavior change.

## 3. Edit the specs

Before the first edit, copy each file you are about to change into `.specs/reviews/<YYYY-MM-DD>-<slug>.before/`.
The copies give the review page its exact "before" text, and they are what a rejection restores.

Then edit the files in `.specs/` directly, in this order:

1. **Rules.** Add, change or remove them. This is the change itself.
2. **Parts.** Reuse existing parts where they fit; most changes alter how existing parts behave. Add a part only if
   the new rules need state that has no home.
3. **Flows and handoffs.** Bring them in line with the rules.
4. **Scenarios.** One for each new or changed branch, with concrete values, including the boundaries. Update or
   remove scenarios whose rules changed.
5. **The README.** Update the parts table and the area index if a part or an area was added, or if a behavior moved
   from one area to another.

Then check the result against the invariants and against the neighboring areas. A contradiction means either the new
rule is wrong or the old one must change as part of this change: decide which, and include it.

Keep IDs stable: a changed rule keeps its ID, a new one gets the next number never used before.

## 4. Review

Spawn the `specmarshal:spec-reviewer` agent on the changed areas and their neighbors. Give it the request and the
list of what you changed, and ask for a spec review (the spec on its own, and across files). Fix what it finds and
have it look again. If findings remain after three rounds, stop repeating: put them on the review page as
questions.

## 5. Write the review page

Follow [review-page.md](review-page.md). The page is what the approver reads, and for a product person it is the
only thing they read.

## 6. Stop for approval

Give the user the review page and stop. Approval is the user saying so.

- **Feedback:** change the specs, re-review what changed, update the page, and ask again.
- **Approved:** update the page: the status line (who, when), the answers under the questions, and remove
  "To approve". Then continue.
- **Rejected:** restore the spec files from the `.before/` copies, delete the copies, and set the page's status to
  "rejected". Specs written in step 2 stay: they describe what the system already does.

## 7. Implement

Before changing the code behind a rule, check that what the spec says about the *current* behavior is what the code
does. Specs can be wrong. If you find a mismatch, correct the spec and add it to the page under "Corrections to
the spec". If the correction changes what was approved, set the page back to "awaiting approval" and return to
step 5.

Then change the code to meet the approved specs. Add no behavior the specs do not state.

## 8. Tests

Every new or changed scenario gets at least one test, and the test carries the scenario's ID in its name or its
docstring. A changed scenario changes its existing test; do not leave the old one behind. A removed scenario takes
its test with it. Tests exercise the behavior from outside, as the scenarios do.

## 9. Verify and report

Run the tests. Then spawn `specmarshal:spec-reviewer` again and ask it to check the changed rules against the code
and the changed scenarios against the tests.

Report to the user what was verified and how, and anything that was not. If the change has a review page, set its
status to "implemented" and delete its `.before/` copies. Specs, code and tests belong to one change and are
committed together; the review page goes with them if the team keeps its review pages in the repo.
