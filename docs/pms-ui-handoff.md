# PMS UI handoff (wireframes v3)

Input for `/speckit.specify` and `/speckit.plan`. Screen IDs match the Figma page "Wireframes v3".
Flow numbers follow Operations Manual v2.0. Stack: React, TypeScript, Tailwind CSS, shadcn/ui.

Status: Figma Wireframes v3 is frozen. Release tags in this file replace the single MVP tag shown in Figma section 6.
Ready for `/speckit.specify` on 2 Jan 2027.

ID format: `F1-04` page, `F1-D6` drawer, `F2-M1` modal, `F1-S3` state. `C` is the core shell.

## 1. UI rules

1. Each page has at most one hero button (blue).
   - List pages: top right of the page header.
   - Long forms and detail pages: sticky bottom bar.
   - Drawers and modals: bottom right.
2. Side tasks open in a right-side drawer, not a new page.
3. Irreversible or regulated actions open an alert dialog. The red button stays disabled until every step is done.
4. Buttons say what will happen. Do not use Submit, Save, Confirm, Cancel or OK alone.
5. Every blocked action says why, and what to do next.
6. Breadcrumbs on flow pages start with the flow name, for example `Flow 3: Patient Dispensing › Orders › ORD-1185`.
7. The API enforces every rule. The UI only explains it.

## 2. Alert tiers

| Tier | Looks like | Use only for | Who sees it |
|---|---|---|---|
| 1 | Full-width red banner | Active recall | Locations holding the item, and the Chief Pharmacist, until their part is done |
| 2 | Amber badge on the action card. Amber banner only when a target time is missed | STAT order waiting, red-band expiry (30 days or less), overdue ward receipt | The role that owns the queue |
| 3 | No banner | Everything else | Everyone |

Temperature sensor alerts are `Deferred - Phase 2`. Do not build a cold-chain banner in v1.

Form errors appear beside the field. Expiry band colours in tables are labels, not alerts.

| Band | Days left | Badge variant |
|---|---|---|
| Amber, 90 days | 61–90 | `amber90` |
| Amber, 60 days | 31–60 | `amber60` |
| Red, 30 days | 1–30 | `red30` |
| Expired | 0 or less | `expired` |

## 3. Dashboard template

One component. Each role is a config object.

```ts
type Tone = "neutral" | "amber";

interface DashboardConfig {
  role: string;
  nav: { label: string; to: string }[];            // 5 at most
  hero: { label: string; to: string };             // exactly 1
  cards: {                                         // 3 or 4
    label: string;
    countKey: string;
    badge?: { text: string; tone: Tone };
    linkLabel: string;
    to: string;
  }[];
  queues: { tab: string; queryKey: string }[];     // the first one is the default
}
```

| Role | Hero | Cards | Default queue | Left navigation |
|---|---|---|---|---|
| Pharmacist | Verify Next Order | STAT orders to verify; Ward indents to review; Batches expiring in 30 days; Ward receipts not confirmed | Orders to verify | Home, Orders, Indents & returns, Stock & expiry, Controlled drugs |
| Store keeper | Receive Goods (GRN) | Deliveries to receive; Items below reorder level; Batches expiring in 30 days; Write-offs to send | Deliveries to receive | Home, Goods receipt, Reorder & PRs, Stock & expiry, Returns & write-offs |
| Ward nurse | + New Indent | Deliveries to confirm; Indents returned to you; Items below par | My indents | Home, Indents, Receipts, Returns, Ward stock |
| Purchase officer | + Create PO | Approved PRs ready for PO; Quotes to compare; Vendor replies overdue; POs returned by Finance | PRs ready for PO | Home, PRs & POs, Quotes, Vendors & contracts, Vendor returns |
| Chief Pharmacist | Review Approvals | Approvals waiting; Active recalls; Batches expiring in 30 days; Near-expiry items not actioned | Approvals | Home, Approvals, Recalls, Expiry & write-offs, Controlled drugs |
| HOD, Finance, Drug Committee | Review Approvals | Waiting for you; Returned to requester; Overdue | Approvals | Home, Approvals |
| QC officer | Check Next Batch | Batches waiting for QC; Waiting over 1 day; Failed, to return | Waiting for QC | Home, QC queue, Quarantine |
| Prescriber | + New Order | Pharmacist questions; Substitutions to approve; Recall notices | Pharmacist questions | Home, My orders, Queries |

