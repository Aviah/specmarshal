# Lending

Checking copies out to members, renewing loans, reminding members of due dates, and taking copies back.

## Parts

### Loan
A copy lent to a member.
- Keeps: the member, the copy, the checkout date, the due date, how many times it was renewed, whether it is active
  or returned, and the return date once returned
- Life: begins at checkout; becomes returned when the copy comes back; kept forever (SYS-R2)
- How many: at most one active loan per copy

### Copy
One physical copy of a title.
- Keeps: its title, and whether it is available or on loan
- Life: begins when the library adds it and ends when it is withdrawn (catalogue, not yet specified)
- How many: any number per title

### Member (not yet specified)
Used here: email address, if the member has one

### Fine (see fines.md)
Used here: a member's unpaid balance (FINE-R8)

## Rules

### Checkout

**LEND-R1** When a member checks out an available copy, a loan begins, due 21 days after the checkout date, and the
copy is on loan.

**LEND-R2** If the member's unpaid balance (FINE-R8) is $10.00 or more, then the checkout is refused.

**LEND-R3** If the member already has 5 active loans, then the checkout is refused.

### Renewal

**LEND-R4** When a member renews an active loan, its due date moves 21 days later and the renewal is counted.

**LEND-R5** If the loan has already been renewed twice, then the renewal is refused.

### Reminders

**LEND-R6** When an active loan is 3 days from the due date it was given at checkout, its member is sent a reminder
by email.

**LEND-R7** No reminder is sent for a due date set by a renewal.

**LEND-R10** If the member has no email address, then no reminder is sent and nothing is recorded about it.

### Return

**LEND-R8** When a copy on loan is returned, its loan becomes returned, the return date is recorded, and the copy
is available.

**LEND-R9** When a loan becomes returned, it is passed to Fines.

## Flows

### Return
Takes a copy back and passes the loan on for a possible fine.

- Starts when: a copy that is on loan is returned.
- Ends with: the loan is returned, the copy is available, and Fines has received the loan.

1. The loan becomes returned and the return date is recorded (LEND-R8).
2. In parallel: the copy becomes available (LEND-R8), and the returned loan is handed to Fines (LEND-R9).

## Handoffs

- Out: → Fines: a returned loan, with its member, due date and return date

## Scenarios

### LEND-S1 Checkout sets the due date
Verifies: LEND-R1
- GIVEN copy c-17 of "Oliver Twist" is available
- AND Ana has 1 active loan and an unpaid balance of $0.00
- WHEN Ana checks out c-17 on 2026-02-17
- THEN a loan of c-17 to Ana begins, due 2026-03-10
- AND c-17 is on loan

### LEND-S2 Checkout is refused at $10.00 owed
Verifies: LEND-R2, SYS-R1
- GIVEN Ben has an unpaid balance of $10.00
- AND copy c-18 of "Emma" is available
- WHEN Ben checks out c-18
- THEN the checkout is refused, and Ben is told it is because of unpaid fines
- AND c-18 is still available

### LEND-S3 A sixth loan is refused
Verifies: LEND-R3, SYS-R1
- GIVEN Ana has 5 active loans
- AND copy c-18 of "Emma" is available
- WHEN Ana checks out c-18
- THEN the checkout is refused, and Ana is told she has reached 5 loans
- AND c-18 is still available

### LEND-S4 Renewal moves the due date
Verifies: LEND-R4
- GIVEN Ana's loan of c-17 is active, due 2026-03-10, and was never renewed
- WHEN Ana renews it on 2026-03-05
- THEN the loan is due 2026-03-31
- AND it has been renewed once

### LEND-S5 A third renewal is refused
Verifies: LEND-R5, SYS-R1
- GIVEN Ana's loan of c-17 is active, due 2026-04-21, and has been renewed twice
- WHEN Ana renews it
- THEN the renewal is refused, and Ana is told the loan cannot be renewed again
- AND the loan is still due 2026-04-21

### LEND-S6 Reminder three days before the due date
Verifies: LEND-R6
- GIVEN Ana's email address is ana@example.org
- AND Ana's loan of c-17 is active, due 2026-03-10 since checkout
- WHEN 2026-03-07 arrives
- THEN a reminder about the loan is sent to ana@example.org

### LEND-S7 A renewed loan is reminded for its first due date only
Verifies: LEND-R6, LEND-R7
- GIVEN Ana's email address is ana@example.org
- AND Ana's loan of c-17 was given the due date 2026-03-10 at checkout
- AND Ana renewed it on 2026-03-05, so it is now due 2026-03-31
- WHEN the loan stays active until 2026-03-31
- THEN a reminder is sent to Ana on 2026-03-07
- AND no reminder is sent on 2026-03-28

### LEND-S8 Return
Verifies: LEND-R8, LEND-R9
- GIVEN Ana's loan of c-17 is active, due 2026-03-10
- WHEN c-17 is returned on 2026-03-13
- THEN the loan is returned, with return date 2026-03-13
- AND c-17 is available
- AND the loan is passed to Fines

### LEND-S9 No email address, no reminder
Verifies: LEND-R10
- GIVEN Carl has no email address
- AND Carl's loan of c-21 is active, due 2026-03-10 since checkout
- WHEN 2026-03-07 arrives
- THEN no reminder is sent
- AND nothing is recorded about the missing reminder

### LEND-S10 Checkout is allowed just under $10.00 owed
Verifies: LEND-R1, LEND-R2
- GIVEN Ben has an unpaid balance of $9.75 and no active loans
- AND copy c-18 of "Emma" is available
- WHEN Ben checks out c-18 on 2026-02-17
- THEN a loan of c-18 to Ben begins, due 2026-03-10
