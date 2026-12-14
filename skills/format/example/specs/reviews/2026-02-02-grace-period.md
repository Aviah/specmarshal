# Review: a grace period before late fees

2026-02-02 · requested by Dana (head librarian) · **status: implemented** (approved by Dana, 2026-02-03)

## In short

Today a member is fined from the first day a loan is late. After this change, the first 2 days late are free: a
loan returned 1 or 2 days late costs nothing, and a later return is charged only for the days after those 2. The
aim is to stop fining members for a weekend's delay.

## What changes

### Fines

**Changed rule FINE-R1**

> Before: When a loan is returned after its due date, an unpaid fine is charged to its member: $0.25 for each day
> late.
>
> Now: When a loan is returned more than 2 days late, an unpaid fine is charged to its member: $0.25 for each day
> late after the first 2.

**Changed scenario FINE-S1** (new title: "Three days late is charged for one day")

> Before: a loan due 2026-03-10 and returned on 2026-03-13 is fined $0.75.
>
> Now: the same return is fined $0.25.

**Added scenario FINE-S8, "Two days late is free"**

> A loan due 2026-03-10 and returned on 2026-03-12 is not fined.

**Changed flow "Late return"**, step 1

> Before: If the loan is not late (FINE-R3), the flow ends with no fine.
>
> Now: If the loan is 2 days late or less (FINE-R3), the flow ends with no fine.

## What stays the same

Checked because the change could have touched them:

- **FINE-R2, the $10.00 cap.** Unchanged. A fine now reaches the cap after 42 days late instead of 40. Scenario
  FINE-S3 (60 days late) still ends at $10.00.
- **FINE-R3, how days late are counted.** Unchanged; the grace period uses the same count.
- **FINE-R4, no fine while a loan is active.** Unchanged.
- **Lending, LEND-R2** (no checkout at $10.00 or more owed). Unchanged, but members will reach $10.00 a little
  later than before.
- **Lending, reminders** (LEND-R6, LEND-R7). Unaffected: reminders depend on the due date, not on fines.

## Parts and areas

No change.

## Questions

1. **After the grace period, are the first 2 days charged too?** Assumed no: a return 3 days late costs $0.25, not
   $0.75. If the answer is yes, FINE-R1 and FINE-S1 change.
   **Answer (Dana):** correct, only the days after the first 2.
2. **Does the grace period apply to loans that are already overdue when this goes live?** Assumed yes. Fines are
   worked out at the moment of return (FINE-R1), so every return after the change gets the grace period. Fines
   already charged are not touched.
   **Answer (Dana):** yes.
