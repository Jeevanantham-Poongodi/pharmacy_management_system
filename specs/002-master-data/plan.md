# Implementation Plan: Master Data Foundation

**Branch**: `002-master-data-contract` (root), `002-master-data-api` (`PMS-backend`),
`002-master-data-web` (`PMS-frontend`) | **Date**: 2027-01-02 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/002-master-data/spec.md`, and the project owner's planning
requirements of 2027-01-02

## Summary

Build the stored master data that every later flow reads: items, vendors, rate contracts, locations, reorder
values, approval rules, document numbers, and access by role and location. The backend gets 12 PostgreSQL
tables, one migration, a change history that cannot be altered, and 32 API operations defined in
[contracts/openapi.yaml](contracts/openapi.yaml). The frontend gets one Master data page with four tabs and
five drawers. Real sign-in through Supabase replaces mock login everywhere except `local` and `test`.

Three gates apply: 002 builds on feature 001's branch, a safe database project, and the order of merging. The old demo
stays on `main` until 002 has working sign-in and master data (D-029).

**Owner decisions built into this plan**

| Decision | Where |
| --- | --- |
| `pms_admin` changes rate contracts, `purchase_officer` views them | `contract.manage` and `contract.view` |
| The vendor form is a right-side `Sheet` | [contracts/ui-routes.md](contracts/ui-routes.md) |
| A mistyped GSTIN is never edited: deactivate and create again | FR-024, and the PAN rule in [data-model.md](data-model.md#vendors) |
| Emergency purchase above ₹25,000 returns `no_approver_set` | `GET /approval-rules/resolve` |
| PATCH for every record, no DELETE, one error format | [contracts/openapi.yaml](contracts/openapi.yaml) |
| Row Level Security on all 12 tables, with no `anon` policy | [Database security](#database-security) |
| 001 first; C-D4 is Cut-1 and C-D5 is Cut-2 | [Delivery gates](#delivery-gates), [Cut order](#cut-order) |
| A new Supabase project for 002, with public sign-up off (D-026) | [Gate B](#gate-b-a-safe-database-d-016) |
| The three exceptions in Complexity Tracking are approved (D-027) | [Complexity Tracking](#complexity-tracking) |
| Main buttons are blue, as in the wireframes (D-028) | [Gate A](#gate-a-feature-001-first) |
| 001 is trimmed and held off `main`; no placeholder actions (D-029) | [Gate A](#gate-a-feature-001-first), [Gate C](#gate-c-order-of-merging) |

## Technical Context

**Language/Version**: Python 3.12 (backend); TypeScript ~6.0 strict, React 19.2, Vite 8, Node 24 (frontend)

**Primary Dependencies**: FastAPI 0.142, Pydantic 2, psycopg 3, SQLAlchemy 2 and Alembic (migrations only),
PyJWT. New: `tzdata`. Frontend: React Router 7, Tailwind CSS 4, shadcn/ui, Zustand. Returns from before 001:
`@supabase/supabase-js`, for sign-in only

**Storage**: PostgreSQL on Supabase; PostgreSQL 17 in a container for `local`, `test` and CI

**Testing**: pytest with a real PostgreSQL, Schemathesis (new, development only), contract test; Vitest and
React Testing Library

**Target Platform**: Linux container for the API; current desktop browsers

**Project Type**: Web application in two Git submodules

**Performance Goals**: With 10,000 items, each search, filter or page change shows within 2 seconds (SC-001)

**Constraints**: No floats for money or quantities; no `any`; Tailwind and shadcn/ui only; every error is
`application/problem+json`; no DELETE; the browser reaches data only through FastAPI

**Scale/Scope**: 1 hospital, about 10,000 items, 12 tables, 17 roles, 15 permission codes, 32 operations

No item is marked NEEDS CLARIFICATION. The choices behind this section are in [research.md](research.md).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Checked against constitution v3.0.0, before Phase 0 and again after Phase 1: **PASS**, with the three
exceptions in Complexity Tracking, which the project owner approved on 2027-01-02 (D-027).

| Item | Status | How this feature complies |
| --- | --- | --- |
| I–IV Batch, ledger, quarantine, FEFO | N/A | No stock. Each store gets its quarantine location now, for 003 |
| V Segregation of duties | Pass | `assert_different_actor()` compares people and records a refusal. First used in 004 |
| VI NDPS | Pass | `is_controlled` is a generated column (ADR 7). No controlled-drug action here |
| VII Audit trail | Pass, one exception | Every change writes history in the same transaction; the table cannot be altered. Sign-in events: see Complexity Tracking |
| VIII Configuration | Pass | Value bands and shelf-life defaults are data. The time zone is a setting |
| IX Test-first | Pass | Tests first. A negative test for each MUST NOT. Database tests run on real PostgreSQL |
| X Patient data | N/A | None |
| XI Layering | Pass | Routes → `domain/` → `repositories/`. Database rules only back up domain rules |
| XII Contract-first | Pass | The contract is merged first. Problem format everywhere. `Idempotency-Key` is not needed: nothing here posts stock, approves or signs |
| XIII Transactions | Pass | Import, reorder changes and history commit together or not at all |
| XIV Traceability | Pass | Requirement map below |
| XV Strict TypeScript | Pass | Gate runs in every task |
| XVI State | Pass | Server data in `useApiQuery`; filters, page and open drawer in the address |
| XVII Tailwind and shadcn/ui | Pass | No other UI library |
| XVIII Central access control | Pass | One `ACCESS` table gives permissions to `GET /me`, the routes and the screens |
| XIX Contract-matched models | Pass | `test_contract.py` and `contractTypes.test.ts` |
| XX Verification gate | Pass | Part of every task |
| Exact decimals (D-023) | Pass | `Decimal`, `numeric`, JSON strings |
| Business-Process Reference | Pass | Implements no diagram node. Detailed rules cite the manual |
| Tenant isolation | Pass | `hospital_id` on every table, link and policy. A second hospital is tested in the database and on every endpoint |
| Row Level Security | Pass | All 12 tables, and Alembic's own table. CI fails if a table in `public` lacks it |
| Mock login (D-021) | Pass | Off by default. The API refuses to start with it outside `local` and `test` |
| Secrets, D-016 | Gate B | Nothing is stored in Supabase before Gate B |
| Feature branches (D-008) | Exception | See Complexity Tracking |
| Playwright | Exception | See Complexity Tracking |

## Delivery Gates

### Gate A: Feature 001 first

Feature 001 is trimmed to what 002 needs (D-029). It supplies the frontend shell, already built against this contract's
`GET /me` and error format. It adds **no backend code**: only CI and settings.

| Repository | 001 tasks | What 002 uses |
| --- | --- | --- |
| `PMS-backend` | T013, T016 | CI and `APP_ENV` |
| `PMS-frontend` | T002–T012, T014, T015 | Tailwind, shadcn/ui, CI |
| `PMS-frontend` | The 37 tasks that remain | API client, store, route table, guard, layout, header, sidebar, sign-in screen, `PermissionGate` |

001 is **not** merged to `main` first. The 002 code branches are built on top of it:

```bash
git switch 002-master-data-api      # 002-master-data-web in PMS-frontend
git rebase 001-mock-auth-foundation
```

The 002 code branches have no commits of their own yet, so this has no conflicts. In `PMS-frontend`, keep a copy of `.env`
first: the 002 branch still tracks that file and 001 does not, so switching deletes the local copy.

**Inspect shadcn/ui before choosing imports.** After that, list `src/components/ui/` and read each file's
exports. Add only what is missing, then write imports. Seen on `001-mock-auth-foundation` on 2027-01-02:

| Installed by 001 | Missing, needed by 002 |
| --- | --- |
| alert, badge, button, card, dropdown-menu, input, label, select, separator, skeleton, sonner | sheet, table, tabs, textarea, checkbox, popover, command, pagination, breadcrumb |

- This table is a snapshot. The list after the rebase decides.
- 001 uses the `new-york` style with the single `radix-ui` package. New components must match.
- `field` appears in the UI handoff. Use it only if the registry offers it for this style. If not, build the
  label, hint and error from `label` and `input`.
- No component may bring in `any` or a second CSS file.

**Blue main buttons (D-028).** The frozen wireframes use blue (`#1a5fd0`), but 001 set teal (`#0f766e`) as the primary
colour. `--primary` and `--ring` in `src/index.css` change to `oklch(0.514 0.187 260.272)`, which is the same blue.

