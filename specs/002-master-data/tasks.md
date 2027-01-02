---

description: "Task list for feature 002: Master Data Foundation"
---

# Tasks: Master Data Foundation

**Input**: Design documents from `/specs/002-master-data/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md),
[data-model.md](data-model.md), [contracts/](contracts/), [quickstart.md](quickstart.md)

**Tests**: Included. The constitution makes test-first mandatory (Principle IX), so each group writes its
tests before the implementation.

**Organization**: Three phases in the order the pull requests merge: contract, backend, frontend. Inside
Phases B and C, tasks are grouped by user story, in the spec's priority order.

| Phase | Repository | Branch | Merges |
| --- | --- | --- | --- |
| A Contract | `pharmacy_management_system` (root) | `002-master-data-contract` | First |
| B Backend | `PMS-backend` | `002-master-data-api` | Second, after the release check |
| C Frontend | `PMS-frontend` | `002-master-data-web` | Third, straight after B |

## Format: `[ID] [P?] [Story] [Tag] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: The user story in spec.md (US1–US7)
- **[CORE-REVIEW]**: Core logic. Stop after the task and show the code and its tests. The project owner reviews it
  line by line before the next task that uses it
- **[CUT-1-IF-LATE]**, **[CUT-2-IF-LATE]**: Screens to drop if time runs out, Cut-1 first. Server tasks are never cut
- **(Owner)**: Only the project owner can do it, or must approve it first
- All paths are relative to the root repository. `PMS-backend/` and `PMS-frontend/` are Git submodules with their
  own commits

## Definition of done (every task)

- **Backend task**: `pytest`, `ruff check .` and `ruff format --check .` pass in `PMS-backend/`.
- **Frontend task**: `npx tsc -b --noEmit`, `npm run lint` and `npm test` pass in `PMS-frontend/` (Principle XX).
- **Test-first task**: run the new test and see it fail for the expected reason. Tick it together with the task
  that turns it green, because a failing test also fails the gates above.
- **Nothing is pushed, merged or run against Supabase without the project owner's approval.**

---

## Phase A: Contract (`pharmacy_management_system`, branch `002-master-data-contract`)

**Purpose**: Get the agreed rules and the API contract onto `main`. CI for the backend reads the contract from the
root repository's `main`, so this merges first.

- [X] T001 Remove the temporary review comment (`<!-- Sync Impact Report … -->`) from the top of `.specify/memory/constitution.md`, and change nothing else in it
- [X] T002 [P] Validate `specs/002-master-data/contracts/openapi.yaml` with `openapi-spec-validator`, and check the rules the owner set
  - 32 operations; none is DELETE or PUT
  - PATCH exists for `/items/{item_id}`, `/vendors/{vendor_id}`, `/rate-contracts/{contract_id}`, `/locations/{location_id}`, `/locations/{location_id}/reorder-params` and `/role-assignments/{assignment_id}`
  - Every error response is `application/problem+json` with the schema `Problem`
- [X] T003 Commit the documents on `002-master-data-contract`: `.specify/memory/constitution.md`, `docs/decisions.md`, `docs/decisions/ADR-003-approver-level-and-value-bands.md`, `docs/decisions/ADR-007-derived-controlled-flag.md`, `docs/pms-ui-handoff.md` and `specs/002-master-data/`
  - Use two commits: the constitution and decisions, then the feature documents
  - Leave out the untracked files that do not belong to this feature: `.claude/skills/design-taste-frontend/`, `.claude/skills/taste-copywriting/`, `skills-lock.json` and `create-pms-issues.sh`
  - Check the staged list: it holds no `.env`, no key and no copy of the Operations Manual
- [ ] T004 (Owner) Push `002-master-data-contract`, open the pull request and merge it to `main` of the root repository. Confirm that `specs/002-master-data/contracts/openapi.yaml` is on `main`

**Checkpoint A**: The contract is on `main`. Phase B may start.

---

## Phase B: Backend (`PMS-backend`, branch `002-master-data-api`)

> ### ⛔ Prerequisite: feature 001
>
> **Start from feature 001's branch, not from `main`.** 001 is trimmed (decision D-029). In this repository it adds only
> CI and settings (T013, T016) and no API code. `main` keeps the legacy demo until the release check (T101), so
> nothing in this phase is merged when it is finished.

### B1: Setup

- [ ] T005 Check in `PMS-backend` that the local branch `001-mock-auth-foundation` contains `.github/workflows/ci.yml` and `APP_ENV` in `.env.example`. Stop and report if not
- [ ] T006 Build on 001: in `PMS-backend/`, run `git switch 002-master-data-api`, `git rebase 001-mock-auth-foundation`, then run the tests in `PMS-backend/tests/` to confirm a green start
- [ ] T007 [P] Add `tzdata` to `PMS-backend/requirements.txt` and `schemathesis` to `PMS-backend/requirements-dev.txt`, both with exact versions that work with `pytest==9.1.1`, and install them
- [ ] T008 [P] Remove the unused second migration route: `PMS-backend/scripts/migrate.py` and `PMS-backend/supabase/migrations/.gitkeep`. Correct the text about them in `PMS-backend/README.md`
- [ ] T009 Create `PMS-backend/tests/create_supabase_roles.py`: creates `anon`, `authenticated` and `service_role` (`bypassrls`) and Supabase's default grants (all rights on new tables and sequences in `public`), so that tests prove the migration takes those rights away
- [ ] T010 Create `PMS-backend/tests/conftest.py` with the database fixtures
  - Read `TEST_DATABASE_URL`. Without it, skip database tests with a clear reason, but fail when `CI` is set
  - Refuse any host other than `localhost`, `127.0.0.1` or the CI service `postgres`, so tests can never reach Supabase
  - Build one template database (T009, then `alembic upgrade head`) and copy it for each test that commits. Rows cannot be deleted, so clean-up by DELETE does not work
  - Seed two hospitals, so every test file can prove that hospital 1 cannot see hospital 2
- [ ] T011 Add a `postgres:17` service with a health check and `TEST_DATABASE_URL` to `PMS-backend/.github/workflows/ci.yml`. It has no Supabase secret

### B2: Foundation (blocks every story)

**Database**

- [ ] T012 [P] Write `PMS-backend/tests/db/test_security.py`
  - `test_rls_enabled_on_every_table`: every table in `public`, including `alembic_version`
  - `test_public_roles_have_no_rights`: SELECT, INSERT, UPDATE, DELETE and TRUNCATE fail with "permission denied" for `anon`, `authenticated` and `service_role` on all 12 tables, and no policy names those roles
  - `test_other_hospital_is_invisible`: `pms_api` cannot read, insert, change or move a row of another hospital
  - An unknown, empty or inactive subject sees no rows
