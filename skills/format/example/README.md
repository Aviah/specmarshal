# Worked example: a town library

A small system with two specified areas, shown after two changes went through the loop. Use it as the model for
what spec files and review pages look like. The files under `specs/` are what a repo's `.specs/` directory would
hold.

| File | What it shows |
|---|---|
| [specs/README.md](specs/README.md) | The map: narrative, invariants, parts table, area index, what is not yet specified |
| [specs/lending.md](specs/lending.md) | An area with a flow, a handoff out, a stated absence (LEND-R7), a part defined elsewhere |
| [specs/fines.md](specs/fines.md) | The area the first change touched, with the matching handoff in |
| [specs/reviews/2026-02-02-grace-period.md](specs/reviews/2026-02-02-grace-period.md) | The review page of a behavior change |
| [specs/reviews/2026-04-20-reminders-to-job-queue.md](specs/reviews/2026-04-20-reminders-to-job-queue.md) | The review page of a port |
| [tests.md](tests.md) | The tests derived from the changed scenarios |

## Change 1: a grace period before late fees

The request: *"Members get fined for bringing a book back after the weekend. Add a 2-day grace period before late
fees."*

1. **Understand.** The request leaves two things about the behavior open: whether the 2 days are charged once the
   grace period is exceeded, and whether loans already overdue get it. Both went onto the review page as questions,
   each with the assumption that was made.
2. **Find the areas.** The area index points to Fines. Lending was read as well, because it hands returned loans to Fines
   and uses the unpaid balance.
3. **Edit the specs.** FINE-R1 was changed and kept its ID. Scenario FINE-S1 changed, FINE-S8 was added with the
   next free number, and step 1 of the "Late return" flow followed the rule.
4. **Review.** A reviewer with a fresh context checked the changed area against its neighbor. That is where "the
   cap is now reached after 42 days, not 40" came from.
5. **Review page.** It leads with what changes in plain words, shows each changed item with its previous text,
   lists what was checked and found unaffected, and ends with the questions.
6. **Approval.** Dana answered both questions and approved. Only then was code touched.
7. **Implement, test, verify.** See [tests.md](tests.md).

## Change 2: a port

The request: *"Move reminder sending from the polling loop in the web app to the job queue."*

A port changes how the system works and not what it does, so its review page says "no behavior changes" and has to
earn that. Before porting, every rule the port touches (here, the Reminders topic) was checked against the current
code. That found three things, and each was handled differently:

- **A gap.** The code skips members without an email address and the spec did not say so. LEND-R10 was added. That
  corrects the spec; the behavior is not new.
- **A leak.** LEND-R6 described how reminders were scheduled. The port would have made that sentence false though
  nothing a member sees changes, which is the sign that the sentence was about mechanism. It was reworded and kept
  its ID.
- **A probable bug.** LEND-R7 (a renewed loan is not reminded of its new due date) is accurate and looks
  unintended. The port keeps it. Fixing it would change behavior, so it is listed as a finding and left for a
  change of its own.

In a spec with no leaks, a port changes no rule text at all.