Top right for everyone: bell, help, avatar. The settings gear shows only for roles with access.

## 4. Locked decisions

1. **Dispensing FEFO.** v1 has no stock reservation or release API.
   - `Verify Order` stores the verification only.
   - F3-03 shows "Suggested FEFO Batch — allocated on dispense". It is read only and holds no lock.
   - `Dispense to Patient` allocates and deducts stock in one transaction, with `SELECT ... FOR UPDATE`. If the scanned batch is no longer available, nothing is posted and the API returns 409.
2. **Ward indent.** Review and issue are separate actions on separate pages.
   - Step 1, F2-03: `Approve Indent`, `Partially Approve` or `Return to Ward` calls the review API. No stock moves. It works even when pharmacy stock is zero.
   - Short lines become Awaiting Stock and raise an internal requisition (D2.2). The rest can be issued now.
   - Step 2, F2-06: after scanning, `Confirm & Issue to Ward` allocates by FEFO and moves stock to In Transit in one transaction. The pick list is a read-only suggestion and holds no lock.
3. **Cold chain.** v1 has no sensors and no cold-chain banner.
   - GRN (F1-D6) and return inspection (F2-D3) ask "Cold chain intact (2–8 °C)?" for cold items. A person answers.
   - GRN also keeps a typed reading, because form B2 and §5.6 rule 8 require a temperature record.
4. **Red banner.** Active recall only, from v1.1.0.

## 5. Release scope

Build in this order. Anything not tagged `MVP - v1.0.0` must not hold up the Week 13 release.

| Release Scope | When | What is in it | Issues | Pages | Drawers | Modals |
|---|---|---|---|---|---|---|
| `MVP - v1.0.0` | Week 13 | Core Shell, Flow 1, Flow 2, Flow 3, Flow 4 near-expiry watch list | #3 to #11 | 22 | 23 | 4 |
| `MVP - v1.1.0` | Week 14 | Flow 4 watch-list actions, write-off and disposal; Flow 5 recall | #12 | 4 | 7 | 4 |
| `v2.0.0 - Sprint 6` | Week 15, behind a feature flag | AI invoice scanning (F1-D7) | #13 | 0 | 1 | 0 |
| `Deferred - Phase 2` | Not planned | See the feature table below | None | 0 | 0 | 0 |

Pages / drawers / modals by area:

| Area | MVP - v1.0.0 | MVP - v1.1.0 |
|---|---|---|
| Core shell | 5 / 6 / 2 | 0 / 0 / 0 |
| Flow 1: Procurement | 4 / 10 / 0 | 0 / 0 / 0 |
| Flow 2: Ward Indent | 6 / 3 / 1 | 0 / 0 / 0 |
| Flow 3: Patient Dispensing | 6 / 4 / 1 | 0 / 0 / 0 |
| Flow 4: Expiry Management | 1 / 0 / 0 | 1 / 3 / 2 |
| Flow 5: Recall | 0 / 0 / 0 | 3 / 4 / 2 |
| **Total** | **22 / 23 / 4** | **4 / 7 / 4** |

These are drawing counts. Some drawings are not separate things to build:
- C-02 is the empty state of C-01 (v1.0.0), and F5-03 is a tab of F5-02 (v1.1.0).
- C-D6 is two dropdown menus, and C-M1 and C-M2 are sign-in steps (all v1.0.0).
- So v1.0.0 is 21 routes, 22 Sheets, 2 Alert Dialogs and sign-in. v1.1.0 adds 3 routes, 7 Sheets and 4 Alert Dialogs.

### Hide these in v1.0.0

The drawings show the finished product. Until v1.1.0 ships:

