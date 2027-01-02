# Decision register

Project decisions for the Hospital Pharmacy Management System and where each one stands.
The constitution (`.specify/memory/constitution.md`) refers to these decisions by ID.

The constitution itself is a **draft and is not ratified**. Its ratification will be recorded
here when the project owner approves it.

A decision marked **Pending** is not confirmed. No spec, plan or document may describe it as
confirmed until its status here changes.

| Status | Meaning |
| --- | --- |
| Approved | Decided by the project owner and in force |
| Pending verification | A fact that must be checked against the real environment |
| Pending confirmation | A choice that has not been made yet |
| Pending sign-off | Needs formal approval from a named owner |

## Summary

| ID | Decision | Status | Blocks |
| --- | --- | --- | --- |
| D-001 | Browser data access goes only through FastAPI | Approved | — |
| D-002 | Data region of Supabase and EC2 | **Pending verification** | Production go-live |
| D-003 | Frontend hosting | **Pending confirmation** | Production go-live, frontend deploy pipeline |
| D-004 | Compliance owner confirms applicable requirements | **Pending sign-off** | Production go-live |
| D-005 | FEFO tie-break order | Approved | — |
| D-006 | One hospital now, scoped by `hospital_id` | Approved | — |
| D-007 | Stock take is part of Foundation (001) | Approved | — |
| D-008 | Three repositories with matching feature branches | Approved | — |
| D-009 | Spec Kit set up again; constitution v1.3.0 retired | Approved | — |
| D-010 | Flow diagram is the only business-process reference | Approved; changed in part by D-020 | — |
| D-011 | Whether FEFO overrides are allowed | **Pending confirmation** | FEFO override feature |
| D-012 | Expiry-date boundary and any "do not dispense" window | **Pending confirmation** | Final rule at the expiry boundary (a temporary rule applies) |
| D-013 | Allocation splits across batches in FEFO order | Approved | — |
| D-014 | Separation-of-duties rules beyond "raiser ≠ approver" | **Pending confirmation** | Those SoD rules |
| D-015 | Backup and recovery targets | **Pending confirmation** | Production go-live |
| D-016 | Supabase configuration committed in the public frontend repo | **Pending confirmation** | Production go-live |
| D-017 | Opening stock enters through an opening-stock document | Approved | — |
| D-019 | Feature 001: Mock Auth & Frontend Foundation | Approved; cut down by D-029 | — |
| D-020 | Operations Manual v2.0 is the source for detailed rules | Approved | — |
| D-021 | Mock Phase ends with feature 002; mock login only in local and test | Approved | — |
| D-022 | Errors use RFC 9457 `application/problem+json` | Approved | — |
| D-023 | ADR 3: approver level on role assignments; `<=` value bands | Approved | — |
| D-024 | ADR 7: one derived `is_controlled` flag | Approved | — |
| D-025 | Feature 002: Master Data | Approved | — |
| D-026 | New Supabase project for feature 002 | Approved | — |
| D-027 | Exceptions in the plan of feature 002 | Approved | — |
| D-028 | Main buttons are blue | Approved | — |
| D-029 | Feature 001 is trimmed and held off `main` | Approved | — |

## D-001: Browser data access goes only through FastAPI

- **Status**: Approved
- **Decided by**: project owner, in review on 2026-10-21 (Gate A)
- **Decision**:
  - All browser reads and writes of application data go through the FastAPI backend.
  - The browser does not query Supabase tables, views, RPC functions or storage.
  - The browser may use the Supabase JS client for Supabase Auth only: sign-in, session refresh,
    sign-out and MFA. It sends the access token to FastAPI as a bearer token. FastAPI verifies the
    token and enforces role × location access.
- **Exceptions**: any future exception needs a constitution amendment with a written
  justification and a security and architecture review.
- **Impact on existing code**: `frontend/src/App.tsx` currently reads the `items` table directly
  through Supabase. This breaks D-001. Feature 001 must remove it. The code is not changed yet.

## D-002: Data region of Supabase and EC2

- **Status**: Pending verification
- **Owner**: to be assigned
- **Proposed target**: ap-south-1 (Mumbai), to keep patient data in India. This is a proposal,
  not a confirmed fact.
- **Evidence found so far (2026-10-21)**: none that shows the region.
  - `backend/.env` `SUPABASE_URL` contains only the project ID. Supabase URLs do not encode the
    region.
  - The EC2 host is stored as the GitHub secret `EC2_HOST`. The deploy workflow does not name a
    region.
  - There is no AWS CLI configuration on the development machine.