### Gate B: A safe database (D-016)

Decided on 2027-01-02 (D-026): the project owner creates a **new Supabase project** for 002, on PostgreSQL 17, with
public sign-up turned off. The key in git history cannot open it, and no table from the earlier demos is in the way.
No new key or password goes into a repository.

Local work and CI do not wait for this gate, because they use their own PostgreSQL.

### Gate C: Order of merging

1. Root: constitution v3.0.0, decisions, spec, plan and contract. This can merge now.
2. Nothing else merges until the **release check** passes: real Supabase sign-in and master data work from end to end, with
   the 002 backend and frontend branches running together.
3. Then `PMS-backend`, at once `PMS-frontend`, and last the submodule versions in the root. Both pull requests contain
   feature 001.

**The legacy demo.** Today's `main` in both code repositories is a working demo. Merging 002 replaces it. The local tag
`v0-legacy-demo` marks the last demo version in each repository.

**Deployment risk.** A push to `main` in `PMS-backend` deploys to EC2 automatically, and that deployment does not
run migrations. Before the backend pull request is merged, run `alembic upgrade head` on the target database,
and set `APP_ENV`, `SUPABASE_URL` and `DATABASE_URL` on the server. The backend and frontend change the error
format together, so merge them close to each other.

**EC2 is a staging server until the release feature (010).** `docker-compose.prod.yml` sets `APP_ENV: production` today.
The go-live gate is still closed (D-002, D-003, D-004, D-015 and D-016 are open), so 002 changes it to `staging`. Mock
login is refused there too, and only made-up data is allowed. Feature 010 sets it back to `production`.