| Screen | Hide or change |
|---|---|
| Red banner (Tier 1) | Nothing triggers it. Add it with Flow 5 |
| F4-01 | Show bands and the list only. Hide Act on Next Batch, Choose action and Quarantine it. The daily scan still moves expired stock to Blocked |
| C-03 | Hide the Write-offs tab |
| Chief Pharmacist dashboard | Hide the Recalls item and the Active recalls and Near-expiry items not actioned cards. Two cards remain |
| Store keeper dashboard | Hide the Write-offs to send card |
| Prescriber dashboard | Hide the Recall notices card |
| F1-D6 | Hide Scan Invoice until v2.0.0 |
| F2-S2, F3-S3 | Add the recall checks with Flow 5 |

### Features outside the MVP

| Feature | Manual | What v1 does instead | Release Scope |
|---|---|---|---|
| 3-way invoice matching and payment release | Step 1.18, §12.2 | Stores the invoice number on the GRN and blocks duplicates | Deferred - Phase 2 |
| TPA and insurance claims | Step 3.9, §12.3 | Simple internal charge line for IP. OP is marked paid by the billing desk | Deferred - Phase 2 |
| Live HIS, eMAR and CPOE sync | §12.4 | Orders are typed in F3-02. Patients are synthetic seed data | Deferred - Phase 2 |
| Temperature sensor alerts | §10.4 | Cold-chain question answered by a person | Deferred - Phase 2 |
| Invoice scanning (F1-D7) | Step 1.14, issue #13 | GRN is typed by hand. Hide the Scan Invoice button | v2.0.0 - Sprint 6 |

## 6. Screen and drawer inventory

F2-06 comes between F2-03 and F2-04 in the flow. It has a later number so that the existing IDs did not change.

### Core shell

| ID | Name | Type | Manual step | Release Scope |
|---|---|---|---|---|
| C-01 | Dashboard (one template, config per role) | Page | §14.1 | MVP - v1.0.0 |
| C-02 | Dashboard: all caught up | Page (state of C-01) | §14.1 | MVP - v1.0.0 |
| C-03 | Approvals | Page | §4.7 | MVP - v1.0.0 |
| C-04 | Stock and batch history | Page | §10.2 | MVP - v1.0.0 |
| C-05 | Master data | Page | §4.1–4.7 | MVP - v1.0.0 |
| C-D1 | Edit item | Drawer | §4.1 | MVP - v1.0.0 |
| C-D2 | Import items | Drawer | §4.1 | MVP - v1.0.0 |
| C-D3 | Batch history | Drawer | §16.3 | MVP - v1.0.0 |
| C-D4 | Rate contract | Drawer | §4.4 | MVP - v1.0.0 |
| C-D5 | Location and people | Drawer | §4.5, §16.2 | MVP - v1.0.0 |
| C-D6 | Help and settings | Drawer drawing (build as dropdown menus) | §17.3–17.7 | MVP - v1.0.0 |
| C-M1 | Sign in | Modal (or plain page) | §16.1 | MVP - v1.0.0 |
| C-M2 | 6-digit code | Modal (or plain page) | §16.1 | MVP - v1.0.0 |

### Flow 1: Procurement

