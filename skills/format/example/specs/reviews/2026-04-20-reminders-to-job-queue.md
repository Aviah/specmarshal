# Review: due-date reminders move to the job queue

2026-04-20 · requested by Tom (developer) · **status: implemented** (approved by Dana, 2026-04-21) ·
**port: no behavior changes**

## In short

Reminders are sent today by a polling loop inside the web application. This change moves them to the job queue the
library already uses for other background work. Members notice nothing: the same reminders go out on the same days.
No rule changes its meaning.

## No behavior changes

The port touches the rules under Lending → Reminders. Each was checked against the current code before porting. Two things in the spec
turned out to be inaccurate and are corrected below. Neither is a change in what the system does.

## Corrections to the spec

**Added rule LEND-R10**: the code already does this, and the spec did not say so.

> If the member has no email address, then no reminder is sent and nothing is recorded about it.

**Added scenario LEND-S9, "No email address, no reminder"**

> Carl has no email address and a loan due 2026-03-10. On 2026-03-07 nothing is sent and nothing is recorded.

## Wording only

**LEND-R6** described how reminders are scheduled, which is exactly what this port replaces. It now describes only
what a member can observe.

> Before: When a loan begins, a reminder is scheduled for 3 days before its due date, and is sent to the member by
> email on that day if the loan is still active.
>
> Now: When an active loan is 3 days from the due date it was given at checkout, its member is sent a reminder by
> email.

Scenarios LEND-S6 and LEND-S7 are unchanged, and their tests must pass unmodified after the port.

## Findings (not changed here)

- **LEND-R7 looks unintended.** A renewed loan gets no reminder for its new due date, and still gets one for the
  old date. The port keeps this behavior as it is. If it should change, that is a separate change with its own
  review: "remind members 3 days before the current due date".

## Questions

None.
