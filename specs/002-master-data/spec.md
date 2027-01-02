# Feature Specification: Master Data Foundation

**Feature Branch**: `002-master-data` (`002-master-data-contract`, `002-master-data-api`,
`002-master-data-web`)

**Created**: 2027-01-02

**Status**: Draft

**Input**: Project owner's brief of 2027-01-02 for issue #3, summarised: "Build the single trusted
source of master data, approval rules, document numbering, and role × location access control for
the Hospital Pharmacy Management System, grounded in the constitution, `docs/pms-ui-handoff.md` and
Operations Manual v2.0. Every requirement cites its manual section. Resolve ambiguities with the
manual's defaults, so that no clarification markers remain."

**Sources**: `§` means a section of the Process & Operations Manual v2.0 (PMS-OPS-MAN-002, decision
D-020). `C-05` and similar are screen IDs in `docs/pms-ui-handoff.md`. `D-0xx` are decisions in
`docs/decisions.md`. `D1.1` and similar are the manual's decision points.

## Clarifications

### Session 2027-01-02

Questions put to the project owner while the spec and plan were written, with the answers.

- Q: The brief breaks four rules of constitution v2.0.0. How should that be handled? → A: Amend the
  constitution first (D-020 to D-022).
- Q: Who changes user access and approval rules? → A: The administrator edits access on screen. Approval
  rules are loaded by setup and can only be viewed (D-025).
- Q: Who changes rate contracts, given that C-D4 is labelled "Purchase officer"? → A: `pms_admin` changes
  them, and `purchase_officer` views them.
- Q: The wireframes have no vendor form. What should it look like? → A: The same right-side drawer
  as items.
- Q: How is a mistyped GSTIN corrected? → A: It stays read-only. Deactivate the vendor and create it
  again.
- Q: Who approves an emergency purchase above ₹25,000? → A: The answer is "no approver set" until the
  emergency purchase feature defines it.
- Q: Which Supabase project does this feature use? → A: A new one, with public sign-up off (D-026).
- Q: Are the main buttons blue or teal? → A: Blue (D-028).

## User Scenarios & Testing *(mandatory)*

Every later pharmacy flow reads the same facts: what an item is, who supplies it and at what price,
where stock is kept, who may act there, and who must approve. This feature creates one place for
those facts and controls who can see and change them. It moves no stock and creates no orders.

**People in this feature**

- **Administrator** (`pms_admin`): creates and changes master data, and gives people access.
- **Pharmacist, Chief Pharmacist, store keeper, store in-charge, purchase officer**: search and view.
- **Auditor**: views everything, including change history, and changes nothing.

### User Story 1 - Sign in and act only where assigned (Priority: P1)

A person signs in with their own account. The system knows their roles, the locations where each role
applies and any approver level they hold. They can see and do only what those assignments allow. A
pharmacist who works only in the OP pharmacy cannot open or change ICU settings, even by calling the
server directly.

**Why this priority**: Every other story, and every later feature, relies on knowing who is acting
and where they may act.

**Independent Test**: Sign in as people with different assignments, ask for the same records, and
compare each result with the access table below.

**Acceptance Scenarios**:

1. **Given** a pharmacist assigned only to the OP pharmacy, **When** they request the ICU's location
   or reorder settings directly from the server, **Then** the request is refused with 403 and no ICU
   data is returned.
2. **Given** the same pharmacist, **When** they try to change an ICU reorder value directly on the
   server, **Then** the request is refused with 403 and the value is unchanged.
3. **Given** the same pharmacist, **When** they open the OP pharmacy's settings, **Then** the
   settings are shown.
4. **Given** a signed-in person, **When** the app asks who they are, **Then** it receives their
   identity, each active role with its location, any approver levels and the permissions that follow.
5. **Given** a request with no sign-in, an expired sign-in or a forged sign-in, **When** it reaches
   the server, **Then** it is refused with 401.
6. **Given** a person whose assignment at a location has ended, **When** they make their next
   request there, **Then** it is refused with 403, without waiting for them to sign in again.
7. **Given** any environment other than `local` or `test`, **When** the server is started with mock
   login enabled, **Then** it refuses to start and says why.

---

### User Story 2 - Find and maintain items (Priority: P1)

An administrator looks after the list of about 10,000 items. They search by name or code, filter by
schedule and status, open an item in a side drawer and change it. Other staff search and view the
same list. Every change keeps a permanent record. An item that is no longer used is deactivated, so
nobody can order it, but it is never deleted.

**Why this priority**: Every order, receipt, indent and dispense names an item. A wrong schedule or
unit here causes errors in every flow.

**Independent Test**: Load 10,000 made-up items, then search, filter, refresh, add, edit and
deactivate items, and read the change history.

**Acceptance Scenarios**:

1. **Given** 10,000 items, **When** a person filters by schedule and opens page 3, **Then** the
   address holds the filter and page number, and a browser refresh shows the same filter and the
   same page.
2. **Given** that filtered address, **When** another person with access opens it, **Then** they see
   the same filter and page.