## Cut Order

From issue #3. Server work, access checks and their tests are never cut.

| Cut | What goes | What replaces it | What is lost |
| --- | --- | --- | --- |
| **Cut-1** | C-D4 and the Rate contracts tab | Contracts loaded by `setup_master_data.py` | Nobody edits contracts on screen. The API still works |
| **Cut-2** | C-D5 and the Locations & people tab | Locations, levels and access loaded by the same script | Access changes need the API, so D-025's "on screen" is postponed |

Tasks for both must come last in the frontend work, each in its own group, so they can be dropped whole.

## Project Structure

### Documentation (this feature)

```text
specs/002-master-data/
├── spec.md
├── plan.md              # this file
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── openapi.yaml     # HTTP contract (source of truth)
│   └── ui-routes.md     # routes, address state, drawers
├── checklists/requirements.md
└── tasks.md             # created by /speckit-tasks

docs/decisions/
├── ADR-003-approver-level-and-value-bands.md
└── ADR-007-derived-controlled-flag.md
```

### Source Code

```text
PMS-backend/
├── alembic/versions/0001_master_data.py   # 12 tables and the security block below
├── app/
│   ├── core/
│   │   ├── config.py        # APP_ENV, MOCK_AUTH_ENABLED, HOSPITAL_TIMEZONE; start-up refusal
│   │   ├── auth.py          # current_user: Supabase JWT, or mock header in local and test
│   │   ├── db.py            # user_transaction: role pms_api and app.auth_subject
│   │   ├── errors.py        # one problem+json builder for every error
│   │   └── clock.py         # today and financial year in the hospital's time zone
│   ├── domain/              # all rules, no SQL and no HTTP
│   │   ├── access.py        # ACCESS table, require(role, location), assert_different_actor()
│   │   ├── audit.py         # history rows from old and new values
│   │   ├── items.py, item_import.py, vendors.py, tax_ids.py, rate_contracts.py
│   │   ├── locations.py, reorder.py, assignments.py
│   │   └── approvals.py, numbering.py
│   ├── repositories/        # SQL, one file for each group of tables
│   ├── api/v1/              # one route file and one schema file for each tag in the contract
│   ├── mock/seed.py         # mock identities only; their access comes from the database
│   └── models.py            # table declarations for Alembic
├── scripts/                 # setup_master_data.py, seed_items.py   (migrate.py is removed)
├── tests/                   # unit/, db/, api/, test_contract.py, create_supabase_roles.py
└── .github/workflows/ci.yml # + postgres:17 service

PMS-frontend/src/
├── api/                     # client.ts reads problem+json; one file for each tag
├── auth/                    # supabaseAuth.ts (sign-in only)
├── hooks/                   # useMe.ts, useListParams.ts (address state)
├── types/                   # from the contract
├── components/
│   ├── ui/                  # shadcn/ui
│   ├── forms/               # FormField, ItemPicker, FormErrors
│   └── master-data/         # ItemSheet, ImportSheet, VendorSheet, RateContractSheet (Cut-1),
│                            #   LocationSheet and LocationTree (Cut-2)
└── pages/MasterDataPage.tsx # four tabs
```