- [ ] T013 [P] [CORE-REVIEW] Write `PMS-backend/tests/db/test_audit_immutable.py`: `test_audit_rejects_update_delete_truncate`, run as `pms_api` and again as the table owner. Check the error text, not only that an error occurs
- [ ] T014 [P] Write `PMS-backend/tests/db/test_constraints.py`
  - `is_controlled` is true for `narcotic`, `psychotropic` and `x`, false for `otc`, `h` and `h1`, and cannot be written
  - GSTIN and PAN cannot be changed; a duplicate GSTIN is refused even when the first vendor is deactivated
  - The same PAN is accepted after the first vendor is deactivated, and refused when that vendor is blacklisted
  - DELETE and TRUNCATE are refused on all 12 tables; a link to another hospital's record is refused
  - Item code 123456 becomes `ITM-123456`, not `ITM-12345`
- [ ] T015 Declare the 12 tables in `PMS-backend/app/models.py`, with exactly the columns, types and rules of data-model.md. Each has `hospital_id integer not null`, and links include it
  - `items`: `category` "`medicine`, `iv_fluid`, `surgical_consumable`, `implant`, `reagent`, `nutrition`"; `formulary_status` "`formulary`, `restricted_formulary`, `non_formulary`"; `schedule` "`otc`, `h`, `h1`, `x`, `narcotic`, `psychotropic`"; `storage_condition` "`room_temp`, `cold_2_8`, `frozen`, `protect_light`"; `hsn_code` "4, 6 or 8 digits"; `gst_rate` numeric(5,2) "0 to 100"; `vendor_return_window_days` "Above 0. Required when returnable"; `is_controlled` and `identity_key` are generated columns
  - `formulary_alternatives`: "Unique pair, and an item cannot be its own alternative"
  - `vendors`: `gstin` "Unique in the hospital, including deactivated vendors"; `pan` "Equal to characters 3 to 12 of the GSTIN"; `status` "`active`, `on_hold`, `blacklisted`"; the partial index `vendors_pan_in_use`, `where is_active or status = 'blacklisted'`
  - `vendor_items`: "Unique pair"
  - `rate_contracts`: `base_rate` numeric(14,4) "Above 0, per pack"; `valid_from`, `valid_to` "`valid_to` is not before `valid_from`"; `min_order_packs`, `max_order_packs` "Above 0. The maximum is not below the minimum"; `lead_time_days` "0 or more"; `contract_number` "Unique for the vendor. Fixed"
  - `locations`: `type` "`central_store`, `pharmacy`, `ward`, `ot`, `icu`, `quarantine`. Fixed"; `parent_id` "Empty only for `central_store`"; `storage_zones` "`room_temp`, `cold_chain`, `controlled_cabinet`"
  - `reorder_params`: "`override_value`, `override_reason`, `override_until`: all three are set, or none is"
  - `approval_rules`: `up_to_amount` "empty means no limit"
  - `app_users`: `auth_subject` is unique
  - `role_assignments`: "All locations is required for `pms_admin` and `auditor`", and allowed only for the five other roles listed in data-model.md; "One open assignment for the same person, role and location"
  - `doc_sequences`: `prefix` "2 to 5 capitals"; `last_number` "1 to 999999"; "Unique for prefix, location and year"
  - `audit_logs`: `action` "`create`, `change`, `deactivate`, `reactivate`, `end`, `refused`"
- [ ] T016 [CORE-REVIEW] Create `PMS-backend/alembic/versions/0001_master_data.py`. Makes T012, T013 and T014 pass
  - First stop with a clear message if any of the 12 tables exists. Never drop or change an existing table
  - Create the role `pms_api` (`nologin nobypassrls`), `grant pms_api to current_user`, and the schema `pms_private`
  - Create the 12 tables, then copy the security block from plan.md ("Database security") without changes: 12 × `ENABLE ROW LEVEL SECURITY`, all rights removed from `anon`, `authenticated` and `service_role`, policies for `pms_api` only, and the triggers that keep `audit_logs` unchangeable and document numbers rising
  - Protect `alembic_version` in the same way. Do not use `FORCE ROW LEVEL SECURITY`
  - `downgrade()` refuses to run unless `APP_ENV` is `local` or `test`

**Core**

- [ ] T017 [P] Write `PMS-backend/tests/unit/test_config.py` and `PMS-backend/tests/unit/test_clock.py`
  - `test_startup_refuses_mock`: `MOCK_AUTH_ENABLED=true` with `APP_ENV` `staging`, `production` or not set stops the start-up with a message that says why
  - Today and the financial year in Asia/Kolkata, at 23:59 on 31 March and 00:00 on 1 April 2027
- [ ] T018 Update `PMS-backend/app/core/config.py`, `PMS-backend/.env.example` and create `PMS-backend/app/core/clock.py`. Makes T017 pass
  - `app_env`: `local`, `test`, `staging` or `production`, and `production` when not set. It replaces `development`
  - In `PMS-backend/docker-compose.prod.yml`, change `APP_ENV` from `production` to `staging`, with the comment that feature 010 sets it back when the go-live gate closes
  - `mock_auth_enabled` is false when not set; `hospital_timezone` is `Asia/Kolkata`. Remove `demo_mode` and the old text about decision D-018
- [ ] T019 [P] Write `PMS-backend/tests/api/test_problem_format.py`: `test_problem_format_everywhere` checks 401, 403, 404, 405, 409, 422, 500 and 503. Each has `Content-Type: application/problem+json`, the eight members of `Problem`, and `errors` entries of `{ row, field, reason }`. Update the old envelope test in `PMS-backend/tests/test_health.py`
- [ ] T020 Change `PMS-backend/app/core/errors.py` and the handlers in `PMS-backend/app/main.py` to RFC 9457, with `type` as `urn:pms:problem:<code in kebab case>`. Makes T019 pass
- [ ] T021 Change `user_transaction` in `PMS-backend/app/core/db.py` to `SET LOCAL ROLE pms_api` and `app.auth_subject`, in place of `authenticated` and the JWT claims
- [ ] T022 [P] Write `PMS-backend/tests/db/test_audit.py`: `test_every_change_is_recorded` (one entry for each changed field, one entry with the whole record for a creation, nothing when nothing changed), and a failed history write also undoes the change
- [ ] T023 Create `PMS-backend/app/domain/audit.py` and `PMS-backend/app/repositories/audit.py`: compare old and new values, and write person, role, location, device, request ID, field, old value, new value and reason in the same transaction. Makes T022 pass
- [ ] T024 [P] [CORE-REVIEW] Write `PMS-backend/tests/unit/test_access.py`
  - `require(role, location)`: right role at the location passes; right role elsewhere, wrong role, ended and not yet started assignments are refused; an all-locations assignment passes everywhere
  - Two assignments are checked one by one: a pharmacist at OP who is a nurse at ICU does not become a pharmacist at ICU
  - `assert_different_actor()` (`test_different_actor`): different people pass; the same person is refused even with two roles