3. **Given** an inactive item, **When** the item picker for orders or indents is searched by its
   exact name or code, **Then** the item is not offered.
4. **Given** an administrator changes an item's storage condition, **When** the change is stored,
   **Then** the change history records who changed it, when, the field, the old value and the new
   value.
5. **Given** an entry in the change history, **When** anyone, including an administrator, tries to
   change or delete it by any route, **Then** the attempt is refused and the entry is unchanged.
6. **Given** any item, **When** anyone tries to delete it, **Then** the attempt is refused. The
   administrator can deactivate it instead, and it stays visible with the Inactive filter.
7. **Given** an item with schedule `psychotropic`, `narcotic` or `x`, **When** it is viewed, **Then**
   it is shown as controlled. **Given** schedule `otc`, `h` or `h1`, **Then** it is not.
8. **Given** an administrator, **When** they try to set the controlled flag directly, **Then** the
   attempt is refused, because the flag follows from the schedule.
9. **Given** a non-formulary item, **When** the administrator links two formulary items to it,
   **Then** both are returned as its alternatives.
10. **Given** two administrators have the same item open, **When** both store a change, **Then** the
    second is told that the item has changed and is asked to reload, and the first change is kept.

---

### User Story 3 - Import items from a CSV file (Priority: P2)

An administrator uploads a CSV file to load many items at once. The system checks every row first. If
all rows are good, all items are created. If any row is bad, nothing is created, and the
administrator sees every problem at once, by row, column and reason.

**Why this priority**: Typing 10,000 items by hand is not practical, but single entry (Story 2) works
without it.

**Independent Test**: Upload a good file, then a file with known mistakes, and compare the item count
before and after each.

**Acceptance Scenarios**:

1. **Given** a file of 100 rows where 3 rows have errors, **When** it is uploaded, **Then** no item
   is created, and the drawer says "3 rows have errors, so nothing was imported" and lists the row,
   field and reason for each bad row.
2. **Given** a file of 100 good rows, **When** it is uploaded, **Then** 100 items are created, each
   with its own new code and a change-history entry.
3. **Given** one row with two mistakes, **When** it is uploaded, **Then** both mistakes are listed.
4. **Given** two rows in one file that describe the same item, or a row that matches an existing
   item, **When** the file is uploaded, **Then** the repeated row is reported as an error and nothing
   is imported.
5. **Given** a list of import errors, **When** the administrator chooses "Download Error List",
   **Then** they receive the same rows, fields and reasons as a file.

---

### User Story 4 - Maintain locations, reorder values and people (Priority: P2)

An administrator sets up the hospital's stores as a tree: central store, pharmacies, then wards, OT
and ICU, each with its own quarantine. For each location they set stock levels per item and choose
who works there and in which role. A pharmacist may set a temporary reorder override for their own
location, with a reason and an end date.

**Why this priority**: Stock (feature 003) needs locations, and access needs assignments. Starting
locations and people can be loaded by setup, so this can follow Stories 1 and 2.

**Independent Test**: Build a small tree, set values for one item in one ward, add and end a
person's assignment, and check that person's access before and after.

**Acceptance Scenarios**:

1. **Given** a main pharmacy, **When** the administrator adds a ward under it, **Then** the ward
   appears under the pharmacy in the tree, with its own quarantine location.
2. **Given** a ward, **When** the administrator tries to place a pharmacy under it, **Then** it is
   refused, with a message that says which parent types are allowed.
3. **Given** ICU 2, **When** the administrator sets par to 40 and the reorder level to 24 for an item
   and chooses "Update Location", **Then** those values are stored for that item at ICU 2 only.
4. **Given** a pharmacist assigned to the OP pharmacy, **When** they set a reorder override there
   with a value, a reason and an end date, **Then** the override applies until the end of that date,
   and the normal reorder level applies again from the next day.
5. **Given** the same pharmacist, **When** they leave out the reason or the end date, **Then** the
   override is refused and the missing field is named.
6. **Given** ICU 2, **When** the administrator adds a person with a role, **Then** that person's next
   request at ICU 2 is allowed according to that role, and the change is in the change history.
7. **Given** a location that still has active locations under it, **When** the administrator tries to
   deactivate it, **Then** it is refused and the active locations are named.
8. **Given** any location, **When** anyone tries to delete it, **Then** the attempt is refused.

---

### User Story 5 - Maintain vendors (Priority: P2)

An administrator keeps one record per supplier: tax numbers, drug licences, contacts, terms, the
items it may supply, and whether the hospital may buy from it.

**Why this priority**: Rate contracts and purchase orders need vendors, but items and locations come
first.

**Independent Test**: Add a vendor, try to add it again, try to change its GSTIN, and put it on hold.

**Acceptance Scenarios**:

1. **Given** a vendor with a GSTIN, **When** the administrator adds another vendor with the same
   GSTIN, **Then** it is refused, and the message names the existing vendor.
2. **Given** an existing vendor, **When** anyone tries to change its GSTIN, on the screen or directly
   on the server, **Then** it is refused and the GSTIN is unchanged.