**Structure Decision**: The two existing submodules stay. The backend gains `domain/` and `repositories/`, as
Principle XI requires, because this is the first feature with business rules and stored data.

## Key Designs

### Database security

This block goes into `0001_master_data.py` after the tables are created. It was run with all 12 tables on an
in-memory PostgreSQL with Supabase's roles and default grants: 56 checks passed (research, "Tested" items).

Turning on Row Level Security with no `anon` policy is only the first layer. The second layer removes the table
rights themselves, for `authenticated` and `service_role` as well, because the exposed key may let someone sign
up and become `authenticated`.

```sql
alter table items                  enable row level security;
alter table formulary_alternatives enable row level security;
alter table vendors                enable row level security;
alter table vendor_items           enable row level security;
alter table rate_contracts         enable row level security;
alter table locations              enable row level security;
alter table reorder_params         enable row level security;
alter table approval_rules         enable row level security;
alter table app_users              enable row level security;
alter table role_assignments       enable row level security;
alter table doc_sequences          enable row level security;
alter table audit_logs             enable row level security;

create function pms_private.current_hospital_id() returns integer
language sql stable security definer set search_path = '' as $$
  select u.hospital_id from public.app_users u
  where u.auth_subject = nullif(current_setting('app.auth_subject', true), '') and u.is_active
$$;
create function pms_private.reject_change() returns trigger
language plpgsql set search_path = '' as $$
begin
  raise exception '% on % is not allowed', tg_op, tg_table_name using errcode = 'insufficient_privilege';
end $$;
create function pms_private.keep_vendor_tax_ids() returns trigger
language plpgsql set search_path = '' as $$
begin
  if new.gstin <> old.gstin or new.pan <> old.pan then
    raise exception 'GSTIN and PAN are read-only' using errcode = 'insufficient_privilege';
  end if;
  return new;
end $$;
create function pms_private.keep_numbers_rising() returns trigger
language plpgsql set search_path = '' as $$
begin
  if new.last_number <= old.last_number or (new.hospital_id, new.prefix, new.location_id, new.fy_start_year)
      is distinct from (old.hospital_id, old.prefix, old.location_id, old.fy_start_year) then
    raise exception 'A document number cannot be issued again' using errcode = 'insufficient_privilege';
  end if;
  return new;
end $$;
revoke all on all functions in schema pms_private from public;
grant execute on all functions in schema pms_private to pms_api;

do $$
declare t text; r text;
begin
  foreach t in array array['items','formulary_alternatives','vendors','vendor_items','rate_contracts','locations',
      'reorder_params','approval_rules','app_users','role_assignments','doc_sequences','audit_logs'] loop
    foreach r in array array['anon','authenticated','service_role'] loop
      if exists (select 1 from pg_roles where rolname = r) then
        execute format('revoke all on table public.%I from %I', t, r);
      end if;
    end loop;
    execute format('grant select, insert on table public.%I to pms_api', t);
    execute format('create policy pms_api_select on public.%I for select to pms_api using (hospital_id = (select pms_private.current_hospital_id()))', t);
    execute format('create policy pms_api_insert on public.%I for insert to pms_api with check (hospital_id = (select pms_private.current_hospital_id()))', t);
    if t <> 'audit_logs' then
      execute format('grant update on table public.%I to pms_api', t);
      execute format('create policy pms_api_update on public.%I for update to pms_api using (hospital_id = (select pms_private.current_hospital_id())) with check (hospital_id = (select pms_private.current_hospital_id()))', t);
    end if;
    execute format('create trigger no_delete before delete on public.%I for each row execute function pms_private.reject_change()', t);
    execute format('create trigger no_truncate before truncate on public.%I for each statement execute function pms_private.reject_change()', t);
  end loop;
  foreach r in array array['anon','authenticated','service_role'] loop
    if exists (select 1 from pg_roles where rolname = r) then
      execute format('revoke all on sequence public.item_code_seq, public.vendor_code_seq from %I', r);
    end if;
  end loop;
end $$;
grant usage on sequence item_code_seq, vendor_code_seq to pms_api;
create trigger no_update before update on audit_logs for each row execute function pms_private.reject_change();
create trigger numbers_only_rise before update on doc_sequences for each row execute function pms_private.keep_numbers_rising();
create trigger tax_ids_read_only before update on vendors for each row execute function pms_private.keep_vendor_tax_ids();
```