- [ ] T025 [CORE-REVIEW] Create `PMS-backend/app/domain/access.py`. Makes T024 pass
  - `ACCESS: dict[PermissionCode, frozenset[Role]]`, written from the Access Table in spec.md. `dashboard.view` goes to every role. Later features add their own codes
  - `require(role, location)` takes a set of roles from `ACCESS` and a location id or `ANYWHERE`. It refuses with 403 `FORBIDDEN`, whether or not the location exists
  - `assert_different_actor(first_user_id, second_user_id)` compares people, never roles, and records a `refused` entry through T023, in its own transaction so that the refusal is kept
- [ ] T026 [P] Write `PMS-backend/tests/api/test_sign_in.py`: no token, an expired token, a wrong signature, a token without `role = authenticated` and the public `anon` key itself all give 401. An unregistered or inactive person gets 403 `NOT_REGISTERED`. The mock header is ignored when mock login is off. Test through a route that the test itself adds, because `GET /me` comes in US1
- [ ] T027 Create `PMS-backend/app/repositories/people.py`, and change `current_user` in `PMS-backend/app/core/auth.py` to take the subject from the Supabase JWT, or from `X-Mock-User-Id` when mock login is on, and to read the person and their active assignments from the database on every request. Makes T026 pass
  - Create `PMS-backend/app/mock/seed.py` with identities only (`user-asha`, `user-ravi`, `user-meena`, `user-karthik`, `user-priya`, `user-suresh`, `user-anita`, `user-farid`, `user-guest`), and `PMS-backend/app/api/v1/mock_routes.py` with `GET /mock/users` (`id`, `display_name`, `roles`), which gives 404 when mock login is off
  - Add `X-Mock-User-Id` to the CORS headers in `PMS-backend/app/main.py`, only when mock login is on
- [ ] T028 Create `PMS-backend/tests/test_contract.py`, which compares the app with `specs/002-master-data/contracts/openapi.yaml`, adding the server's `/api/v1` prefix to each path
  - Keep a list `NOT_BUILT_YET` of operation ids. An operation on the list must not exist in the app, and every other one must match the contract. Each story removes its own, and the list must be empty at T060
- [ ] T029 Write `PMS-backend/tests/api/test_tenant_isolation.py`: `test_other_hospital_on_every_endpoint`. It builds its list from the contract, so a new operation cannot be forgotten
  - An administrator of hospital 2 calls every operation with ids of hospital 1. A single record gives 403 or 404, a list holds only hospital 2, and no write changes hospital 1
  - Skip only the operations in `NOT_BUILT_YET`, and `/health` and `/mock/users`, which hold no hospital data
- [ ] T030 Create `PMS-backend/scripts/setup_master_data.py`: safe to run twice. It needs `--hospital-id`, uses the domain functions, and writes history with the name `setup` (plan.md, "Setup scripts")
  - Create the functions it needs, for creating only: `PMS-backend/app/domain/locations.py`, `PMS-backend/app/domain/assignments.py` and `PMS-backend/app/domain/approvals.py`, and the files with the same names in `PMS-backend/app/repositories/`. US1, US4 and US6 add the rest
  - Write `PMS-backend/tests/db/test_setup_script.py` first: two runs give the same records, each record has a history entry, and another hospital stays empty
  - Always: the 10 rows of the Approval Rules table in spec.md
  - `--admin-subject <id> --admin-name <name>`: registers the first `pms_admin`
  - `--demo`, refused unless `APP_ENV` is `local` or `test`: locations CS, MP, OP, W3, ICU and OT, each with its quarantine, and people with these roles: Asha `pms_admin`; Ravi `chief_pharmacist` at CS and MP; Meena `pharmacist` at OP only; Karthik `store_keeper` at CS; Priya `nursing_in_charge` at W3 and ICU; Dr. Suresh `hod` at W3; Anita `purchase_officer` and Farid `auditor`, both for all locations; and Guest with no assignment

**Checkpoint B2**: The migration, sign-in, access checks, history and error format work. Stories can start.

### B3: User Story 1 - Sign in and act only where assigned (Priority: P1) 🎯 MVP

**Goal**: The server knows who is acting and where, and refuses everything else.

**Independent Test**: Call the same records as Meena (OP only), Asha and Guest, and compare with the Access Table.

- [ ] T031 [P] [US1] Write `PMS-backend/tests/api/test_access.py`
  - `test_wrong_location_returns_403`: Meena reads the ICU's location and its reorder values: 403, and the body holds no ICU data. The same calls for OP give 200. T043 adds the attempt to change a value
  - `test_access_table`: one case for each role and each permission in the Access Table. Later stories add their operations
  - An assignment that ends is refused on the next request, with the same token
- [ ] T032 [P] [US1] Write `PMS-backend/tests/api/test_me.py`: identity, assignments, approver levels, locations and permissions for each demo person; empty lists for Guest
- [ ] T033 [US1] Create `PMS-backend/app/api/v1/access_routes.py` and `PMS-backend/app/api/v1/access_schemas.py` with `GET /me`. Makes T032 pass
- [ ] T034 [US1] Add reading to `PMS-backend/app/repositories/locations.py` and `PMS-backend/app/domain/locations.py`, and create `PMS-backend/app/api/v1/location_routes.py` with `GET /locations` (only permitted ones), `GET /locations/{location_id}` and `GET /locations/{location_id}/reorder-params`. Makes T031 pass

**Checkpoint**: Access by role and location works for reading.

### B4: User Story 2 - Find and maintain items (Priority: P1)

**Goal**: 10,000 items that can be searched, changed and deactivated, with a full history.

**Independent Test**: Seed 10,000 items, then search, filter, add, change and deactivate through the API, and read the
history.

- [ ] T035 [P] [US2] Write `PMS-backend/tests/api/test_items.py`
  - Filter by schedule, page 3, search by name and code, a page past the end, and the total
  - `test_picker_excludes_inactive`, searched by the exact name and the exact code
  - Duplicate item ignoring letter case and spaces: 409 `DUPLICATE_ITEM`
  - `test_stale_version_returns_409`; `item_code` or `is_controlled` in a request: 422; a number in place of a decimal string: 422
  - `test_controlled_flag` for all six schedules; alternatives only for a non-formulary item, and only active formulary ones are returned
- [ ] T036 [P] [US2] Write `PMS-backend/tests/api/test_audit_logs.py`: an item edit shows who, when, old and new value; only `pms_admin` and `auditor` may read it
- [ ] T037 [US2] Create `PMS-backend/app/domain/items.py`, `PMS-backend/app/repositories/items.py`, `PMS-backend/app/api/v1/item_routes.py` and `PMS-backend/app/api/v1/item_schemas.py`: list, create, picker, get and PATCH. Register `/items/picker` before `/items/{item_id}`. Makes T035 pass
- [ ] T038 [US2] Create `PMS-backend/app/api/v1/audit_routes.py` with `GET /audit-logs`. Makes T036 pass
- [ ] T039 [US2] Create `PMS-backend/scripts/seed_items.py`: 10,000 made-up items (`python -m scripts.seed_items 10000 --hospital-id 1`), created through the domain functions so that each has a history entry, with a fixed random seed, all six schedules, all statuses and at least 150 items in each schedule, so that page 3 exists for every filter. Refuse to run unless `APP_ENV` is `local`, `test` or `staging`
- [ ] T040 [US2] Write `PMS-backend/tests/db/test_item_list_speed.py`: with the 10,000-item seed, each search, filter and page answers in under 500 ms, which leaves time for the screen (SC-001)

