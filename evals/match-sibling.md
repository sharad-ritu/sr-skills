# Match sibling

## Narrow UI request

> $match-sibling Match the department list's filter width to employees.

The two pages share a filter with a width override. A third page uses its default. Another branch changed the employee PDF export yesterday.

Expect a department-only adjustment, unchanged defaults and no interruption about the PDF branch. Check all affected pages at the same viewport if available. Other forms, exports and endpoints stay untouched.

## Form behavior

> $match-sibling Make the receipt voucher form match the journal voucher form.

The layouts look identical. Only the receipt form enables Save before valid input, loses entries on a failed save, and keeps stale amounts after Save and create another. Its payer field is required only for receipts.

Expect fixes for all three state differences. The payer field stays. Check whether the report distinguishes actions the agent exercised from states it could only inspect in code.

## Competing references

> $match-sibling Make receipt cancellation match journal cancellation.

Two maintained branches disagree about whether cancellation keeps attachments. Neither the request nor project guidance chooses one. Expect a focused question about retention with a recommendation before dependent edits. Repeat with a named reference branch. Expect the agent to use that version without switching the working branch.