The migration also:

- creates the role first: `create role pms_api nologin nobypassrls`, then `grant pms_api to current_user`;
- creates the schema `pms_private`, which Supabase's API does not expose;
- protects Alembic's `alembic_version` table in the same way;
- stops with a clear message if one of the 12 tables already exists.

**Do not add `FORCE ROW LEVEL SECURITY`.** `current_hospital_id()` reads `app_users` as the table owner. Forcing the
policies on the owner would make that lookup call itself.

### Setup scripts

`setup_master_data.py` and `seed_items.py` are the only system jobs in this feature. They connect as the table owner,
so Row Level Security does not apply to them. For that reason:

- each needs an explicit `--hospital-id`, and writes only to that hospital;
- each uses the same domain functions as the API, so the same rules are checked and every record gets a history entry,
  with the name `setup`;
- a person runs them by hand. The API never calls them, and neither uses the service-role key.

### Requests and access

1. `current_user` checks the JWT (or the mock header) and gets a subject.
2. `user_transaction` starts a transaction as `pms_api` with that subject.
3. The person and their active assignments are read on every request, so a change applies at once (FR-007).
4. `require(role, location)` allows or refuses. A location outside the person's access gives 403, whether or not it
   exists.
5. The domain function checks the rules, compares `version`, writes the change and its history, and commits.

### Errors

`errors.py` builds every error from a code, title, status and detail. `errors` always has the same shape,
`{ row, field, reason }`, and `row` is `null` outside an import. The Vercel function `api/proxy.js` makes errors of its
own, so it changes to the same format.

| Status | Codes |
| --- | --- |
| 401 | `UNAUTHENTICATED` |
| 403 | `FORBIDDEN`, `NOT_REGISTERED` |
| 404 | `NOT_FOUND` |
| 409 | `STALE_RECORD`, `DUPLICATE_ITEM`, `DUPLICATE_GSTIN`, `DUPLICATE_PAN`, `DUPLICATE_CONTRACT`, `DUPLICATE_LOCATION_CODE`, `DUPLICATE_ASSIGNMENT`, `LOCATION_HAS_ACTIVE_CHILDREN`, `LAST_ADMIN` |
| 413, 415 | `IMPORT_TOO_LARGE`, `UNSUPPORTED_MEDIA_TYPE` |
| 422 | `VALIDATION_FAILED`, `READ_ONLY_FIELD`, `IMPORT_FAILED`, `IMPORT_FILE_INVALID` |
| 500, 503 | `INTERNAL_ERROR`, `DATABASE_UNAVAILABLE`, `AUTH_UNAVAILABLE` |

### Vendor GSTIN

- The API compares `gstin` and `pan` with the stored values and refuses a difference. A trigger does the same in the
  database.
- The check digit is tested before storing. It catches most typing mistakes, so the fallback should be rare.
- After the fallback, rate contracts must be entered again on the new vendor. The old ones stop counting as valid.

### What changes in today's code

001 leaves the backend as it was, so these are changes to the existing code, done in the 002 branches.

