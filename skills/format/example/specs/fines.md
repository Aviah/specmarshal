# Fines

Late fees for loans that come back after their due date, and how those fees are settled.

## Parts

### Fine
A charge to a member for returning a loan late.
- Keeps: the loan it is for, the amount, whether it is unpaid, paid or waived, and the reason if it was waived
- Life: begins when it is charged (FINE-R1); kept forever (SYS-R2)
- How many: at most one per loan

### Loan (see lending.md)
Used here: member, due date, return date, whether it is active

### Member (not yet specified)
Used here: who a fine is charged to

## Rules

### Late fees

**FINE-R1** When a loan is returned more than 2 days late, an unpaid fine is charged to its member: $0.25 for each
day late after the first 2.

**FINE-R2** A fine is at most $10.00.

**FINE-R3** Days late are counted in whole calendar days. The day after the due date is day 1, and the day of
return counts.

**FINE-R4** While a loan is active, no fine exists for it, however late it is.

### Settling a fine

**FINE-R5** When a member pays the full amount of a fine, the fine becomes paid.

**FINE-R6** If a payment is not exactly the amount of the fine, then it is refused and the fine stays unpaid.

**FINE-R7** When a librarian waives a fine, the fine becomes waived and the librarian's reason is recorded.

**FINE-R8** A member's unpaid balance is the total of their unpaid fines.

## Flows

### Late return
Works out whether a returned loan costs its member a fine.

- Starts when: Lending hands over a returned loan.
- Ends with: the loan has no fine, or exactly one unpaid fine.

1. If the loan is 2 days late or less (FINE-R3), the flow ends with no fine.
2. A fine is charged for the amount in FINE-R1, limited by FINE-R2.

## Handoffs

- In: Lending → a returned loan, with its member, due date and return date

## Scenarios

### FINE-S1 Three days late is charged for one day
Verifies: FINE-R1, FINE-R3
- GIVEN a loan of "Oliver Twist" to Ana, due 2026-03-10
- WHEN the copy is returned on 2026-03-13
- THEN a fine of $0.25 is charged to Ana, unpaid

### FINE-S2 Returned on the due date
Verifies: FINE-R1, FINE-R3
- GIVEN a loan of "Oliver Twist" to Ana, due 2026-03-10
- WHEN the copy is returned on 2026-03-10
- THEN no fine is charged

### FINE-S3 A long-overdue loan reaches the cap
Verifies: FINE-R1, FINE-R2
- GIVEN a loan of "Oliver Twist" to Ana, due 2026-03-10
- WHEN the copy is returned on 2026-05-09, 60 days late
- THEN a fine of $10.00 is charged to Ana, unpaid

### FINE-S4 No fine while the loan is active
Verifies: FINE-R4, FINE-R8
- GIVEN a loan of "Oliver Twist" to Ana, due 2026-03-10, still active
- AND Ana has no fines
- WHEN 2026-03-25 arrives
- THEN no fine exists for the loan
- AND Ana's unpaid balance is $0.00

### FINE-S5 A partial payment is refused
Verifies: FINE-R6, SYS-R1
- GIVEN Ben has one fine, of $3.00, unpaid
- WHEN Ben pays $2.00 toward it
- THEN the payment is refused, and Ben is told the amount must be $3.00
- AND the fine is still unpaid, at $3.00

### FINE-S6 Paying a fine in full
Verifies: FINE-R5, FINE-R8, SYS-R2
- GIVEN Ben has one fine, of $3.00, unpaid
- WHEN Ben pays $3.00 toward it
- THEN the fine is paid
- AND Ben's unpaid balance is $0.00
- AND the fine is still on record

### FINE-S7 A librarian waives a fine
Verifies: FINE-R7, FINE-R8
- GIVEN Ben has one fine, of $3.00, unpaid
- WHEN a librarian waives it, giving the reason "library closed by flooding"
- THEN the fine is waived, with that reason recorded
- AND Ben's unpaid balance is $0.00

### FINE-S8 Two days late is free
Verifies: FINE-R1, FINE-R3
- GIVEN a loan of "Oliver Twist" to Ana, due 2026-03-10
- WHEN the copy is returned on 2026-03-12
- THEN no fine is charged

### FINE-S9 An overpayment is refused
Verifies: FINE-R6, SYS-R1
- GIVEN Ben has one fine, of $3.00, unpaid
- WHEN Ben pays $5.00 toward it
- THEN the payment is refused, and Ben is told the amount must be $3.00
- AND the fine is still unpaid, at $3.00