**Checkpoint**: Items work through the API. With US1, this is the backend part of the MVP.

### B5: User Story 3 - Import items from a CSV file (Priority: P2)

**Goal**: Every row is created, or none is, and every problem is listed.

**Independent Test**: Send a good file, then a bad one, and compare the item count before and after.

- [ ] T041 [P] [US3] [CORE-REVIEW] Write `PMS-backend/tests/api/test_import.py`
  - `test_import_reports_each_bad_row`: 100 rows with errors in rows 14, 37 and 82 give 422 `IMPORT_FAILED` with exactly those rows, fields and reasons, and no item and no history entry is added
  - `test_import_all_or_nothing`: a failure in the database on the last row leaves no item behind
  - Two mistakes in one row give two entries; duplicates inside the file and with existing items are reported; the header is row 1
  - Empty file, missing column, unknown column and 10,001 rows: `IMPORT_FILE_INVALID`. Over 4 MB: 413. Not `text/csv`: 415
  - `test_import_10000_rows_in_time`: 10,000 good rows, with their history, finish in under 20 seconds (SC-009)
  - A quoted line break inside a field does not shift the row numbers that follow
- [ ] T042 [US3] [CORE-REVIEW] Create `PMS-backend/app/domain/item_import.py` and add `POST /items/import` to `PMS-backend/app/api/v1/item_routes.py`. Makes T041 pass
  - Read the raw body with Python's `csv` module. Check every row with the rules of `ItemCreate` before the first insert, then insert all items and their history in batches, in one transaction
  - Register `/items/import` before `/items/{item_id}`

**Checkpoint**: The import is all or nothing.

### B6: User Story 4 - Maintain locations, reorder values and people (Priority: P2)

**Goal**: Administrators keep the store tree, stock levels and access. Pharmacists set overrides at their own locations.

**Independent Test**: Through the API, build a small tree, set values for one ward, add and end an assignment, and check
that person's access before and after.

- [ ] T043 [P] [US4] Write `PMS-backend/tests/api/test_locations.py` and `PMS-backend/tests/api/test_reorder.py`
  - `test_location_hierarchy`: every allowed and refused parent in data-model.md; each store gets one quarantine, with the code `{code}-Q`
  - `test_deactivate_location`: refused while an active location is under it, and names it; its own quarantine goes with it
  - `test_reorder_values`: all changes or none. `test_override_expires`: applies on its last day and not on the next
  - Add to `test_wrong_location_returns_403` in `PMS-backend/tests/api/test_access.py`: Meena tries to change an ICU value: 403, and the value is unchanged
  - A pharmacist who sends any field other than `override` at their own location: 403, and nothing is changed
- [ ] T044 [P] [US4] Write `PMS-backend/tests/api/test_assignments.py`: `test_assignments` (add, change level, end now, duplicate, and which roles may cover all locations) and `test_last_admin_concurrent` (two administrators end each other at the same moment: one succeeds, one gets 409 `LAST_ADMIN`)
- [ ] T045 [US4] Add the remaining rules, create and PATCH to `PMS-backend/app/domain/locations.py`, `PMS-backend/app/repositories/locations.py` and `PMS-backend/app/api/v1/location_routes.py`. Allowed parents: `pharmacy` under `central_store`; `ward`, `ot`, `icu` under `pharmacy`. Code and type are "Fixed"
- [ ] T046 [US4] Create `PMS-backend/app/domain/reorder.py` and `PMS-backend/app/repositories/reorder.py`, and add PATCH `/locations/{location_id}/reorder-params`. With T045, makes T043 pass
- [ ] T047 [US4] Complete `PMS-backend/app/domain/assignments.py` and `PMS-backend/app/repositories/assignments.py`, and add `GET /users` and GET, POST and PATCH for `/role-assignments` to `PMS-backend/app/api/v1/access_routes.py`. Lock the open `pms_admin` rows before ending one. Makes T044 pass
- [ ] T048 [US4] Let `PMS-backend/scripts/setup_master_data.py` load locations, stock levels and assignments from CSV files (`--locations`, `--reorder`, `--people`). This is the fallback for Cut-2

**Checkpoint**: Access can be changed while the system runs, and the change applies at once.

### B7: User Story 5 - Maintain vendors (Priority: P2)

**Goal**: One safe record for each supplier.

**Independent Test**: Add a vendor, add it again, try to change its GSTIN, then deactivate it and create it again.

- [ ] T049 [P] [US5] Write `PMS-backend/tests/unit/test_tax_ids.py` and `PMS-backend/tests/api/test_vendors.py`
  - Check digit: `27AAPFU0939F1ZV` and `33AAACV1234A1Z6` are valid, and each with its last character changed is not. Small letters and spaces are put into the standard form
  - `test_gstin_read_only`: a different `gstin` or `pan` in PATCH gives 422 `READ_ONLY_FIELD` and changes nothing; the same value is accepted
  - Duplicate GSTIN or PAN: 409, and `detail` names the existing vendor
  - `test_recreate_vendor`: deactivate, then create with the same PAN and a new GSTIN: accepted. Refused when blacklisted. Reactivating the old one: 409 `DUPLICATE_PAN`
  - Two licences are both returned; approved items are added and removed without deleting a row
- [ ] T050 [US5] Create `PMS-backend/app/domain/tax_ids.py`: standard form, format and check digit of a GSTIN, and the PAN inside it
- [ ] T051 [US5] Create `PMS-backend/app/domain/vendors.py`, `PMS-backend/app/repositories/vendors.py`, `PMS-backend/app/api/v1/vendor_routes.py` and `PMS-backend/app/api/v1/vendor_schemas.py`. `drug_licences`: "1 to 10 of `{ number, expires_on }`". `contacts`: "1 to 10 of `{ name, phone, email }`". Makes T049 pass

**Checkpoint**: The approved GSTIN fallback works, and the blacklist cannot be avoided.

### B8: User Story 6 - Supply approval rules and document numbers (Priority: P2)

**Goal**: One answer to "who approves this?" and "what is the next number?".

**Independent Test**: Ask for approvers at each limit, and ask for many numbers at once.