- **Rule until closed**: the region is deployment configuration. Code must not hard-code it.
- **How to close**:
  1. Supabase dashboard → Project Settings → General: record the region.
  2. AWS console → EC2 → the instance: record the region and Availability Zone.
  3. If either is not the approved region, record the migration plan here.
  4. Update this entry with the date, the regions, and who checked them.

## D-003: Frontend hosting

- **Status**: Pending confirmation
- **Owner**: to be assigned
- **Candidate**: Vercel. Not decided.
- **Evidence found so far (2026-10-21)**: the Vercel CLI is installed on the development
  machine, but `frontend/` is not linked to a Vercel project (no `.vercel/` folder, no
  `vercel.json`) and there is no frontend deploy workflow. This does not show where the frontend
  is or will be hosted.
- **Scope**: this decision is separate from the backend's Docker / GHCR / EC2 deployment.
- **Constraints on any host**: no privileged credentials in the frontend, and no patient data
  persisted outside the approved data region (D-002).
- **How to close**: choose the host and record it, its region, and the deployment method.

## D-004: Compliance owner confirms applicable requirements

- **Status**: Pending sign-off
- **Owner**: the hospital's designated compliance owner (person not yet named)
- **Context**: the constitution contains engineering controls that support compliance:
  auditability, batch traceability, NDPS / Schedule X controls, segregation of duties, and DPDP
  privacy. These are not verified legal or regulatory compliance.
- **To confirm**:
  - Which laws and rules apply: Drugs and Cosmetics Act 1940 and Rules, NDPS Act 1985, DPDP Act
    2023, GST.
  - NDPS / Schedule X: which movements beyond dispensing need a register entry or dual sign-off,
    the register's content and format, and reconciliation rules.
  - Retention periods for registers, the audit trail and patient data, and erasure rules.
- **How to close**: the compliance owner reviews the constitution and the specs and records
  sign-off here, with the date and any changes required.
- **Blocks**: production go-live.

## D-005: FEFO tie-break order

- **Status**: Approved
- **Decided by**: project owner, in review on 2026-10-21 (Gate A)
- **Decision**: allocation orders allocatable batches by:
  1. earliest expiry date first;
  2. if expiry dates match, earliest GRN posting date first;
  3. if both match, lowest batch record ID first.
- **Acceptance scenarios** (feature 001 must turn each into an automated test):
  1. Two batches with different expiry dates: the earlier expiry is proposed first.
  2. Two batches with the same expiry date and different GRN dates: the earlier GRN is
     proposed first.
  3. Two batches with the same expiry date and the same GRN date: the lower batch ID is
     proposed first.
  4. The same allocation request run twice on the same stock returns the same batch order.
- **Moved out**: the earlier scenario about overrides depends on D-011, which is pending.
- **Recorded in**: constitution Principle IV.

## D-006: One hospital now, scoped by `hospital_id`

- **Status**: Approved
- **Decided by**: project owner, 2026-10-21
- **Decision**: the system serves one hospital. Every business table carries `hospital_id`,
  every query and RLS policy filters by it, and configuration is scoped by it, so more hospitals
  can be added later without redesign.
- **Recorded in**: constitution, Regulatory & Domain Constraints and Technology Constraints →
  Tenant isolation.

## D-007: Stock take is part of Foundation (001)

- **Status**: Approved
- **Decided by**: project owner, 2026-10-21
- **Decision**: stock counts and approved variance adjustments are delivered in feature 001 at
  priority P3.
- **Note**: stock take is not shown in the flow diagram. It is in scope because of this
  decision, not because of the diagram.

## D-008: Three repositories with matching feature branches

- **Status**: Approved
- **Decided by**: project owner, 2026-10-21
- **Decision**:
  - Root specs repo: `.specify/`, `.claude/`, `specs/`, `docs/`.
  - PMS-backend (`backend/`) and PMS-frontend (`frontend/`) stay separate repositories.
  - Each feature uses the same branch name `NNN-short-name` in every repository it affects.
- **Note**: the installed Spec Kit does not create git branches (its git extension is not
  installed). Branches are created by hand.
- **Recorded in**: constitution, Technology Constraints.

## D-009: Spec Kit set up again; constitution v1.3.0 retired

- **Status**: Approved
- **Decided by**: project owner, 2026-10-21
- **Decision**: Spec Kit 1.1.1.dev0 was initialised from scratch. The new constitution draft
  starts at v1.0.0, using the retired v1.3.0 as its starting draft. v1.3.0 and the old spec 001
  remain available in git history (commit `9d28665`); they are not sources for requirements.

