# Research: Master Data Foundation

Technical decisions for [plan.md](plan.md). Items marked **Tested** were run on 2027-01-02 against an
in-memory PostgreSQL (PGlite, version 19) that had Supabase's roles and default grants. Supabase itself
runs an older major version, so the same tests must pass in CI on PostgreSQL 17 and again on staging.

## R1. How the backend reaches the database under Row Level Security

- **Decision**: a new database role, `pms_api`, used only by the backend. Each request opens a transaction,
  runs `SET LOCAL ROLE pms_api` and sets `app.auth_subject` to the signed-in person's id. Policies exist only
  for `pms_api`. `anon`, `authenticated` and `service_role` lose every right on the 12 tables. **Tested**
- **Rationale**:
  - Turning on Row Level Security with no `anon` policy stops `anon`. It does not settle the next role up.
    If sign-ups are open in the project, anyone with the public key can create an account and become
    `authenticated`. Today's `app/core/db.py` uses that same role.
  - A separate role means nothing is reachable through Supabase's own API, so every read and write goes
    through FastAPI (D-001), where access and the change history are enforced.
  - Policies still run as the signed-in person, as the constitution's tenant isolation rule requires.
- **Alternatives considered**:
  - *Keep `authenticated` with policies*: an administrator could then change tables directly and leave no
    history entry.
  - *Use the service-role key*: it bypasses Row Level Security.

## R2. Which Supabase project to use (D-016)

- **Decision** (project owner, 2027-01-02, D-026): create a new Supabase project for 002, with public
  sign-up turned off, and leave the old one unused.
- **Rationale**: the key in git history belongs to the old project, so it cannot open the new one. Earlier
  demo branches also created tables named `items`, `vendors` and `locations`, which would clash with 002's.
- **Alternative considered**: keep the old project. It would first need its tables listed, backed up and
  cleared or secured, and its keys rotated.
- **Safeguard**: the migration stops with a clear message if one of its 12 tables already exists. It never
  drops or changes an existing table.

## R3. Migrations

- **Decision**: Alembic only, in one revision, `0001_master_data`. Tables are declared in `app/models.py`.
  Policies, grants, functions and triggers are written by hand with `op.execute()`.
- **Also covered**: Alembic's own `alembic_version` table sits in the `public` schema, so the migration
  enables Row Level Security on it and removes the public roles' rights too.
- **Clean-up**: `scripts/migrate.py` and `supabase/migrations/` are a second, unused route. Remove them, so
  there is one way to change the schema.
- **Downgrade**: allowed only in `local` and `test`, because it would delete data.

## R4. Change history that cannot be altered

- **Decision**: triggers refuse UPDATE, DELETE and TRUNCATE on `audit_logs`, for every role including the
  table owner. `pms_api` also has no right to update or delete. **Tested**
- **Limit**: a database superuser can switch triggers off. That is why `pms_api` is not one, and why owner
  access is for migrations only.
- **Shape**: one row for each changed field. Creating a record writes one row that holds the whole record,
  so an import of 10,000 items writes 10,000 rows, not 250,000.
- **Alternative considered**: writing history in triggers. They do not know the person's role, device or
  reason, and Principle XI keeps business rules in the domain layer.

## R5. Sign-in

- **Decision**: one dependency, `current_user`, with two identity sources. Both give a subject that is looked
  up in `app_users`, so access works the same way after that step.
  - Real: a Supabase JWT, checked by the existing `verify_token`, which also must have
    `role = authenticated`. The public key is itself a JWT, but has no person in it, so it is refused.
  - Mock: `X-Mock-User-Id`, only when `MOCK_AUTH_ENABLED=true`.
- **Start-up check**: settings refuse `MOCK_AUTH_ENABLED=true` unless `APP_ENV` is `local` or `test`.
  `APP_ENV` is `local`, `test`, `staging` or `production`, and is `production` when not set, so a forgotten
  setting is safe.
- **Frontend**: `@supabase/supabase-js` returns, for sign-in only (D-001), with one e-mail and password form.

## R6. Access checks: `require(role, location)` and permission codes