- [ ] T052 [P] [US6] Write `PMS-backend/tests/api/test_approval_rules.py`: `test_approval_bands` (each limit in spec.md, and one paisa above it) and `test_no_approver_set` (emergency purchase of 25000.01). Only `pms_admin` and `auditor` may read the rules
- [ ] T053 [P] [US6] [CORE-REVIEW] Write `PMS-backend/tests/db/test_numbering.py`
  - `test_numbers_concurrent`: 1,000 numbers from 20 threads are all different (SC-006)
  - `test_number_not_reused_after_rollback`: the document's transaction fails, and the next number is still higher
  - `test_number_cannot_be_reset`: a lower or equal number, and a changed prefix, location or year, are refused for `pms_api` and for the table owner
  - `test_financial_year`: 31 March 2027 gives `2026-27`, and 1 April 2027 gives `2027-28` and `000001`
  - After 999999 the next request fails with a clear error. Calling it inside an open transaction raises an error
- [ ] T054 [US6] Complete `PMS-backend/app/domain/approvals.py` and `PMS-backend/app/repositories/approvals.py`, and create `PMS-backend/app/api/v1/approval_routes.py`: a band applies when `above_amount < amount <= up_to_amount`. Makes T052 pass
- [ ] T055 [US6] [CORE-REVIEW] Create `PMS-backend/app/domain/numbering.py` and `PMS-backend/app/repositories/numbering.py`: the `doc_sequences` generator. Makes T053 pass
  - `INSERT … ON CONFLICT DO UPDATE SET last_number = doc_sequences.last_number + 1 RETURNING last_number`, in its own short transaction that commits before the document's transaction starts
  - Format `{PREFIX}/{LOCATION_CODE}/{FY}/{RUNNING_6_DIGIT}`, for example `PO/CS/2026-27/000418`

**Checkpoint**: Feature 004 can use both.

### B9: User Story 7 - Maintain rate contracts (Priority: P3)

**Goal**: Valid contracts, cheapest first.

**Independent Test**: Enter two valid contracts and one expired contract for an item, and check the list and its order.

- [ ] T056 [P] [US7] [CORE-REVIEW] Write `PMS-backend/tests/unit/test_landed_cost.py` and `PMS-backend/tests/api/test_rate_contracts.py`
  - `test_landed_cost_order`: ₹55.00 with no discount against ₹60.00 with 10% discount, both 12% GST and packs of 100: the second comes first (0.6048 against 0.6160). Different pack sizes are compared for each issue unit
  - Two costs that are equal after rounding to 4 decimals but differ before it are ordered by the unrounded value. True ties: shorter lead time, then contract number
  - `test_contract_validity_dates`: yesterday, today as the first and the last day, tomorrow, inactive contract, deactivated vendor
  - `purchase_officer` can read and gets 403 on create and PATCH. An item that is not on the vendor's list is refused
- [ ] T057 [US7] [CORE-REVIEW] Create `PMS-backend/app/domain/rate_contracts.py` with the landed cost and the ranking: `base_rate × (1 − discount/100) × (1 + gst/100) ÷ units_per_pack`, calculated from `Decimal` with `Fraction`, never with a float, and rounded to 4 decimals only for display
- [ ] T058 [US7] Create `PMS-backend/app/repositories/rate_contracts.py`, `PMS-backend/app/api/v1/rate_contract_routes.py` and `PMS-backend/app/api/v1/rate_contract_schemas.py`, including `GET /items/{item_id}/valid-rate-contracts`. With T057, makes T056 pass
- [ ] T059 [US7] Let `PMS-backend/scripts/setup_master_data.py` load vendors and rate contracts from CSV files (`--vendors`, `--contracts`). This is the fallback for Cut-1

**Checkpoint**: Every server part of the feature works.

### B10: Backend gates and merge

- [ ] T060 Create `PMS-backend/tests/test_schemathesis.py`: call **all 32 operations** of the contract as Asha, on a test database
  - Fail if fewer than 32 operations ran or any was skipped. Register a `text/csv` serializer if Schemathesis has none
  - Check: no 5xx answer, and every status code, content type and body matches the contract
  - Confirm that `NOT_BUILT_YET` in `PMS-backend/tests/test_contract.py` is empty
- [ ] T061 [P] Write `PMS-backend/tests/api/test_no_delete.py`: `test_no_delete` checks that no route accepts DELETE, and that the database refuses it for all 12 tables
- [ ] T062 Create `PMS-backend/scripts/check_database.py`: a read-only check for any database, including Supabase. It prints the PostgreSQL version and fails if it is not 17, if a table in `public` lacks Row Level Security, if `anon`, `authenticated` or `service_role` has any right on the 12 tables, if a policy names them, or if a trigger on `audit_logs` or `doc_sequences` is missing or switched off
- [ ] T063 [P] Update `PMS-backend/README.md`: environments, the local database, migrations, the two scripts and the merge order
- [ ] T064 Run the backend gates in `PMS-backend/`: `pytest` with no database test skipped, `ruff check .`, `ruff format --check .`. Then run Scenarios 1 and 4 to 7 of `specs/002-master-data/quickstart.md` against the API
- [ ] T065 (Owner approves) Push `002-master-data-api` and open the pull request. CI (`PMS-backend/.github/workflows/ci.yml`) must be green, including the contract check against the root repository's `main`. **Do not merge**: the pull request stays open until T101
- [ ] T066 (Owner) Create the new Supabase project (decision D-026), and record its region under D-002 and D-026 in `docs/decisions.md`. No key or password goes into the file
  - PostgreSQL 17. Public sign-up is turned off: check that a sign-up attempt is refused
  - Put `SUPABASE_URL`, `DATABASE_URL` (session pooler, port 5432) and the JWT settings in the server's `.env` on EC2. Keep the old values until T102 works, because the legacy demo still uses them
- [ ] T067 **⛔ PRE-MERGE GATE** (Owner approves) Migrate the new Supabase database from the branch in `PMS-backend/`, **before the merge**, because a merge to `main` deploys to EC2 at once and does not run migrations
  1. Show the host name of `DATABASE_URL` and confirm with the owner that it is the new project, not the old one
  2. `alembic current` shows no revision, then `alembic upgrade head`
  3. `python -m scripts.check_database` passes
  4. With the project's public key, a request to Supabase's own API for `items` is refused
  5. `python -m scripts.setup_master_data --hospital-id 1 --admin-subject <id> --admin-name <name>` registers the first administrator, whose account the owner creates in Supabase
  6. Write the date, the revision and the results in the pull request. If a step fails, do not merge

**Checkpoint B**: The API is tested and its database is ready. The pull request stays open, and `main` still runs the legacy
demo.

---

## Phase C: Frontend (`PMS-frontend`, branch `002-master-data-web`)

> ### ⛔ Prerequisite: feature 001
>
> **Do not start this phase until feature 001's 37 trimmed tasks are finished** on the local branch
> `001-mock-auth-foundation`: layout shell, route guard, header, sidebar, sign-in screen and `PermissionGate`. Then
> build this branch on top of it (T069), and look at the installed shadcn/ui files before writing any import
> (T070).
>
> 001 already uses this contract's `GET /me` and error format. Building can start against a local backend once B3 is
> done. Merging waits for the release check (T101).