3. **Given** an active vendor, **When** the administrator changes its status to on hold, **Then** the
   new status is shown, and the old and new status are in the change history.
4. **Given** any vendor, **When** anyone tries to delete it, **Then** the attempt is refused.
5. **Given** a vendor with two drug licences, **When** it is viewed, **Then** both numbers and both
   expiry dates are shown.
6. **Given** a vendor whose GSTIN was typed wrongly, **When** the administrator deactivates it and adds
   the vendor again with the same PAN and the correct GSTIN, **Then** the new vendor is accepted, and
   both records and their histories are kept.
7. **Given** a blacklisted vendor, **When** the administrator deactivates it and adds a vendor with the
   same PAN, **Then** it is refused, so that a new record cannot be used to avoid the blacklist.

---

### User Story 6 - Supply approval rules and document numbers to later flows (Priority: P2)

Later flows ask two questions of this feature: "Who must approve this document at this value?" and
"What is the next document number?" The answers must be the same everywhere. Administrators and
auditors can read the approval rules, but nobody changes them on screen in this feature.

**Why this priority**: Feature 004 cannot start without both, but nothing in this feature uses them.

**Independent Test**: Ask for the approvers at amounts on, just above and just below each limit, and
ask for many document numbers at the same moment.

**Acceptance Scenarios**:

1. **Given** a purchase order of ₹1,00,000.00, **When** the approver is requested, **Then** the
   answer is Finance manager. **Given** ₹1,00,000.01, **Then** it is Head of Finance.
2. **Given** a purchase order of ₹10,00,000.00, **Then** the answer is Head of Finance. **Given**
   ₹10,00,000.01, **Then** both Head of Finance and Medical Superintendent are required.
3. **Given** an emergency purchase of ₹25,000.01, **When** the approver is requested, **Then** the
   answer is that no approver is set, and the document cannot be treated as approved.
4. **Given** the last purchase order number for the central store in 2026-27 was
   `PO/CS/2026-27/000418`, **When** the next is requested, **Then** it is `PO/CS/2026-27/000419`.
5. **Given** a number was issued to a draft that then failed or was abandoned, **When** the next
   number is requested, **Then** the abandoned number is not issued again.
6. **Given** 100 requests for a number at the same moment, **When** they complete, **Then** all 100
   numbers are different.
7. **Given** the date changes from 31 March to 1 April 2027 in the hospital's time zone, **When** the
   next number is requested, **Then** it uses `2027-28` and starts at `000001`.
8. **Given** two people, **When** a later flow checks that an approver is not the person who raised
   the document, **Then** different people pass and the same person is refused, whatever roles they
   hold.

---

### User Story 7 - Maintain rate contracts (Priority: P3)

An administrator records the price and terms agreed with a vendor for an item and a period. When
several contracts are valid, the system lists the cheapest first, after discount and GST.

**Why this priority**: Purchasing (feature 004) needs contracts. If time runs out, setup can load
them and this screen can follow.

**Independent Test**: Enter two valid contracts and one expired contract for the same item and check
the list and its order.

**Acceptance Scenarios**:

1. **Given** two valid contracts for one item, each for a pack of 100: Vendor A at ₹55.00 with no
   discount and 12% GST, and Vendor B at ₹60.00 with 10% discount and 12% GST, **When** valid
   contracts are requested, **Then** Vendor B is first (₹0.6048 per unit) and Vendor A second
   (₹0.6160 per unit).
2. **Given** two valid contracts for packs of different sizes, **When** they are listed, **Then** they
   are ordered by cost per issue unit, not per pack.
3. **Given** a contract that ended yesterday, one that starts tomorrow and one that is inactive,
   **When** valid contracts are requested, **Then** none of them is listed.
4. **Given** a contract whose last valid day is today, **When** valid contracts are requested, **Then**
   it is listed.
5. **Given** an item that is not on a vendor's approved list, **When** the administrator adds a
   contract for that vendor and item, **Then** it is refused and the message says what to do next.
6. **Given** any contract, **When** anyone tries to delete it, **Then** the attempt is refused. It can
   be deactivated.

### Edge Cases

- The page number in the address is past the last page, for example after a filter change: the screen
  says there are no results on that page and offers the first page.
- The address holds a filter value that does not exist: the value is ignored and the screen says so.
- A person signs in but is not registered in the PMS, is inactive or has no active assignment: they
  see a no-access screen and no master data.
- A person holds two roles at one location, or the same role at two: each assignment is checked on its
  own, and access is the sum of them.
- The administrator tries to end the last active administrator assignment: it is refused, because
  nobody could then give access.
- An item used in a rate contract is deactivated: the contract stays on record, and the item is no
  longer offered in pickers.
- An inactive item or vendor is needed again: the administrator reactivates it, and that is recorded.
- A linked formulary alternative becomes inactive or non-formulary: it stops being suggested.
- The CSV file is empty, is not a CSV, lacks a required column, has an unknown column or is over the
  row limit: the whole file is refused with one clear message, before any row is checked.