| ID | Name | Type | Manual step | Release Scope |
|---|---|---|---|---|
| F1-01 | Reorder suggestions and PR queue | Page | 1.1, 1.2 | MVP - v1.0.0 |
| F1-02 | PO list | Page | 1.5–1.12 | MVP - v1.0.0 |
| F1-03 | GRN receiving dock | Page | 1.13–1.16 | MVP - v1.0.0 |
| F1-04 | Procurement lifecycle detail | Page | 1.2–1.17 | MVP - v1.0.0 |
| F1-D1 | Create PR | Drawer | 1.2 | MVP - v1.0.0 |
| F1-D2 | Committee and HOD decision | Drawer | 1.3, 1.4 | MVP - v1.0.0 |
| F1-D3 | Compare quotes | Drawer | 1.5–1.7 | MVP - v1.0.0 |
| F1-D4 | Finance decision | Drawer | 1.9 | MVP - v1.0.0 |
| F1-D5 | Vendor reply | Drawer | 1.10–1.12 | MVP - v1.0.0 |
| F1-D6 | Receive goods (GRN) | Drawer | 1.13–1.15 | MVP - v1.0.0 |
| F1-D7 | Scanned invoice check | Drawer | 1.14 (issue #13) | v2.0.0 - Sprint 6 |
| F1-D8 | QC check | Drawer | 1.16, 1.17 | MVP - v1.0.0 |
| F1-D9 | Debit note and vendor return | Drawer | 1.15 | MVP - v1.0.0 |
| F1-D10 | Emergency purchase | Drawer | 1.19 | MVP - v1.0.0 |
| F1-D11 | Review emergency purchase | Drawer | 1.20, 1.21 | MVP - v1.0.0 |

### Flow 2: Ward Indent

| ID | Name | Type | Manual step | Release Scope |
|---|---|---|---|---|
| F2-01 | Indents list | Page | 2.1–2.12 | MVP - v1.0.0 |
| F2-02 | New indent | Page | 2.1, 2.2 | MVP - v1.0.0 |
| F2-03 | Review indent (step 1) | Page | 2.3–2.5 | MVP - v1.0.0 |
| F2-06 | Pick and issue (step 2) | Page | 2.5–2.7 | MVP - v1.0.0 |
| F2-04 | Count delivery | Page | 2.8, 2.10–2.12 | MVP - v1.0.0 |
| F2-05 | New return | Page | 2.11, 2.13 | MVP - v1.0.0 |
| F2-D1 | Use another batch | Drawer | 2.7 | MVP - v1.0.0 |
| F2-D2 | Report a delivery problem | Drawer | 2.9 | MVP - v1.0.0 |
| F2-D3 | Inspect return (shared: `return_type: ward \| patient`) | Drawer | 2.14, 2.15, 3.12, 3.13 | MVP - v1.0.0 |
| F2-M1 | Reject return (shared: `return_type: ward \| patient`) | Modal | 2.16, 3.12 | MVP - v1.0.0 |

### Flow 3: Patient Dispensing

| ID | Name | Type | Manual step | Release Scope |
|---|---|---|---|---|
| F3-01 | Orders queue | Page | 3.2 | MVP - v1.0.0 |
| F3-02 | New order | Page | 3.1 | MVP - v1.0.0 |
| F3-03 | Verify order | Page | 3.2 | MVP - v1.0.0 |
| F3-04 | Dispense | Page | 3.5–3.8 | MVP - v1.0.0 |
| F3-05 | OP hand-over | Page | 3.9, 3.14 | MVP - v1.0.0 |
| F3-06 | Controlled-drug register | Page | §11.3 | MVP - v1.0.0 |
| F3-D1 | Ask the doctor | Drawer | 3.3 | MVP - v1.0.0 |
| F3-D2 | Doctor's reply | Drawer | 3.4 | MVP - v1.0.0 |
| F3-D3 | Solve a shortage | Drawer | 3.6 | MVP - v1.0.0 |
| F3-D4 | Return patient medicine | Drawer | 3.11–3.13 | MVP - v1.0.0 |
| F3-M1 | 2nd signatory | Modal | 3.7 | MVP - v1.0.0 |

### Flow 4: Expiry Management

| ID | Name | Type | Manual step | Release Scope |
|---|---|---|---|---|
| F4-01 | Near expiry | Page | 4.1–4.5 | MVP - v1.0.0 |
| F4-02 | Write-off detail | Page | 4.6–4.8 | MVP - v1.1.0 |
| F4-D1 | Choose action | Drawer | 4.3–4.5 | MVP - v1.1.0 |
| F4-D2 | New write-off | Drawer | 4.6 | MVP - v1.1.0 |
| F4-D3 | Investigate loss | Drawer | 4.7 | MVP - v1.1.0 |
| F4-M1 | Approve write-off | Modal | 4.6 | MVP - v1.1.0 |
| F4-M2 | Record disposal | Modal | 4.8 | MVP - v1.1.0 |

### Flow 5: Recall

| ID | Name | Type | Manual step | Release Scope |
|---|---|---|---|---|
| F5-01 | Recalls list | Page | 5.1–5.6 | MVP - v1.1.0 |
| F5-02 | Recall detail: locations | Page | 5.2, 5.3 | MVP - v1.1.0 |
| F5-03 | Recall detail: patients and closing | Page (tab of F5-02) | 5.4–5.6 | MVP - v1.1.0 |
| F5-D1 | New recall | Drawer | 5.1, 5.2 | MVP - v1.1.0 |
| F5-D2 | Count recalled stock | Drawer | 5.3 | MVP - v1.1.0 |
| F5-D3 | Log patient contact | Drawer | 5.4 | MVP - v1.1.0 |
| F5-D4 | Vendor return | Drawer | 5.5 | MVP - v1.1.0 |
| F5-M1 | Block batch globally | Modal | 5.3 | MVP - v1.1.0 |
| F5-M2 | Lift block | Modal | §9.5 rule 1 | MVP - v1.1.0 |

## 7. Main buttons and API actions

| Button | Screen | API action | Issue | Release Scope |
|---|---|---|---|---|
| Send PR for Approval | F1-D1 | `POST /requisitions`, then `/submit` | #5 | MVP - v1.0.0 |
| Approve PR | F1-D2 | `/committee-decision`, `/hod-decision` | #5 | MVP - v1.0.0 |
| Create PO with Vendor A | F1-D3 | `/rfqs/{id}/select`, `POST /purchase-orders` | #5 | MVP - v1.0.0 |
| Approve PO | F1-D4 | `/finance-decision` | #5 | MVP - v1.0.0 |
| Post GRN & Send to QC | F1-D6 | `POST /grns`, `/grns/{id}/post` | #6 | MVP - v1.0.0 |
| Pass & Release to Stock | F1-D8 | `/qc-results` | #6 | MVP - v1.0.0 |
| Send Indent to Pharmacy | F2-02 | `POST /indents`, then `/submit` | #7 | MVP - v1.0.0 |
| Approve Indent, Partially Approve, Return to Ward | F2-03, F2-S5 | `/indents/{id}/review` | #7 | MVP - v1.0.0 |
| (Opens the pick list) | F2-06 | `GET /indents/{id}/pick-list` (read only, no DB lock) | #7 | MVP - v1.0.0 |
| Confirm & Issue to Ward | F2-06 | `POST /indents/{id}/issue` (the only call that allocates) | #7 | MVP - v1.0.0 |
| Accept Delivery into Ward | F2-04 | `/issue-vouchers/{id}/receipt` | #7 | MVP - v1.0.0 |
| Reject Return → Move to Quarantine | F2-M1 | `/returns/{id}/inspect` | #8 | MVP - v1.0.0 |
| Verify Order | F3-03 | `/orders/{id}/verify` (no stock lock) | #9 | MVP - v1.0.0 |
| Dispense to Patient | F3-04 | `/orders/{id}/dispense` (allocates and deducts) | #9 | MVP - v1.0.0 |
| Authenticate 2nd Signatory | F3-M1 | `POST /controlled/sign-offs` | #10 | MVP - v1.0.0 |
| Hand Over to Patient | F3-05 | `/orders/{id}/hand-over` | #9 | MVP - v1.0.0 |
| Approve Write-off | F4-M1 | `/write-offs/{id}/decision` | #12 | MVP - v1.1.0 |
| Block Batch Globally | F5-M1 | `POST /recalls` | #12 | MVP - v1.1.0 |

### Ward indent contract (issue #7)

There is no `/allocate` action.

| Call | What it does | Locks | Stock change |
|---|---|---|---|
| `POST /indents/{id}/review` | Stores approve, partially approve or return, with a reason per reduced line | None on stock | None |
| `GET /indents/{id}/pick-list` | Returns the suggested FEFO batches, bins and quantities | None | None |
| `POST /indents/{id}/issue` | Re-checks the scanned batches, allocates by FEFO and posts the movement, in one transaction | `SELECT ... FOR UPDATE` on stock balances | Available to In Transit |

- The pick list can be out of date when the user presses `Confirm & Issue to Ward`. If stock has gone, `/issue` posts nothing and returns 409, and the page shows F2-S4.
- A batch outside FEFO order needs an override reason in the `/issue` request.

### Shared return screens

`F2-D3` Inspect return and `F2-M1` Reject return serve both Ward Returns (Flow 2) and Patient Returns (Flow 3). Build each once and pass `return_type: ward | patient`.

| | `ward` | `patient` |
|---|---|---|
| Created in | F2-05 | F3-D4 |
| Batch check | Issued to this ward | Dispensed to this patient |
| If accepted | Restock, credit the ward at the original issue value | Restock, credit the patient at the billed rate |
| If rejected | Move to Quarantine, no credit | Move to Quarantine, no credit, unless the pharmacy caused the error |
| Decision | D2.5 | D3.7 |
| Issue | #8 | #10 |

The drawings show the ward version. For `patient`, change the labels "Credit to ward" and "not issued to this ward".

## 8. Blocked states

| State | Message | Rule | Release Scope |
|---|---|---|---|
| F1-S2 | You raised this PR, so you cannot approve it. | D1.3 | MVP - v1.0.0 |
| F1-S3 | Only 10,000 are open on this PO. Refuse the extra 500 at the dock. | §5.6 rule 6 | MVP - v1.0.0 |
| F1-S4 | Insulin is a cold item. If the cold chain is broken or has no reading, you must reject it. | §5.6 rule 8 | MVP - v1.0.0 |
| F1-S5 | Too short: at least 75% of shelf life or 12 months is needed. | §5.6 rule 7 | MVP - v1.0.0 |
| F1-S6 | Already used for this vendor on GRN 000298 this year. | §5.6 rule 11 | MVP - v1.0.0 |
| F2-S2 | This batch is under recall. Other batches can still be requested. | §6.3, step 2.2 | MVP - v1.1.0 |
| F2-S3 | This batch was never issued to ICU 2. Check the label. | §6.5 rule 6 | MVP - v1.0.0 |
| F2-S4 | Only 4 left. Another pharmacist just issued the rest. | D2.2 | MVP - v1.0.0 |
| F3-S2 | Expired on 11 Feb 2027. Do not dispense it. | §7.5 rule 5 | MVP - v1.0.0 |
| F3-S3 | Recalled. Do not dispense it. Put the pack in quarantine. | §7.5 rule 5 | MVP - v1.1.0 |
| F3-S4 | QC has not released this batch yet. | §5.6 rule 9 | MVP - v1.0.0 |
| F3-S5 | The bill of ₹86.00 is not paid. Send the patient to the billing desk. | §7.5 rule 6 | MVP - v1.0.0 |
| F3-S6 | You already signed. Ask a different authorised person. | D3.4 | MVP - v1.0.0 |
| F4-S2 | You raised this write-off, so you cannot approve it. | §8.4 rule 3 | MVP - v1.1.0 |
| F5-S2 | You cannot close this recall. 1 patient has no contact result. | §9.5 rules 3, 4 | MVP - v1.1.0 |

Other states, all `MVP - v1.0.0`:
- F2-S5 Partly approved: a lower amount needs a reason, and the main button becomes Partially Approve
- F2-S6 Awaiting stock: approved with zero pharmacy stock, so there is nothing to pick yet

Empty states: C-02, F1-S1, F2-S1, F3-S1 and F4-S1 are `MVP - v1.0.0`. F5-S1 is `MVP - v1.1.0`.

## 9. shadcn/ui component mapping

| Wireframe part | shadcn/ui | Notes |
|---|---|---|
| Right-side drawer | Sheet, `side="right"` | Sticky header and footer, Scroll Area inside |
| Guided friction modal | Alert Dialog | F2-M1, F3-M1, F4-M1, F4-M2, F5-M1, F5-M2 |
| Sign-in, 6-digit code | Card, Input OTP | |
| Expiry bands, status, STAT | Badge with custom variants | `amber90`, `amber60`, `red30`, `expired`, `stat`, `overdue`, `neutral` |
| Tier 1 and 2 banners | Alert, full width | One `<AlertBanner tier>`. Tier 1 is for an active recall only. Renders nothing by default |
| Inline warning, blocked reason | Alert, or a Field error for form fields | |
| Queue tabs and tables | Tabs and Data Table (TanStack Table) | |
| Action cards | Card and Badge | The whole card is a link |
| Left navigation | Sidebar | Items come from the role config |
| Top-right menus | Dropdown Menu, Avatar, Tooltip | |
| Breadcrumb | Breadcrumb | |
| Form fields and hints | Field, Input, Select, Textarea, Checkbox, Radio Group | Use the Field description for the hint |
| Item, patient, batch search | Combobox | |
| Dates | Date Picker | |
| Empty states | Empty | |
| Success message | Toast | |
| Status stepper | None: build `<StatusStepper>` | Used in Flows 1 to 5 |
| Sticky action bar | None: build `<StickyActionBar>` | |

The component list was checked against ui.shadcn.com/docs/components. It has no Stepper, and lists Toast and Field but not Sonner or Form.

## 10. Traceability

### 26 decision points

| ID | Decision | Where | Release Scope |
|---|---|---|---|
| D1.1 | Formulary item? | F1-D1 | MVP - v1.0.0 |
| D1.2 | Committee approves? | F1-D2 | MVP - v1.0.0 |
| D1.3 | HOD approves requisition? | F1-D2, F1-S2 | MVP - v1.0.0 |
| D1.4 | Rate contract exists? | F1-D3 | MVP - v1.0.0 |
| D1.5 | Finance approves PO? | F1-D4 | MVP - v1.0.0 |
| D1.6 | Vendor response | F1-D5 | MVP - v1.0.0 |
| D1.7 | GRN check | F1-D6, F1-S3, F1-S4 | MVP - v1.0.0 |
| D1.8 | QC passed? | F1-D8 | MVP - v1.0.0 |
| D1.9 | Retrospective approval? | F1-D11 | MVP - v1.0.0 |
| D2.1 | Indent review | F2-03, F2-S5 | MVP - v1.0.0 |
| D2.2 | Enough stock in pharmacy? | F2-06, F2-S4, F2-S6 | MVP - v1.0.0 |
| D2.3 | Ward receipt matches issue? | F2-04, F2-D2 | MVP - v1.0.0 |
| D2.4 | Unused or excess ward stock? | F2-04, F2-05 | MVP - v1.0.0 |
| D2.5 | Ward return safe? | F2-D3, F2-M1 | MVP - v1.0.0 |
| D3.1 | Verification outcome | F3-03 | MVP - v1.0.0 |
| D3.2 | Prescriber response | F3-D2 | MVP - v1.0.0 |
| D3.3 | In stock? | F3-D3 | MVP - v1.0.0 |
| D3.4 | Narcotic or Schedule X? | F3-M1, F3-S6 | MVP - v1.0.0 |
| D3.5 | IP or OP? (TPA part is Phase 2) | F3-05, F3-S5 | MVP - v1.0.0 |
| D3.6 | Unused medicine returned? | F3-D4 | MVP - v1.0.0 |
| D3.7 | Patient return safe? | F2-D3, F2-M1 | MVP - v1.0.0 |
| D4.1 | Within 90, 60 or 30 days? | F4-01 | MVP - v1.0.0 |
| D4.2 | Vendor accepts return? | F4-D1 | MVP - v1.1.0 |
| D4.3 | Used before expiry? | F4-01 | MVP - v1.1.0 |
| D4.4 | Write-off approved? | F4-02, F4-M1, F4-D3 | MVP - v1.1.0 |
| D5.1 | Already dispensed to patients? | F5-03 | MVP - v1.1.0 |

### 38 business rules

| Rule | What it says | Where | Release Scope |
|---|---|---|---|
| §5.6 rule 1 | No inactive or recalled items on a PR (recall check: v1.1.0) | F1-D1, F5-M1 | MVP - v1.0.0 |
| §5.6 rule 2 | Non-formulary needs the committee | F1-D2 | MVP - v1.0.0 |
| §5.6 rule 3 | No PO to held, blacklisted or expiring vendors | F1-D3 | MVP - v1.0.0 |
| §5.6 rule 4 | PO rate equals the contract rate | F1-D4 | MVP - v1.0.0 |
| §5.6 rule 5 | PO value picks the approver | F1-D4 | MVP - v1.0.0 |
| §5.6 rule 6 | No receipt above the open quantity | F1-S3 | MVP - v1.0.0 |
| §5.6 rule 7 | Short shelf life needs an exception | F1-S5 | MVP - v1.0.0 |
| §5.6 rule 8 | Cold items need a temperature record | F1-D6, F1-S4 | MVP - v1.0.0 |
| §5.6 rule 9 | QC Pending stock is locked | F1-D8, F3-S4 | MVP - v1.0.0 |
| §5.6 rule 10 | Invoice paid only after GRN and QC | Not drawn | Deferred - Phase 2 |
| §5.6 rule 11 | Duplicate invoice blocked | F1-S6 | MVP - v1.0.0 |
| §6.5 rule 1 | Ward list only, or a reason | F2-02 | MVP - v1.0.0 |
| §6.5 rule 2 | Separate controlled-drug indent, second signature | F2-02, F3-M1 | MVP - v1.0.0 |
| §6.5 rule 3 | FEFO, or an override reason | F2-06, F2-D1 | MVP - v1.0.0 |
| §6.5 rule 4 | In transit until the ward counts it | F2-04 | MVP - v1.0.0 |
| §6.5 rule 5 | Late receipt reminder and alert | C-01, F2-04 | MVP - v1.0.0 |
| §6.5 rule 6 | Only batches issued to that ward | F2-S3 | MVP - v1.0.0 |
| §6.5 rule 7 | Cold return without a record is rejected | F2-05, F2-M1 | MVP - v1.0.0 |
| §6.5 rule 8 | Credit at original issue value | F2-D3 | MVP - v1.0.0 |
| §7.5 rule 1 | No dispensing before verification | F3-01, F3-02 | MVP - v1.0.0 |
| §7.5 rule 2 | Major alert override needs a reason | F3-03 | MVP - v1.0.0 |
| §7.5 rule 3 | Two signatures for controlled drugs | F3-M1 | MVP - v1.0.0 |
| §7.5 rule 4 | FEFO when dispensing | F3-04, F2-D1 | MVP - v1.0.0 |
| §7.5 rule 5 | Unsafe batch cannot be scanned (recall check: v1.1.0) | F3-S2, F3-S3 | MVP - v1.0.0 |
| §7.5 rule 6 | OP pays before hand-over (insurance is Phase 2) | F3-S5 | MVP - v1.0.0 |
| §7.5 rule 7 | Return credit at billed rate | F3-D4 | MVP - v1.0.0 |
| §7.5 rule 8 | Consent for substitution | F3-D3 | MVP - v1.0.0 |
| §8.4 rule 1 | Expired batch moves only to quarantine | F4-01, F3-S2 | MVP - v1.0.0 |
| §8.4 rule 2 | GRN checks minimum shelf life | F1-S5 | MVP - v1.0.0 |
| §8.4 rule 3 | Raiser cannot approve a write-off | F4-S2 | MVP - v1.1.0 |
| §8.4 rule 4 | Disposal needs approval and a witness | F4-M2 | MVP - v1.1.0 |
| §8.4 rule 5 | No action in 7 days: escalate | F4-01 | MVP - v1.1.0 |
| §8.4 rule 6 | Unmatched credit notes after 60 days | F4-D1 | MVP - v1.1.0 |
| §9.5 rule 1 | Block at once; only the Chief Pharmacist lifts | F5-M1, F5-M2 | MVP - v1.1.0 |
| §9.5 rule 2 | Blocked batch refused on PR, PO and GRN | F5-M1 | MVP - v1.1.0 |
| §9.5 rule 3 | Every location counts, even zero | F5-02, F5-D2 | MVP - v1.1.0 |
| §9.5 rule 4 | Every class I and II patient has a result | F5-03, F5-S2 | MVP - v1.1.0 |
| §9.5 rule 5 | Recall credit tracked to receipt | F5-D4 | MVP - v1.1.0 |

## 11. Not designed

- All `Deferred - Phase 2` features in section 5, except invoice scanning, which has a drawing (F1-D7)
- Step 3.10, full dose recording: issue #9 keeps only a simple "given" action
- Imprest top-up, crash carts, stock-take, KPI dashboard: out of scope in issues #7 and #15
