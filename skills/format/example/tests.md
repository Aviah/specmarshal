# Tests derived from the grace-period change

The change touched two scenarios, so two tests change. Each test carries its scenario's ID in its name and its
docstring, which is how a reviewer checks that no scenario was left without a test. The example uses pytest; any
test framework works the same way.

```python
from datetime import date
from decimal import Decimal


def test_fine_s1_three_days_late_is_charged_for_one_day(library):
    """FINE-S1: three days late is charged for one day."""
    loan = library.checkout(member="Ana", title="Oliver Twist", on=date(2026, 2, 17))  # due 2026-03-10

    library.return_copy(loan, on=date(2026, 3, 13))

    fine = library.fine_for(loan)
    assert fine.amount == Decimal("0.25")
    assert fine.is_unpaid


def test_fine_s8_two_days_late_is_free(library):
    """FINE-S8: two days late is free."""
    loan = library.checkout(member="Ana", title="Oliver Twist", on=date(2026, 2, 17))  # due 2026-03-10

    library.return_copy(loan, on=date(2026, 3, 12))

    assert library.fine_for(loan) is None
```

- `test_fine_s1_…` existed before with `Decimal("0.75")`. It was changed, not duplicated: the old behavior no
  longer has a test.
- `test_fine_s8_…` is new, for the added scenario.
- The test for FINE-S3 (the cap) was left alone. Its scenario was checked and its outcome did not change, so it
  must still pass as it is.
- The tests go through the system's outward behavior, as the scenarios do, and not through its internals.