- The same good file is uploaded twice: every row in the second upload is reported as a duplicate.
- A CSV value starts with a character that a spreadsheet treats as a formula: it is stored as plain
  text, and the downloaded error list cannot run it.
- The connection drops during an import: either all the items exist or none do.
- A number sequence reaches 999999 in one financial year: the next request is refused with a clear
  error. Numbers never restart or repeat.
- A GSTIN is entered with small letters or spaces: it is stored in its standard form, so that a
  duplicate is still found.

## Requirements *(mandatory)*

### Flow and Decision Traceability

- **Approved decision**: this feature is in scope because of D-025.
- **Diagram nodes implemented**: none. The diagram does not show how master data is maintained.
- **Data supplied to later decisions**:

| Decision point | Diagram node | What this feature supplies |
| --- | --- | --- |
| D1.1 | `F1:"Formulary item?"` | Formulary status and alternatives |
| D1.4 | `F1:"Rate contract exists?"` | Valid contracts, lowest landed cost first |
| D1.5 | `F1:"Finance approves PO?"` | Approval rules by value, and approver levels |
| D3.4 | `F3:"Narcotic or Schedule X?"` | The derived controlled flag (D-024) |

- **Other decisions relied on**: D-001 (the browser uses only the backend), D-006 (one hospital,
  scoped by `hospital_id`), D-020 (manual as source), D-021 (mock login in local and test only),
  D-022 (error format), D-023 (approver levels and value bands).

### Functional Requirements

**Access by role and location**

- **FR-001**: The system MUST identify the signed-in person on every request, and MUST refuse a
  missing, expired or invalid sign-in with 401. The only exceptions are the health check and, while mock
  login is enabled, the list of mock users that its sign-in screen needs. [§16.1, §16.2, D-021]
- **FR-002**: The system MUST record a person's access as assignments. Each assignment joins one
  person, one role and one location, with a start date and an optional end date. [§16.2]
- **FR-003**: An administrator or auditor assignment MUST cover all locations, because their work
  covers the whole hospital. An assignment MAY cover all locations for the other roles that the
  manual makes hospital-wide: Chief Pharmacist, purchase officer, finance approver, accounts payable
  and Drug Committee. Every other role MUST be assigned to one location at a time. [§16.2]
- **FR-004**: The system MUST allow an action only when the person has an active assignment whose role
  permits that action at the location concerned. Otherwise it MUST refuse with 403 and return none of
  the data. [§16.2]
- **FR-005**: Access MUST match the Access Table below, both on screen and when the server is called
  directly. [§16.2, §3.1]
- **FR-006**: The system MUST return, for the signed-in person, their identity, active assignments,
  approver levels and the permissions that follow from them. [§16.2]
- **FR-007**: A change to an assignment MUST take effect from the person's next request. [§16.2]
- **FR-008**: An assignment MAY carry one approver level: `hod`, `drug_committee`, `finance_manager`,
  `head_of_finance`, `medical_superintendent`, `chief_pharmacist`, `store_in_charge` or
  `internal_audit`. [§4.7, D-023]
- **FR-009**: The system MUST provide one shared check that two actions were done by different people.
  It MUST compare the people, not their roles, and MUST record a refused attempt. [§3.3]
- **FR-010**: Mock login MUST work only in the `local` and `test` environments. In any other, the
  server MUST refuse to start while mock login is enabled. [§16.1, D-021]

**Items and formulary**

- **FR-011**: The system MUST hold one record per stocked item with the fields in the Item Fields
  table, and MUST refuse a record that lacks a required field or has a value that is not allowed.
  [§4.1]
- **FR-012**: The system MUST generate a unique item code, such as `ITM-00412`. It MUST NOT accept a
  typed code or change a code later. [§4.1]
- **FR-013**: The system MUST derive one read-only controlled flag (`is_controlled`) that is true when
  the schedule is `narcotic`, `psychotropic` or `x`, and false otherwise. [§4.1, §11.1, D-024]
- **FR-014**: The system MUST let an administrator link one or more alternatives to a non-formulary
  item. Only active items with status `formulary` or `restricted_formulary` MUST be suggested. [§4.2]
- **FR-015**: The system MUST refuse an item whose generic name, strength, dosage form, brand and
  manufacturer all match an existing item, ignoring letter case and extra spaces. [§4.1]
- **FR-016**: Item pickers for orders and indents MUST offer active items only. Every signed-in person
  with an active assignment MAY search the picker. [§4.1]
- **FR-017**: People with item access MUST be able to search by name or code and filter by schedule
  and status. The status filter MUST start at Active. [§4.1, C-05]

**Import**

- **FR-018**: An administrator MUST be able to create items from a CSV file with one header row and the
  columns of the Item Fields table, without the item code and the controlled flag. [§4.1]
- **FR-019**: The import MUST check every row by the same rules as single entry, and MUST find
  duplicates inside the file and against existing items. [§4.1]