## D-010: Flow diagram is the only business-process reference

- **Status**: Approved
- **Decided by**: project owner, 2026-10-22
- **Decision**:
  - `docs/flows/Hospital_Pharmacy_System_Flow_v2.pdf` is the primary business-process
    reference. It stays at this path.
  - The earlier process manual is retired and is not a source for business rules.
  - No separate roadmap or workflow document is maintained. Spec Kit feature artifacts are the
    operational development artifacts, and features are developed one at a time.
  - Business rules the diagram does not show are recorded as gaps or clarification questions,
    never invented. Conflicts with approved engineering constraints block the affected
    requirement until resolved.
- **Recorded in**: constitution, Business-Process Reference.
- **Update, 2027-01-02**: D-020 replaces the second point and part of the first. The diagram still
  decides the process flow, and version 2.0 of the manual now supplies the detailed rules.

## D-011: Whether FEFO overrides are allowed

- **Status**: Pending confirmation
- **Owner**: to be assigned
- **Context**: the diagram says "earliest expiry first" and does not show any override. Until
  this is decided, the system offers no override.
- **To decide**: whether a user may pick a different batch; if so, who, and which reasons are
  allowed.

## D-012: Expiry-date boundary and any "do not dispense" window

- **Status**: Pending confirmation
- **Owner**: to be assigned
- **Context**: the diagram quarantines expired stock (`F4:"Expired: quarantine"`) and lists alert
  windows of 90, 60 and 30 days, but does not say whether a batch is usable on its expiry date or
  whether stock close to expiry may still be dispensed.
- **To decide**: is a batch allocatable on its expiry date; how month-only expiry dates are
  interpreted; whether there is a window before expiry in which stock must not be issued.
- **Temporary rule** (chosen by the project owner on 2026-10-22 while this stays pending): a
  batch is not allocatable on or after its expiry date. It is a configuration value, so the
  final decision needs no code change.

## D-013: Allocation splits across batches in FEFO order

- **Status**: Approved
- **Decided by**: project owner, 2026-10-22 (Feature 001 specification, Q3)
- **Context**: the diagram shows "Approved (full or partial)" for indents and the shortfall paths
  `F2:"Enough stock in pharmacy?"` and `F3:"In stock?"`, but not how a quantity is spread across
  batches.
- **Decision**: when the first FEFO batch cannot cover the requested quantity, allocation takes
  the remainder from the next batches in FEFO order. Any quantity still uncovered is reported to
  the calling feature as a shortfall. What the flow does with a shortfall follows the diagram.

## D-014: Separation-of-duties rules beyond "raiser ≠ approver"

- **Status**: Pending confirmation
- **Owner**: to be assigned
- **Context**: the constitution enforces "the user who raises a request must not approve it" and
  two different users for NDPS dual sign-off. The earlier draft also proposed that the users who
  create a PO, post its receipt and release its payment be three different users. That rule is
  not shown in the diagram.
- **To decide**: which additional separation rules apply.

## D-015: Backup and recovery targets

- **Status**: Pending confirmation
- **Owner**: to be assigned
- **Context**: the constitution requires backups and a tested restore before go-live but sets no
  recovery point or recovery time targets.
- **To decide**: the targets, and where restores are tested.

## D-016: Supabase configuration committed in the public frontend repo

- **Status**: Pending confirmation (security finding, 2026-10-22)
- **Owner**: to be assigned
- **Findings** (checked without displaying any secret value):
  - `frontend/.env` is tracked by git. It was committed in `6be71dc` ("Initial commit") and is on
    `origin/main` and `origin/speckit-configuration`.
  - The committed file contains `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. The key's role
    claim is `anon`, not `service_role`.
  - The PMS-frontend GitHub repository is publicly readable (the unauthenticated GitHub API
    returns HTTP 200).
  - The same anon key and project URL are in `backend/.env`, which is not tracked by git.
  - The working copy of `frontend/.env` has these two lines removed, but the change is not
    committed, and the values remain in history.
- **Risk**: the anon key is designed to be public, but with it anyone can call the Supabase API
  for this project. Any table without RLS, or with permissive policies, can be read or changed.
  The RLS state of the existing `items` table is not known.
- **Also noted**: the backend uses the anon key, not a service-role key. How the backend should
  access the database is decided in the Feature 001 plan (constitution, Tenant isolation).
- **Options to decide**: confirm RLS is enabled on every table now; stop tracking `.env` and add a
  `.env.example`; rotate the project's API keys; decide whether to rewrite git history.
- **Update, 2026-12-24** (project owner): approved to stop tracking `PMS-frontend/.env` and to
  ignore `.env` files there, keeping `.env.example`. This is task T014 of feature 001.
  - The values stay in the git history, so untracking does not remove the exposure.
  - Still open: confirm RLS on every table, rotate the keys, and decide whether to rewrite
    history.
- **Update, 2027-01-02** (project owner): the first migration of feature 002 enables Row Level Security on
  all 12 new tables, with no policy for `anon`. The design also removes every table right from `anon`,
  `authenticated` and `service_role`, because anyone who has the public key may be able to sign up and
  then act as `authenticated`.
  - Still open: the tables that earlier demo branches created in the existing Supabase project, rotating
    the keys, and the git history. Feature 002 uses a new Supabase project (D-026), so the
    exposed key cannot reach its data.
- `.env` files are not to be changed without approval.

## D-017: Opening stock enters through an opening-stock document

- **Status**: Approved
- **Decided by**: project owner, 2026-10-22 (Feature 001 specification, Q1)
- **Context**: the diagram's only route for stock to enter is Flow 1 (`F1:"Stock in central
  store"`). Stock the hospital already holds at go-live needs a way in.