### C1: Setup and foundation (blocks every story)

- [ ] T068 Check in `PMS-frontend` that the local branch `001-mock-auth-foundation` contains `src/components/layout/AppLayout.tsx`, `src/components/auth/ProtectedRoute.tsx`, `src/components/auth/PermissionGate.tsx`, `src/pages/LoginPage.tsx` and `src/routes/routeConfig.ts`. Stop and report if any is missing
- [ ] T069 Build on 001: in `PMS-frontend/`, copy `.env` to a safe place outside the repository, run `git switch 002-master-data-web`, `git rebase 001-mock-auth-foundation` and `npm ci`, put `.env` back, then run all gates to confirm a green start
- [ ] T070 Inspect `PMS-frontend/src/components/ui/`: list the files and read their exports. Then add only what is missing of sheet, table, tabs, textarea, checkbox, popover, command, pagination and breadcrumb with `npx shadcn@latest add`
  - Match 001's `new-york` style and the single `radix-ui` package. Remove any `any`. Add no CSS file
  - The tool now imports `cn` from an npm package of the same name. Change that import to `@/lib/utils`, and remove the package
  - Correct the table in `specs/002-master-data/plan.md` (Gate A) if the real list differs
- [ ] T071 [P] Change the primary colour from teal to blue in `PMS-frontend/src/index.css` (decision D-028)
  - `--primary` and `--ring`: from `oklch(0.511 0.096 186.391)` to `oklch(0.514 0.187 260.272)`, with the comment `/* blue, #1a5fd0, Wireframes v3 */`
  - Search `PMS-frontend/src/` for `teal`, `0f766e` and `186.391`, and replace what is left. White text on this blue has a contrast of 5.85 to 1, above the 4.5 minimum
- [ ] T072 [P] Install `@supabase/supabase-js` in `PMS-frontend/package.json` for sign-in only (D-001), and add `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` without values to `PMS-frontend/.env.example`
- [ ] T073 [P] Create `PMS-frontend/src/types/masterData.ts` from the contract. 001 already has `auth.ts` and `api.ts`. Money, rates and quantities are `string`. Extend `PMS-frontend/tests/contractTypes.test.ts` with an example of each main type, checked with `satisfies`
- [ ] T074 [P] Update `PMS-frontend/tests/client.test.ts` and write `PMS-frontend/tests/proxy.test.ts`: import errors keep their `row`; a file body is sent as `text/csv`; the proxy's own errors use `application/problem+json`
- [ ] T075 Add file bodies to `PMS-frontend/src/api/client.ts`, and change `PMS-frontend/api/proxy.js` to the new error format. Makes T074 pass
- [ ] T076 [P] Write `PMS-frontend/tests/useListParams.test.tsx`: reads and writes `q`, filters, `page` and `open` in the address; a filter change removes `page`; defaults are left out; an unknown value is ignored and reported
- [ ] T077 Create `PMS-frontend/src/hooks/useListParams.ts`. Makes T076 pass
- [ ] T078 Create `PMS-frontend/src/components/forms/FormField.tsx`, `PMS-frontend/src/components/forms/FormErrors.tsx` and `PMS-frontend/src/components/forms/RecordSheet.tsx`, with a test in `PMS-frontend/tests/recordSheet.test.tsx`
  - `RecordSheet`: a right-side `Sheet` with fixed header and footer. 409 `STALE_RECORD` keeps what was typed and offers "Reload Record". 422 shows each reason beside its field and moves focus to the first one

**Checkpoint C1**: 001's screens work in blue.

### C2: User Story 1 - Sign in and act only where assigned (Priority: P1) 🎯 MVP

**Goal**: Real sign-in outside `local` and `test`, and screens that follow `GET /me`.

**Independent Test**: Sign in as Meena, Asha and Guest, and compare what each can open.

- [ ] T079 [P] [US1] Update `PMS-frontend/tests/login.test.tsx` and write `PMS-frontend/tests/useMe.test.tsx`
  - Real sign-in form: wrong password shows a message; success loads `/me`. In mock mode, the person picks from `GET /mock/users` in place of typing an id
  - `PermissionGate` with a location uses the permissions at that location, not the sum of all
  - A 401 signs out with "Your session ended". A person with no assignment sees the no-access screen
- [ ] T080 [US1] Create `PMS-frontend/src/auth/supabaseAuth.ts` (sign in, sign out, current token) and add the e-mail and password form to `PMS-frontend/src/pages/LoginPage.tsx` for builds without mock login. Never query a Supabase table
- [ ] T081 [US1] Create `PMS-frontend/src/hooks/useMe.ts` and use it in `PMS-frontend/src/components/layout/AppLayout.tsx`, `PMS-frontend/src/store/authStore.ts` and `PMS-frontend/src/components/auth/PermissionGate.tsx` so that permissions follow the location. Add the list of mock users to `PMS-frontend/src/pages/LoginPage.tsx`. Makes T079 pass
- [ ] T082 [US1] Run `npm run build` in `PMS-frontend/` and check that `PMS-frontend/dist/assets/` contains no `X-Mock-User-Id`

### C3: User Story 2 - Find and maintain items (Priority: P1)

**Goal**: The Items tab of C-05, with its drawer C-D1.

**Independent Test**: With 10,000 items, filter by schedule H, open page 3 and refresh. Then add, change and deactivate an
item.

- [ ] T083 [P] [US2] Write `PMS-frontend/tests/masterDataUrlState.test.tsx` and `PMS-frontend/tests/masterDataPage.test.tsx`
  - Schedule filter and page 3 are in the address, and a fresh mount from that address asks the server for the same page
  - A page past the end offers "Go to First Page". Only permitted tabs show. At most one main button
  - No button is called only Submit, Save, Confirm, Cancel or OK
- [ ] T084 [P] [US2] Write `PMS-frontend/tests/itemSheet.test.tsx`: required fields; "Controlled" follows the schedule and cannot be edited; server errors show beside their fields; "Deactivate Item"; read-only for people who can only view; the picker never shows an inactive item
- [ ] T085 [US2] Create `PMS-frontend/src/pages/MasterDataPage.tsx`, its routes in `PMS-frontend/src/routes/routeConfig.ts` and `PMS-frontend/src/routes/router.tsx`, and the settings gear link in `PMS-frontend/src/components/layout/Header.tsx`
- [ ] T086 [US2] Create `PMS-frontend/src/api/items.ts` and `PMS-frontend/src/components/master-data/ItemsTab.tsx`: search, Schedule and Status filters, pages of 50, and the columns Code, Generic name, Schedule, Formulary and Status, as in C-05. With T085, makes T083 pass
- [ ] T087 [US2] Create `PMS-frontend/src/components/master-data/ItemSheet.tsx` (C-D1) and `PMS-frontend/src/components/forms/ItemPicker.tsx`, with every field of the Item Fields table. Makes T084 pass

