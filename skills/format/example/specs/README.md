# Town library: specs

The town library lends physical copies of books to registered members. Members check copies out, renew them, and
bring them back; a copy that comes back late can cost its member a fine.

## Invariants

**SYS-R1** Every refusal tells the person who asked why it was refused.

**SYS-R2** Loans and fines are kept as records forever. Nothing deletes them.

## Parts

| Part | What it is | Defined in |
|---|---|---|
| Loan | A copy lent to a member | lending.md |
| Copy | One physical copy of a title | lending.md |
| Fine | A charge to a member for returning a loan late | fines.md |
| Member | A person registered to borrow | not yet specified |

## Areas

| Area | Prefix | Covers |
|---|---|---|
| [Lending](lending.md) | LEND | Checkout, renewal, due-date reminders, return |
| [Fines](fines.md) | FINE | Late fees, paying and waiving them, a member's unpaid balance |

## Not yet specified

- Membership: registering members, their contact details.
- Catalogue: adding and withdrawing copies and titles.