- **Decision**: one table in `app/domain/access.py`, `ACCESS: dict[PermissionCode, frozenset[Role]]`, written
  from the spec's Access Table. Routes call `require(ACCESS["item.manage"], ANYWHERE)` or
  `require(ACCESS["location.view"], location_id)`.
- **Rationale**: this keeps the owner's `require(role, location)` and the constitution's rule to check
  permission codes. `GET /me` reads the same table, so screens and server cannot disagree.
- **All locations** (FR-003): `pms_admin` and `auditor` assignments always cover all locations. Items and
  vendors belong to the whole hospital, so an administrator of one ward would have no clear meaning.

## R7. Exact numbers

- **Decision**: `Decimal` in Python, `numeric` in PostgreSQL, strings in JSON. TypeScript keeps them as
  strings and does no arithmetic on them.
- **Landed cost**: `base_rate × (1 − discount/100) × (1 + gst/100) ÷ units_per_pack`, calculated with
  `Fraction`, because the division may not end. Rounded to 4 decimals only for display.

## R8. Document numbers

- **Decision**: `doc_sequences`, with `INSERT … ON CONFLICT DO UPDATE SET last_number = last_number + 1
  RETURNING last_number`. **Tested**
- **Never reused**: the number is issued in its own short transaction, before the document's transaction
  starts. If the document fails, the number stays used. Calling it inside an open transaction raises an
  error, because a rollback would release the number.
- **Cannot be reset**: a trigger on `doc_sequences` refuses a lower or equal number, and a change of prefix,
  location or year, for every role including the table owner. **Tested**
- **Item and vendor codes**: database sequences, which also never repeat. The code must use
  `lpad(n, greatest(5, length(n)))`: plain `lpad(n, 5)` would cut 123456 to 12345. **Tested**

## R9. CSV import

- **Decision**: the request body is the file itself (`text/csv`), read with Python's `csv` module. Every row
  is checked first, then all are inserted in one transaction.
- **Rationale**: form uploads need an extra package (`python-multipart`) and add nothing here.
- **Time**: 10,000 rows must finish in under 20 seconds, because `api/proxy.js` gives up after 25. A slower import
  could succeed after the person had seen an error. Rows are inserted in batches, in one transaction.
- **Limits**: 10,000 rows and 4 MB. Vercel functions accept bodies of about 4.5 MB, and the deployed site
  sends its API calls through one (`api/proxy.js`). Confirm Vercel's current limit before release.
- **Downloaded error list**: made in the browser. A value that starts with `=`, `+`, `-` or `@` gets a
  leading apostrophe, so a spreadsheet does not run it.

## R10. Lists and search

- **Decision**: numbered pages with a total, 50 per page, and a plain case-insensitive match.
- **Rationale**: page numbers must be in the address (FR-059). 10,000 rows is small enough to scan, so no
  search index is added until a measurement shows a need.

## R11. Frontend components

- **Decision**: shadcn/ui and the existing `useApiQuery` hook. No TanStack Table, no Zod and no form library.
- **Rationale**: the server sorts, filters and pages, so a plain `Table` is enough. The server's `errors`
  list already names each field. The wireframe handoff and roadmap mention TanStack Table and Zod. Either
  can be added later if a screen needs it.

## R12. Testing against a real database

- **Decision**: a `postgres:17` service in CI and a container locally. A setup file creates `anon`,
  `authenticated` and `service_role` with Supabase's default grants, so the tests prove those grants are
  taken away.
- **Contract**: `tests/test_contract.py` compares the app with `contracts/openapi.yaml`, and Schemathesis
  calls every endpoint.
- **Time zones**: add the `tzdata` package. Slim Docker images and Windows may have no time zone data, and
  `Asia/Kolkata` is needed for validity dates and financial years.

## R13. Vendor fields kept inside one row

- **Decision**: drug licences and contacts are JSON lists in `vendors`, checked by Pydantic.
- **Rationale**: they are always read and changed with the vendor, and the owner set the feature at 12
  tables. If a later feature must search by licence, they can move to their own table.