- **Decision**: an authorised user posts a one-time opening-stock document per location (item,
  batch, expiry, quantity). It is approved by a different user and audited like any other
  posting.

## D-019: Feature 001: Mock Auth & Frontend Foundation

- **Status**: Approved
- **Decided by**: project owner, 2026-12-24
- **Context**: the project is being rebuilt from a clean start under constitution v2.0.0. The
  constitution requires each feature to trace to a flow of the diagram or to an approved decision.
  Sign-in, access control and the app layout are not shown in the diagram, but every flow needs
  them.
- **Decision**: feature 001 (`001-mock-auth-foundation`) delivers the shared foundation: mock
  sign-in with a user switcher, access control by permission code in the UI and the backend, the
  shared layout, and an in-memory mock identity layer.
- **Limits**:
  - It implements no node of the flow diagram. Its flow pages and action buttons are placeholders
    without business rules, and the diagram stays the only business-process source (D-010).
  - It is limited to the Mock Phase. The mock sign-in is never available in a shared or production
    environment.
- **Recorded in**: `specs/001-mock-auth-foundation/spec.md`, Flow and Decision Traceability.
- **Note on numbering**: D-018 is not reused. It was the demo-scope decision on the earlier
  branches `002-flow-pages` to `004-presentation-ready`, which are not part of this rebuild.

## D-020: Operations Manual v2.0 is the source for detailed rules

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Context**: D-010 retired the earlier process manual. The diagram shows steps and decisions but
  not fields, limits or roles, so feature 002 could not be specified from it alone.
- **Decision**:
  - The Process & Operations Manual v2.0 (PMS-OPS-MAN-002), built on the flow diagram, supplies the
    detailed rules: fields, limits, roles, validations and records. Specs cite it as `§<number>`.
  - The flow diagram still decides which steps, decisions and outcomes exist, and their order.
  - If the two disagree, the affected requirement is blocked until the project owner decides.
  - A rule in the manual does not close a pending decision. D-004, D-011, D-012 and D-014 stay open.
- **Storage**: the manual is an internal controlled copy and this repository is public, so the
  manual is not committed here.
- **Recorded in**: constitution v3.0.0, Business-Process Reference.

## D-021: Mock Phase ends with feature 002; mock login only in local and test

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Context**: constitution v2.0.0 kept all data in memory and put Supabase on hold. Master data
  must be stored, and access by role and location needs real identities.
- **Decision**:
  - Stored data, versioned migrations, database transactions, Row Level Security and Supabase Auth
    apply again from feature 002.
  - The mock login from feature 001 stays as a development aid in the `local` and `test`
    environments. The backend refuses to start with it anywhere else.
- **Migration**: feature 001 names its environments `development`, `test` and `production`. Feature
  002 renames `development` to `local`, and its plan schedules that change. Feature 002 also adds the
  mock identities, for `local` and `test` only (D-029).
- **Still open**: D-002 and D-016 must be settled before production. Row Level Security on the
  existing Supabase tables must be checked before 002 stores data in that project (D-016).
- **Recorded in**: constitution v3.0.0, Principle XIX and Technology Constraints → Mock login.

## D-022: Errors use RFC 9457 `application/problem+json`

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Decision**: every error response uses RFC 9457 problem details, with the extension members
  `code` and `request_id`, and `errors` for a list of field or row errors. It replaces the
  `{"error": {...}}` envelope.