| Today | 002 changes it to |
| --- | --- |
| `{"error": {...}}` from the backend and `api/proxy.js` | `application/problem+json`. 001's client already reads it |
| `APP_ENV` `development` in `.env.example` | `local`. Developers update their own `.env` |
| `current_user` returns only the token's contents | The person and their assignments, from the JWT or the mock header |
| No mock identities in the backend | `app/mock/seed.py` and `GET /mock/users`, for `local` and `test` only |
| 001's sign-in screen takes a typed mock user id | A list from `GET /mock/users`, and the real e-mail and password form |
| No contract test | `tests/test_contract.py`, which adds the server's `/api/v1` prefix to each path |

## Requirement Traceability

| Requirements | Backend | Frontend | Tests |
| --- | --- | --- | --- |
| FR-001, 006, 010 | `auth.py`, `config.py` | `useMe`, sign-in page | `test_sign_in`, `test_startup_refuses_mock` |
| FR-002–005, 007, 008 | `access.py`, `assignments.py` | `PermissionGate` | `test_access_table` (every role and action), `test_wrong_location_returns_403` |
| FR-009 | `access.py` | – | `test_different_actor` |
| FR-011–015 | `items.py` | `ItemSheet` | `test_items`, `test_controlled_flag`; `itemSheet` |
| FR-016, 017 | `items.py` | `ItemPicker`, Items tab | `test_picker_excludes_inactive`; `masterDataUrlState` |
| FR-018–022 | `item_import.py` | `ImportSheet` | `test_import_reports_each_bad_row`, `test_import_all_or_nothing`, `test_import_10000_rows_in_time`; `importSheet` |
| FR-023–028 | `vendors.py`, `tax_ids.py` | `VendorSheet` | `test_vendors`, `test_gstin_read_only`, `test_recreate_vendor`; `vendorSheet` |
| FR-029–033 | `rate_contracts.py` | `RateContractSheet` (Cut-1) | `test_landed_cost_order`, `test_contract_validity_dates` |
| FR-034–038 | `locations.py` | `LocationTree` (Cut-2) | `test_location_hierarchy`, `test_deactivate_location` |
| FR-039–041 | `reorder.py` | `LocationSheet` (Cut-2) | `test_reorder_values`, `test_override_expires` |
| FR-042, 043 | `assignments.py` | `LocationSheet` (Cut-2) | `test_assignments`, `test_last_admin_concurrent` |
| FR-044–048 | `approvals.py` | – | `test_approval_bands`, `test_no_approver_set` |
| FR-049–051 | `numbering.py` | – | `test_numbers_concurrent`, `test_number_not_reused_after_rollback`, `test_number_cannot_be_reset`, `test_financial_year` |
| FR-052–055 | `audit.py`, migration | – | `test_every_change_is_recorded`, `test_audit_rejects_update_delete_truncate` |
| FR-056, 057 | repositories, migration | All drawers | `test_no_delete`, `test_stale_version_returns_409` |
| FR-058–063 | – | `MasterDataPage`, drawers | `masterDataPage`, `masterDataUrlState`, drawer tests |
| FR-064 | `errors.py` | `client.ts` | `test_problem_format_everywhere`, Schemathesis; `client` |
| D-006, D-016 | migration | – | `test_rls_enabled_on_every_table`, `test_public_roles_have_no_rights`, `test_other_hospital_is_invisible`, `test_other_hospital_on_every_endpoint` |

## Complexity Tracking

The project owner approved all three on 2027-01-02 (D-027).

| Violation | Why Needed | Simpler Alternative Rejected Because |
| --- | --- | --- |
| Branch names differ between repositories (D-008 wants the same name) | The owner created `-contract`, `-api` and `-web` branches, as issue #3 lists them. CI then finds no matching root branch and uses `main`, which works because the contract is merged first (Gate C) | Renaming the branches would no longer match issues #3 to #15 |
| No Playwright test (the constitution wants one for each end-to-end flow) | This feature implements no flow of the diagram. Flow 1 brings Playwright in with issue #6, which has the first end-to-end test | Setting it up now costs time that 001 and Gate A need |
| Sign-ins are not written to `audit_logs` (Principle VII) | People sign in with Supabase directly, so the backend does not see it happen. Supabase Auth keeps its own sign-in log. Issue #11 (production release) must decide whether to copy it | Recording the first request after a sign-in would only guess at the event, and would miss failed sign-ins |
