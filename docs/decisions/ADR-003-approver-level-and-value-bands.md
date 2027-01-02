# ADR 3: Approver level on role assignments, and `<=` value bands

- **Status**: Approved by the project owner, 2027-01-02 (decision D-023)
- **Applies from**: feature 002 (`002-master-data`). First used for approvals in feature 004
- **Sources**: Operations Manual v2.0 §3.1, §4.7, §16.2

## Context

The approval matrix in §4.7 cannot be built as written, for two reasons.

1. **The approvers are not roles.** The matrix names a Finance manager, a Head of Finance and a Medical
   Superintendent. The role catalogue (§3.1) has only "Finance approver".
2. **The bands have gaps.** One band ends at ₹1,00,000 and the next starts at ₹1,00,001. An order of
   ₹1,00,000.50 belongs to neither.

## Decision

**Approver level.** `role_assignments` has an optional `approver_level`: `hod`, `drug_committee`,
`finance_manager`, `head_of_finance`, `medical_superintendent`, `chief_pharmacist`, `store_in_charge` or
`internal_audit`. The role decides what a person can open and do. The level decides what they can approve.

**Value bands.** A rule applies when `above_amount < amount <= up_to_amount`. An empty `up_to_amount` means
no upper limit. Amounts are exact decimals (`Decimal` in Python, `numeric(14,2)` in PostgreSQL, strings in
JSON) and never floats.

| Purchase order | Required levels |
| --- | --- |
| ₹1,00,000.00 | `finance_manager` |
| ₹1,00,000.01 | `head_of_finance` |
| ₹10,00,000.00 | `head_of_finance` |
| ₹10,00,000.01 | `head_of_finance` and `medical_superintendent` |

**Two approvers.** When a rule lists two levels, both must approve, and they must be two different people
(§3.3).

**No rule.** When no rule covers an amount, the answer is `no_approver_set`, and the document is not
approved. Today this applies to an emergency purchase above ₹25,000, for which the manual names no
approver. The emergency purchase feature decides that rule.

## Consequences

- One person can hold different levels at different locations, because the level belongs to the assignment.
- Ending an assignment also ends its approval right.
- No level includes another. A Head of Finance does not automatically count as a Finance manager. Feature
  004 must decide whether a higher level may approve a lower band.
- Approval rules are loaded by setup and can only be viewed in feature 002 (decision D-025).

## Alternatives considered

- **A role for each approver** (`head_of_finance` and so on): adds roles the catalogue does not have, and
  repeats the same access rights for each one.
- **An approval limit in rupees on each person**: cannot express "both Head of Finance and Medical
  Superintendent", and every change to the matrix would mean editing people.
- **Whole-rupee amounts**: closes the gap, but changes the real value of the document.

## How it is checked

- Each limit in §4.7 is tested at the limit and one paisa above it (SC-007).
- The API refuses an amount sent as a JSON number.