- **FR-020**: The import MUST be all or nothing. If any row fails, no item is created. [§4.1, D-025]
- **FR-021**: A failed import MUST return every error as `row`, `field` and `reason`. The row number
  MUST match the line number in the file, with the header as row 1. [§4.1]
- **FR-022**: The import MUST only create items. It MUST NOT change existing items. [§4.1]

**Vendors**

- **FR-023**: The system MUST hold one record per vendor with the fields in the Vendor Fields table.
  [§4.3]
- **FR-024**: The system MUST refuse a new vendor whose GSTIN matches any existing vendor, or whose PAN
  matches a vendor that is not deactivated or is blacklisted, and MUST name that vendor. The same check
  applies when a vendor is reactivated. [§4.3]
- **FR-025**: GSTIN and PAN MUST be read-only after the vendor is created, on screen and on the
  server. [§4.3, §3.3]
- **FR-026**: The system MUST check that a GSTIN and a PAN are well formed, that the GSTIN's check digit
  is correct, and that the PAN inside the GSTIN matches the PAN entered. [§4.3]
- **FR-027**: A vendor MUST have exactly one status: `active`, `on_hold` or `blacklisted`. Separately, a
  vendor record that is no longer used or was entered wrongly can be deactivated (`is_active`). It is
  never deleted. [§4.3]
- **FR-028**: An administrator MUST be able to maintain the list of items each vendor may supply
  (`vendor_item`). [§4.3]

**Rate contracts**

- **FR-029**: The system MUST hold rate contracts with the fields in the Rate Contract Fields table.
  [§4.4]
- **FR-030**: The system MUST refuse a contract when its end date is before its start date, its minimum
  quantity is above its maximum, or its item is not on the vendor's approved list. [§4.4, §4.3]
- **FR-031**: A contract MUST count as valid when it is active, its vendor is not deactivated, and
  today's date, in the hospital's time zone, is from `valid_from` to `valid_to`, both included. [§4.4]
- **FR-032**: Landed cost MUST be calculated per issue unit with exact decimals: the rate less
  discount, plus GST, divided by the issue units in the pack. Comparison MUST use the unrounded
  result. [§4.4, D-023]
- **FR-033**: Valid contracts for an item MUST be listed by lowest landed cost first. If equal, the
  shorter lead time comes first, then the lower contract number. [§4.4]

**Locations and reorder values**

- **FR-034**: The system MUST hold locations with a unique code, a name, a type, a parent, a cost
  centre, storage zones and an active flag. The types are `central_store`, `pharmacy`, `ward`, `ot`,
  `icu` and `quarantine`. The zones are room temperature, cold chain and controlled-drug cabinet.
  [§4.5, §2.2]
- **FR-035**: The system MUST enforce the store hierarchy: a central store has no parent; a pharmacy
  is under a central store; a ward, OT or ICU is under a pharmacy; a quarantine is under one of the
  other types. [§2.2, §4.5]
- **FR-036**: Every central store, pharmacy, ward, OT and ICU MUST have its own quarantine location,
  created with it. [§2.2, §2.5]
- **FR-037**: A location's code MUST NOT change after it is created, because document numbers contain
  it. [§4.5, §13.4]
- **FR-038**: The system MUST refuse to deactivate a location that has active locations under it, other
  than its own quarantine, which is deactivated with it. [§4.5]
- **FR-039**: The system MUST hold, for each item at each location: reorder level, safety stock,
  maximum stock level, par level, ABC class (A, B or C), VED class (vital, essential or desirable),
  and a manual override with value, reason and end date. Quantities are in issue units and are zero or
  more. [§4.6, §4.5]
- **FR-040**: A manual override MUST have a value, a reason and an end date that is today or later. It
  MUST apply to the end of that date, after which the stored reorder level applies. [§4.6]
- **FR-041**: Pharmacists and the Chief Pharmacist MUST be able to set an override at locations they
  are assigned to. They MUST NOT change any other reorder value. [§4.6, §16.2]
- **FR-042**: An administrator MUST be able to view, add and end people's assignments at a location,
  including the approver level. Only people already registered in the PMS can be added. [§4.5, §16.2,
  D-025]
- **FR-043**: The system MUST refuse to end the last active administrator assignment. [§16.2]

**Approval rules**

- **FR-044**: The system MUST hold approval rules by document type, value band and required approver
  level, loaded with the defaults in the Approval Rules table. [§4.7]
- **FR-045**: A band MUST apply when the amount is `<=` its upper limit and above the limit of the band
  before it, using exact decimals, so that no amount falls between two bands. [§4.7, D-023]
- **FR-046**: When a rule needs two approver levels, the system MUST return both as required. [§4.7]
- **FR-047**: When no rule covers a document type and amount, the system MUST answer that no approver is
  set. It MUST NOT treat the document as approved. [§4.7]
- **FR-048**: Administrators and auditors MUST be able to view the approval rules. This feature MUST NOT
  offer a way to change them on screen. [§4.7, D-025]

**Document numbers**