**Checkpoint**: The MVP works from end to end: sign in, then find and maintain items.

### C4: User Story 3 - Import items from a CSV file (Priority: P2)

**Goal**: Drawer C-D2.

**Independent Test**: Upload a file with 3 bad rows of 100, download the error list, correct the file and upload it again.

- [ ] T088 [P] [US3] Write `PMS-frontend/tests/importSheet.test.tsx`: "3 rows have errors, so nothing was imported", with row, field and reason; "Download Error List" holds the same rows, and a value that starts with `=`, `+`, `-` or `@` is made safe; "Upload Corrected File" sends the new file; success shows the number of items created
- [ ] T089 [US3] Create `PMS-frontend/src/components/master-data/ImportSheet.tsx` and `PMS-frontend/src/lib/csv.ts`. Makes T088 pass

### C5: User Story 5 - Maintain vendors (Priority: P2)

**Goal**: The Vendors tab and its drawer. It is not in the wireframes, and follows the item drawer.

**Independent Test**: Add a vendor, try a duplicate, then deactivate it and add it again with a corrected GSTIN.

- [ ] T090 [P] [US5] Write `PMS-frontend/tests/vendorSheet.test.tsx`: GSTIN and PAN can be typed only when adding; the help text "Typed wrongly? Deactivate this vendor and add it again."; a duplicate shows the existing vendor; several licences and contacts; approved items are added and removed
- [ ] T091 [US5] Create `PMS-frontend/src/api/vendors.ts`, `PMS-frontend/src/components/master-data/VendorsTab.tsx` and `PMS-frontend/src/components/master-data/VendorSheet.tsx`, with every field of the Vendor Fields table. Makes T090 pass

### C6: User Story 4 - Locations and people (Priority: P2) — Cut-2

**Goal**: The Locations & people tab and drawer C-D5.

**Independent Test**: Add a ward, set par and reorder levels, add a person, and check that person's access.

**If cut**: load locations, levels and access with the script from T048. Access changes on screen (D-025) are
postponed.

- [ ] T092 [P] [US4] [CUT-2-IF-LATE] Write `PMS-frontend/tests/locationSheet.test.tsx`: the tree shows each quarantine under its store; "Update Location" sends only changed values; a pharmacist sees only "Set Override", which needs a reason and an end date; "+ Add Person" and "End Access"; a refused deactivation names the active locations
- [ ] T093 [US4] [CUT-2-IF-LATE] Create `PMS-frontend/src/api/locations.ts`, `PMS-frontend/src/components/master-data/LocationTree.tsx` and `PMS-frontend/src/components/master-data/LocationsTab.tsx`
- [ ] T094 [US4] [CUT-2-IF-LATE] Create `PMS-frontend/src/components/master-data/LocationSheet.tsx` (C-D5). With T093, makes T092 pass

### C7: User Story 7 - Rate contracts (Priority: P3) — Cut-1

**Goal**: The Rate contracts tab and drawer C-D4.

**Independent Test**: Add two contracts for one item as Asha. Open them as the purchase officer, who can only view.

**If cut**: load contracts with the script from T059.

- [ ] T095 [P] [US7] [CUT-1-IF-LATE] Write `PMS-frontend/tests/rateContractSheet.test.tsx`: all fields; the landed cost comes from the server and is never calculated in the browser; the purchase officer sees no main button; an item that is not on the vendor's list shows what to do next
- [ ] T096 [US7] [CUT-1-IF-LATE] Create `PMS-frontend/src/api/rateContracts.ts`, `PMS-frontend/src/components/master-data/RateContractsTab.tsx` and `PMS-frontend/src/components/master-data/RateContractSheet.tsx` (C-D4). Makes T095 pass

### C8: Frontend gates, release check and merge

- [ ] T097 Record in `specs/002-master-data/plan.md` (Cut Order) what was cut, if anything. Remove the route and tab of a cut screen, so that nobody reaches an empty page
- [ ] T098 [P] Update `PMS-frontend/README.md`: real and mock sign-in, the new settings, and that Supabase is used for sign-in only
- [ ] T099 Run the frontend gates with the scripts in `PMS-frontend/package.json`: `npx tsc -b --noEmit` (0 errors), `npm run lint` (0 findings), `npm test` (all pass) and `npm run build`
- [ ] T100 Run Scenarios 1 to 4 of `specs/002-master-data/quickstart.md` in a browser with 10,000 items, and check SC-001 to SC-009. Time SC-001 (find an item in under 15 seconds, lists within 2 seconds) and SC-008 (add an item in under 3 minutes)
- [ ] T101 **⛔ RELEASE CHECK** (Owner) Run both 002 branches together against the new Supabase project, and record the result in `specs/002-master-data/plan.md` (Gate C). Until it passes, `main` keeps the legacy demo (D-029)
  - Real sign-in with an e-mail and password works, and a wrong password is refused
  - Items can be found, added, changed and deactivated by the administrator, and a second person sees only their own locations
  - T067, T099 and T100 are complete
- [ ] T102 (Owner) Merge the `PMS-backend` pull request, only when T067 and T101 are complete. This replaces the legacy demo API, so do T103 straight after it. Confirm that the merged `PMS-backend/docker-compose.prod.yml` says `staging`. Watch the deployment, then check that `GET /api/v1/health` shows the database as `ok`, and that `GET /api/v1/items` without sign-in gives 401 in the new error format
- [ ] T103 (Owner) Set `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` and `BACKEND_URL` for the live site, push `002-master-data-web`, and merge the pull request straight after T102, with green CI (`PMS-frontend/.github/workflows/ci.yml`)
- [ ] T104 (Owner approves) Commit the new versions of `PMS-backend` and `PMS-frontend` in the root repository, tick the finished tasks in `specs/002-master-data/tasks.md`, and mark the criteria in issue #3

**Checkpoint C**: All 8 acceptance criteria of issue #3 are met, except those whose screens were cut.

---

## Dependencies & Execution Order

### Phase dependencies

```text
Phase A ──► merge to root main
   │
   ▼
001 branch ──► Phase B ──► new Supabase project ──► migrate ──┐
   │                                                         ├──► release check ──► merge B ──► merge C
   └─────────► Phase C (build after B3) ──► gates ───────────┘
```

- **Phase A** needs nothing else, and can start today.
- **Phase B** needs Phase A merged, and starts from 001's branch.
- **Phase C** starts from 001's branch. It can be built after B3.
- **Neither B nor C merges before T101** (D-029).

### User story dependencies

| Story | Backend needs | Frontend needs |
| --- | --- | --- |
| US1 | B2 | C1 |
| US2 | B2, US1 | C1, US1 |
| US3 | US2 | US2 |
| US4 | US1. Items from US2 for reorder values | C1, US1, US2 (page and item picker) |
| US5 | US2, for approved items | US2 |
| US6 | B2. Locations from T030 | No screen |
| US7 | US2 and US5 | US2 and US5 |