- **Migration**: the existing backend, the frontend client and the contract of feature 001 use the
  old envelope. No version has been released to outside users, so the format changes within
  `/api/v1`. The plan of feature 002 schedules the change in all three repositories together.
- **Recorded in**: constitution v3.0.0, Principle XII.

## D-023: ADR 3: approver level on role assignments; `<=` value bands

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Context**: the approval matrix (§4.7) names a Finance manager, a Head of Finance and a Medical
  Superintendent, but the role catalogue (§3.1) has only "Finance approver". Its bands also leave a
  gap between ₹1,00,000 and ₹1,00,001.
- **Decision**:
  - Each assignment of a role to a user at a location can carry an approver level.
  - A band applies when the amount is `<=` its upper limit and above the limit of the band before
    it. Amounts are exact decimals. For example, ₹1,00,000.50 falls in the Head of Finance band.
- **Recorded in**: constitution v3.0.0, Regulatory & Domain Constraints. Full record:
  [ADR 3](decisions/ADR-003-approver-level-and-value-bands.md).

## D-024: ADR 7: one derived `is_controlled` flag

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Context**: the diagram asks `F3:"Narcotic or Schedule X?"`, but Chapter 11 of the manual also
  covers psychotropic substances such as midazolam.
- **Decision**: an item is controlled when its schedule is narcotic, psychotropic or Schedule X. The
  flag is derived from the schedule and is never typed in. Schedule H1 is not controlled; it needs a
  register entry, which a later feature delivers.
- **Limits**: this settles which items are controlled. Which movements beyond dispensing need a
  register entry or two signatures stays with the compliance owner (D-004).
- **Recorded in**: constitution v3.0.0, Principle VI. Full record:
  [ADR 7](decisions/ADR-007-derived-controlled-flag.md).

## D-025: Feature 002: Master Data

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Context**: every flow reads items, vendors, rate contracts, locations, approval rules and user
  access, but the diagram does not show how they are maintained.
- **Decision**: feature 002 (`002-master-data`) delivers master data, access by role and location,
  approval rules, document numbering, the audit trail for master data, and item import.
  - The administrator adds and ends people's assignments on screen.
  - Approval rules are loaded from the defaults in §4.7 and can only be viewed.
- **Limits**: no batches or stock (003), no requisitions or purchase orders (004), no vendor bank
  details, no change-request workflow (§4.9), no reorder calculation, and no real patient or vendor
  data.
- **Recorded in**: `specs/002-master-data/spec.md`.

## D-026: New Supabase project for feature 002

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Decision**: feature 002 and later features use a new Supabase project, with public sign-up turned off. The
  earlier project, whose public key is in git history, is not used for them.
- **Rule**: the new project's keys and passwords stay out of every repository.
- **To record when it exists**: its region (D-002).
- **Still open in D-016**: what happens to the old project and its keys.

## D-027: Exceptions in the plan of feature 002

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Decision**: three exceptions, for feature 002:
  1. The branch names differ for each repository: `002-master-data-contract`, `002-master-data-api` and
     `002-master-data-web` (exception to D-008).
  2. Playwright starts with Flow 1, not with this feature.
  3. Supabase Auth keeps the sign-in log. `audit_logs` records changes to data.
- **Recorded in**: `specs/002-master-data/plan.md`, Complexity Tracking.

## D-028: Main buttons are blue

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Decision**: the primary colour is the blue of Wireframes v3 (`#1a5fd0`). It replaces the teal that feature 001
  set.

## D-029: Feature 001 is trimmed and held off `main`

- **Status**: Approved
- **Decided by**: project owner, 2027-01-02
- **Context**: feature 002 would have replaced much of feature 001 at once: the mock session, the mock permissions and
  the placeholder actions. Merging 001 alone would also have replaced the working demo on `main` with an empty shell.
- **Decision**:
  - Of the 51 tasks still open in feature 001, 37 are built in a trimmed form and 14 are closed. It delivers the shared
    frontend shell and no API.
  - The three placeholder actions (approve indent, dispense stock, manage users) are removed from the contract of
    feature 002, together with the six permission codes that only the placeholder pages and actions used.
  - Feature 002 is built on top of the branch `001-mock-auth-foundation`. Nothing from 001 or 002 is merged to `main` in
    the code repositories until 002 has working Supabase sign-in and master data.
  - The last version of the demo is marked with the tag `v0-legacy-demo` in both code repositories.
- **Recorded in**: `specs/001-mock-auth-foundation/spec.md` and `tasks.md`, and `specs/002-master-data/plan.md`, Delivery Gates.