- **FR-049**: The system MUST generate document numbers as
  `{PREFIX}/{LOCATION_CODE}/{FY}/{RUNNING_6_DIGIT}`, for example `PO/CS/2026-27/000418`. It MUST NOT
  accept a typed number. [§13.4]
- **FR-050**: The running number MUST be separate for each prefix, location and financial year (April to
  March, in the hospital's time zone), and MUST start at `000001`. [§13.4]
- **FR-051**: An issued number MUST NOT be issued again, even when its draft fails, is abandoned or is
  deleted, or when many are requested at once. Gaps are acceptable. [§13.4]

**Change history and deactivation**

- **FR-052**: Every creation, change, deactivation and reactivation of master data, reorder values and
  assignments MUST write a change-history entry with: the person, their role and location, the device,
  the date and time, the record, the field, the old value, the new value, and the reason where one is
  required. Changing several fields records each one. [§16.3]
- **FR-053**: The change and its history entry MUST be stored together. If one fails, neither is
  stored. [§16.3]
- **FR-054**: Nobody, including an administrator, MUST be able to change or delete a history entry by
  any route, including directly in the data store. [§16.3]
- **FR-055**: Auditors and administrators MUST be able to read the change history of a record. Others
  MUST be refused. [§16.2, §16.3]
- **FR-056**: The system MUST NOT delete items, vendors, rate contracts, locations, reorder values,
  approval rules, people or assignments. They are deactivated, ended or given another status. [§4.1,
  §4.3, §16.3]
- **FR-057**: When someone stores a change to a record that has changed since they opened it, the system
  MUST refuse it and ask them to reload. [§16.3]

**Screens**

- **FR-058**: The Master data page (C-05) MUST have the tabs Items, Vendors, Rate contracts, and
  Locations & people. Each tab appears only for people who may view it. [§4.1–§4.5, §16.2, C-05]
- **FR-059**: Search text, filters and page number MUST be kept in the page address, so that a refresh
  or a shared link shows the same view. [§4.1, C-05]
- **FR-060**: Adding, editing and importing MUST open in a right-side drawer: C-D1 for items, C-D2 for
  import, C-D4 for rate contracts, and C-D5 for a location and its people. [§4.1, §4.4, §4.5, UI rules
  1–2]
- **FR-061**: Each page MUST have at most one main (blue) button. Every button MUST say what it does,
  for example "+ Add Item", "Update Item", "Deactivate Item", "Import Items from CSV", "Add Rate
  Contract" and "Update Location". Submit, Save, Confirm, Cancel and OK MUST NOT be used alone. [§4.1,
  UI rules 1 and 4]
- **FR-062**: When an action is refused, the screen MUST say why and what to do next. Field errors MUST
  appear beside the field. [§4.1, UI rule 5]
- **FR-063**: Controls that a person may not use MUST NOT be shown, and the server MUST still refuse the
  action. [§16.2, UI rule 7]
- **FR-064**: Every error from the server MUST use the one error format of D-022, including lists of
  field and row errors. [§4.1, D-022]

### Item Fields

[§4.1] Required fields are marked *.

| Field | Allowed values |
| --- | --- |
| Item code* | Generated, unique |
| Generic name*, strength*, dosage form* | Text. Stored separately, shown together |
| Brand name, manufacturer | Text |
| Category* | `medicine`, `iv_fluid`, `surgical_consumable`, `implant`, `reagent`, `nutrition` |
| Therapeutic class | Text (ATC or local class) |
| Formulary status* | `formulary`, `restricted_formulary`, `non_formulary` |
| Schedule* | `otc`, `h`, `h1`, `x`, `narcotic`, `psychotropic` |
| Controlled (`is_controlled`) | Derived, read-only |
| High-alert flag, look-alike/sound-alike (LASA) flag | Yes or no; starts at no |
| Storage condition* | `room_temp`, `cold_2_8`, `frozen`, `protect_light` |
| Purchase unit* and conversion* | Unit name, and a whole number of issue units above zero |
| Issue unit* | Smallest unit issued, such as tablet, ampoule, vial or bottle |
| Pack integrity rule | Part packs may be returned, or sealed packs only |
| HSN code*, GST rate* | 4, 6 or 8 digits; a percentage from 0 to 100 |
| MRP per pack, pricing basis | Amount of zero or more; text |
| Minimum shelf life on receipt* | Starts at 75% of total shelf life or 12 months, whichever is less |
| Vendor takes returns, return window | Yes or no; days, required when yes |
| Active (`is_active`)* | Yes or no; starts at yes |

Strength and dosage form may be marked "not applicable" for items that are not medicines.

### Vendor Fields

[§4.3] Required fields are marked *.

| Field | Allowed values |
| --- | --- |
| Vendor code* | Generated, unique |
| Legal name*, trade name | Text |
| GSTIN*, PAN* | Well formed, unique, read-only after creation |
| Drug licences* | One or more, each with a number and an expiry date |
| Address*, contact persons* | Text; one or more contacts |
| E-mail for POs and recall notices* | Valid e-mail address |
| Payment terms* | Days, counted from the GRN date or the invoice date |
| Approved items | Items this vendor may supply |
| Return policy | Near-expiry return window in days; credit or replacement |
| Status* | `active`, `on_hold`, `blacklisted`; starts at `active` |
| Active record (`is_active`)* | Yes or no; starts at yes |