### Within each group

- Tests come first and must fail, then the implementation.
- T012, T013 and T014 → T015 → T016. T021 → T023 → T025 → T027 → T028 → T029 and T030.
- T066 → T067 → T101 → T102 → T103. This order never changes.
- C6 comes before C7, because Cut-1 (C7) is the first to go.

### Parallel opportunities

- T001 with T002; T007 with T008.
- The test tasks T012, T013, T014, T017, T019, T026, T024 and T022.
- After US2: US3, US4, US5 and US6 on the backend. They share `app/main.py` and `test_contract.py` only.
- T071, T072, T073, T074 and T076.

---

## Coverage

Every task serves a requirement, a success criterion or a decision (Principle XIV).

### Requirements and success criteria

| Requirements | Tasks |
| --- | --- |
| FR-001, FR-006 | T026, T027, T032, T033, T079, T080, T081 |
| FR-002 to FR-005, FR-007, FR-008 | T024, T025, T031, T034, T044, T047 |
| FR-009 | T024, T025 |
| FR-010 | T017, T018, T082 |
| FR-011 to FR-015 | T014, T015, T016, T035, T037, T084, T087 |
| FR-016, FR-017 | T035, T037, T083, T086, T087 |
| FR-018 to FR-022 | T041, T042, T088, T089 |
| FR-023 to FR-028 | T014, T016, T049, T050, T051, T090, T091 |
| FR-029 to FR-033 | T056, T057, T058, T095, T096 |
| FR-034 to FR-038 | T034, T043, T045, T092, T093, T094 |
| FR-039 to FR-041 | T043, T046, T092, T094 |
| FR-042, FR-043 | T044, T047, T092, T094 |
| FR-044 to FR-048 | T030, T052, T054 |
| FR-049 to FR-051 | T016, T053, T055 |
| FR-052 to FR-055 | T013, T016, T022, T023, T036, T038 |
| FR-056 | T014, T016, T061 |
| FR-057 | T035, T037, T078 |
| FR-058 to FR-063 | T076, T077, T078, T083, T085, T086 |
| FR-064 | T019, T020, T074, T075, T060 |
| SC-001, SC-008 | T039, T040, T100 |
| SC-002 | T031, T043 |
| SC-003 | T013, T022 |
| SC-004, SC-005, SC-009 | T041, T088, T100 |
| SC-006 | T053 |
| SC-007 | T052 |

### Acceptance criteria of issue #3

| Criterion | Server | Screen |
| --- | --- | --- |
| Filtering 10,000 items by schedule and opening page 3 survives a refresh | T035, T037, T039 | T076, T077, T083, T086 |
| Inactive items are excluded from order and indent pickers | T035, T037 | T084, T087 |
| A CSV with 3 bad rows in 100 imports nothing and reports each bad row | T041, T042 | T088, T089 |
| A duplicate GSTIN is refused, and GSTIN is read-only after creation | T014, T049, T051 | T090, T091 |
| With two valid contracts for an item, the lowest landed cost is listed first | T056, T057, T058 | T095, T096 (Cut-1) |
| A pharmacist assigned only to the OP pharmacy gets 403 on ICU stock settings | T031, T034, T043, T046 | T092 (Cut-2) |
| An item edit records who, when, old value and new value, and that record cannot be altered | T013, T016, T022, T023, T036 | – |
| Records can be deactivated but not deleted | T014, T016, T061 | T087, T091 |

### Shared and delivery tasks

| Serves | Tasks |
| --- | --- |
| Approved documents first (D-020 to D-025) | T001, T002, T003, T004 |
| Feature 001 first, merge order (D-008, D-027, D-029) | T005, T006, T068, T069, T070, T065, T101, T102, T103, T104 |
| Row Level Security and the new database (D-016, D-026) | T009, T012, T016, T021, T062, T066, T067 |
| One hospital cannot reach another (D-006) | T010, T012, T029 |
| One contract, checked (Principles XII, XIX) | T028, T073, T060 |
| Tests and gates (Principles IX, XX) | T007, T011, T064, T099 |
| Browser uses Supabase for sign-in only (D-001) | T072, T080 |
| Blue main buttons (D-028) | T071 |
| One migration route (research R3) | T008 |
| Fallbacks and cuts (issue #3) | T048, T059, T097 |
| Current README files (constitution, workflow) | T063, T098 |

---

## Parallel Examples

```bash
# B2: foundation tests together
Task: "T012 Security tests in PMS-backend/tests/db/test_security.py"
Task: "T013 Audit immutability in PMS-backend/tests/db/test_audit_immutable.py"
Task: "T024 Access checks in PMS-backend/tests/unit/test_access.py"

# US1 and US2: backend tests together
Task: "T031 Access tests in PMS-backend/tests/api/test_access.py"
Task: "T032 GET /me tests in PMS-backend/tests/api/test_me.py"
Task: "T035 Item tests in PMS-backend/tests/api/test_items.py"
Task: "T036 History tests in PMS-backend/tests/api/test_audit_logs.py"

# US4, US5 and US6: tests together, once US2 is done
Task: "T044 Assignment tests in PMS-backend/tests/api/test_assignments.py"
Task: "T049 Vendor tests in PMS-backend/tests/api/test_vendors.py"
Task: "T053 Numbering tests in PMS-backend/tests/db/test_numbering.py"

# US2: frontend tests together
Task: "T083 Address state in PMS-frontend/tests/masterDataUrlState.test.tsx"
Task: "T084 Item drawer in PMS-frontend/tests/itemSheet.test.tsx"
```

US3, US5 and US7 have one frontend test task each, so nothing runs in parallel inside them.

---

## Core Review List

The owner reviews these line by line. Each test task comes with its code task.

| Topic | Tests | Code |
| --- | --- | --- |
| `audit_logs` cannot be altered | T013 | T016 |
| `require(role, location)` and `assert_different_actor()` | T024 | T025 |
| All-or-nothing CSV import | T041 | T042 |
| Document number generator | T053 | T055 |
| Landed cost ranking with `Decimal` | T056 | T057 |

---

## Implementation Strategy

### MVP first

1. Phase A merged, and feature 001 finished on its branch.
2. B1, B2, B3 and B4, then C1, C2 and C3.
3. **Stop and check**: sign in, find, change and deactivate an item, and read its history.

The MVP is User Stories 1 and 2. Story 1 alone shows nothing useful to a person.

### Incremental delivery

1. Backend: US3, US4, US5, US6, US7, then the gates in B10.
2. Frontend: US3, US5, then US4 (Cut-2), then US7 (Cut-1).
3. If late, drop C7 first, then C6. Their server parts and setup scripts stay.

---

## Notes

- Commit after each task or small group, inside the repository that changed, with the feature number and task IDs in
  the message (Principle XIV).
- These IDs belong to feature 002. Feature 001 has its own T001 to T067.
- Use made-up data only. No real patient or vendor data goes into any environment.
