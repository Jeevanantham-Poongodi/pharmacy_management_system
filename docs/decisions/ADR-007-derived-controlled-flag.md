# ADR 7: One derived `is_controlled` flag

- **Status**: Approved by the project owner, 2027-01-02 (decision D-024)
- **Applies from**: feature 002 (`002-master-data`). First used for two-person sign-off in feature 009
- **Sources**: Operations Manual v2.0 §4.1, Chapter 11; flow diagram `F3:"Narcotic or Schedule X?"`

## Context

The sources describe controlled medicines differently. The flow diagram asks only "Narcotic or Schedule
X?". Chapter 11 also covers psychotropic substances, such as midazolam. If each feature made its own test,
one of them would sooner or later leave out psychotropics.

## Decision

An item is controlled when its schedule is `narcotic`, `psychotropic` or `x`.

| Schedule | `is_controlled` |
| --- | --- |
| `narcotic`, `psychotropic`, `x` | true |
| `otc`, `h`, `h1` | false |

- The flag is **derived from the schedule, never typed in**. PostgreSQL computes it as a generated column,
  so nobody can set it, not even with direct SQL.
- The API returns `is_controlled` and refuses a request that contains it.
- Every later feature reads this flag. None repeats the schedule test.

## Consequences

- Changing an item's schedule changes the flag in the same step. The two cannot disagree.
- **H1 is not controlled.** It needs a register entry and one signature, which a later feature delivers.
- A change to this definition is one migration and an update to this record.
- This decides **which items** are controlled. Which movements besides dispensing need a register entry or
  two signatures is still for the compliance owner to decide (D-004).

## Alternatives considered

- **A tick box on the item form**: a missed tick would let a narcotic be dispensed with one signature.
- **Each feature checks the schedule itself**: repeats the rule in many places, where the copies can drift
  apart.
- **Follow the diagram only** (narcotic and Schedule X): leaves out psychotropics, which Chapter 11 covers.

## How it is checked

- One test for each of the six schedules.
- A test that setting the flag is refused by the API and by the database.