### Rate Contract Fields

[§4.4] All fields are required except discount, which starts at 0%.

| Field | Allowed values |
| --- | --- |
| Contract number | Text, unique for the vendor |
| Vendor, item | Existing records; fixed after creation |
| Pack | Whole number of issue units above zero |
| `valid_from`, `valid_to` | Dates |
| Base rate per pack | Amount above zero |
| Discount, GST | Percentages from 0 to 100 |
| Minimum and maximum order quantity | In packs |
| Lead time | Days, zero or more |
| Ceiling value | Amount above zero |
| Active | Yes or no; starts at yes |

### Approval Rules

[§4.7, D-023] Loaded by setup. Amounts are in rupees.

| Document type | Measured | Above | Up to (`<=`) | Required approver levels |
| --- | --- | --- | --- | --- |
| Purchase requisition | Any value | – | – | `hod`, of the requesting department |
| Non-formulary request | Any value | – | – | `drug_committee` |
| Purchase order | Per order | 0 | 1,00,000 | `finance_manager` |
| Purchase order | Per order | 1,00,000 | 10,00,000 | `head_of_finance` |
| Purchase order | Per order | 10,00,000 | No limit | `head_of_finance` and `medical_superintendent` |
| Emergency local purchase | Per event | 0 | 25,000 | `head_of_finance`, after the event |
| Expiry write-off | Per batch | 0 | 10,000 | `chief_pharmacist` |
| Expiry write-off | Per batch | 10,000 | No limit | `chief_pharmacist` and `head_of_finance` |
| Stock-take variance | Per item | 0 | 5,000 | `store_in_charge` |
| Stock-take variance | Per item | 5,000 | No limit | `chief_pharmacist` and `internal_audit` |

### Access Table

[§3.1, §16.2, §4.6] "Own" means locations the person is assigned to.

| Role | Items | Vendors and contracts | Locations and reorder values | People | Approval rules | Change history |
| --- | --- | --- | --- | --- | --- | --- |
| Administrator | View, change, import | View, change | View, change | View, change | View | View |
| Chief Pharmacist | View | View | View own; set override at own | – | – | – |
| Pharmacist | View | View | View own; set override at own | – | – | – |
| Store keeper, store in-charge | View | View | View own | – | – | – |
| Purchase officer | View | View | View own | – | – | – |
| Auditor | View | View | View | View | View | View |
| All other roles | Picker only | – | – | – | – | – |

The other roles are HOD, Drug Committee, finance approver, accounts payable, QC officer, second
signatory, nursing in-charge, staff nurse, prescriber and billing desk. The manual's two external
roles, vendor and waste vendor, do not sign in.

### Acceptance Criteria Traceability

The criteria are those of issue #3.

| Issue #3 criterion | Scenarios | Requirements |
| --- | --- | --- |
| Filtering 10,000 items by schedule and opening page 3 survives a refresh | Story 2: 1, 2 | FR-017, FR-059 |
| Inactive items are excluded from order and indent pickers | Story 2: 3 | FR-016 |
| A CSV with 3 bad rows in 100 imports nothing and reports each bad row | Story 3: 1 | FR-019, FR-020, FR-021 |
| A duplicate GSTIN is refused, and GSTIN is read-only after creation | Story 5: 1, 2 | FR-024, FR-025 |
| With two valid contracts for an item, the lowest landed cost is listed first | Story 7: 1, 2 | FR-031, FR-032, FR-033 |
| A pharmacist assigned only to the OP pharmacy gets 403 on ICU stock settings | Story 1: 1, 2 | FR-004, FR-005 |
| An item edit records who, when, old value and new value, and that record cannot be altered | Story 2: 4, 5 | FR-052, FR-053, FR-054 |
| Records can be deactivated but not deleted | Story 2: 6; Story 4: 8; Story 5: 4; Story 7: 6 | FR-056 |

### Key Entities

- **Item**: a product the hospital stocks. It may have formulary alternatives and reorder values.
- **Formulary Alternative**: a link from a non-formulary item to a formulary item to use instead.
- **Vendor**: a supplier, with licences, contacts and a list of approved items.
- **Vendor Item**: a link that says a vendor may supply an item.
- **Rate Contract**: the price and terms for one item from one vendor for a period.
- **Location**: a place that holds stock, with a parent location and its own quarantine.
- **Reorder Parameter**: the stock levels, classes and override for one item at one location.
- **Approval Rule**: a document type and value band, with the approver levels it requires.
- **User**: a named person who can sign in.
- **Role Assignment**: one user in one role at one location, or all locations, for a period, with an
  optional approver level.
- **Document Sequence**: the last number issued for a prefix, location and financial year.
- **Audit Entry**: a permanent record of one change. This is the change history.

Every record belongs to one hospital. [D-006]

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: With 10,000 items, a person finds a known item by name or code in under 15 seconds, and
  each search, filter or page change shows its result within 2 seconds.
- **SC-002**: Every tested combination of role, location and action gives the result in the Access
  Table, both on screen and when calling the server directly.
- **SC-003**: Every master data change made in testing has a matching history entry, and every attempt
  to alter an entry fails.
- **SC-004**: An administrator fixes a file with known errors using only the error list, and the
  corrected file imports on the next upload.
- **SC-005**: In every failed import tested, the number of items is the same before and after.
- **SC-006**: 1,000 document numbers requested by many users at once contain no duplicates.
- **SC-007**: For every limit in the Approval Rules table, the amounts at the limit and one paisa above
  it return the correct approvers.
- **SC-008**: An administrator adds a complete item in under 3 minutes on the first try.
- **SC-009**: A file of 10,000 good rows is imported, and the result is shown, in under 20 seconds.

## Assumptions

**Defaults chosen where the sources were silent**

- Only administrators (`pms_admin`) change master data, as §3.1 gives them that duty. C-D4 is labelled
  "Purchase officer" in the wireframes, but §16.2 lets `purchase_officer` only view contracts, so the
  manual is followed. Approved by the project owner on 2027-01-02.
- PAN duplicates are blocked because §4.3 blocks duplicates of both numbers. A supplier with GSTINs in
  two states is therefore one active vendor record here. A deactivated record does not block its PAN,
  unless the vendor is blacklisted.
- A GSTIN typed wrongly cannot be corrected, because §3.3 requires two people for that change and the
  change-request workflow (§4.9) is out of scope. The fallback, approved by the project owner on
  2027-01-02, is to deactivate the vendor and create it again. Its rate contracts must be entered again.
  The check digit (FR-026) catches most typing mistakes first.
- The manual names no approver for an emergency purchase above ₹25,000. This is an open item for
  the emergency purchase feature. Until then the answer is "no approver set" (FR-047), as approved by the
  project owner on 2027-01-02.
- The manual does not list the patient price rules, so pricing basis is stored as text. Feature 008
  defines the rules when it prices a dispense.
- Once stock exists, an item's unit conversion must not change, and a location that holds stock must not
  be deactivated. Feature 003 adds both checks, because there is no stock yet.
- One import file holds up to 10,000 rows.
- The item list shows 50 items per page, in item code order.

**Screens**

- The wireframes have no form for a vendor. It uses the same right-side drawer pattern as items, as
  approved by the project owner on 2027-01-02.
- C-D1, C-D4 and C-D5 show only some of the fields. The full field tables above decide what each drawer
  holds.
- There is no change-history screen in this feature, because none is drawn. The history can be read
  through the server by the roles in the Access Table.
- Sign-in screens (C-M1, C-M2), two-step sign-in and session time-out (§16.1) are not part of this
  feature. Real sign-in needs at least a basic sign-in form, and the plan decides its smallest version.

**Dependencies**

- Feature 001, trimmed by D-029, supplies the shared layout, page guard and sign-in screen. The 002
  branches are built on top of it. The mock identities in the backend are part of this feature.
- People's sign-in accounts are created in the sign-in service and registered in the PMS by setup.
- D-016 is open. Access rules on the existing data store must be checked before this feature stores data
  there.
- All data is made up. No real patient or vendor data is used.

**Out of scope**

- Batches, stock balances and the stock ledger (003). Requisitions, purchase orders and goods receipts
  (004 and 005).
- Vendor bank details and vendor performance rating (§4.3).
- The change-request workflow (§4.9) and deputies for approvers (§3.4).
- Calculating reorder levels, safety stock or usage (§4.6).
- The list of items a ward may indent (§4.5), which comes with feature 006.
- System parameters (§4.8), which come with the features that use them.
- Blocking purchase orders for licence expiry, vendor status or contract ceiling (004).

## Owner-Set Constraints for the Plan

The project owner fixed these technical points in the brief. They are kept apart from the requirements
and are input to `/speckit-plan`.

- `GET /me` returns the data in FR-006. `POST /items/import` performs the import.
- Issue #3 lists read and create operations for vendors, rate contracts and locations, and an update
  only for items. FR-025, FR-027, FR-038, FR-042 and FR-056 also need updates for vendors, contracts,
  locations, reorder values and assignments, so the contract must add them.
- `require(role, location)` and `assert_different_actor()` are the shared guards for FR-004 and FR-009.
  Permissions follow from the role (FR-006), and screens check permissions (constitution XVIII).
- `get_current_user` verifies Supabase JWTs.
- Money, rates and quantities use `Decimal`, never floats.
- Errors use RFC 9457 `application/problem+json`. Import errors are listed as `{ row, field, reason }`.
- `doc_sequence` is the one source of document numbers. `audit_log` is append-only in the database.
- Drawers use the `Sheet` component.
- The brief names entities in the singular. The constitution requires plural table names, so the plan
  sets the final names.
