# Quickstart: Checking Master Data

How to run feature 002 locally and prove that it works. It uses made-up data only and never the shared
Supabase project. The commands apply once the feature is built.

## Before you start

- Gate A in [plan.md](plan.md#delivery-gates) is complete, and all three repositories are on their 002 branches.
- Docker Desktop is running. Node 24 and Python 3.12 (or the existing virtual environment) are installed.

## Set up

```bash
# 1. Database
docker run -d --name pms-db -e POSTGRES_PASSWORD=local -p 5432:5432 postgres:17

# 2. Backend, in PMS-backend/
pip install -r requirements-dev.txt
export APP_ENV=local MOCK_AUTH_ENABLED=true DATABASE_URL=postgresql://postgres:local@localhost:5432/postgres
python -m tests.create_supabase_roles      # anon, authenticated, service_role with default grants
alembic upgrade head
python -m scripts.setup_master_data --hospital-id 1 --demo   # locations, approval rules, mock users
python -m scripts.seed_items 10000 --hospital-id 1
uvicorn app.main:app --reload

# 3. Frontend, in PMS-frontend/
npm ci && npm run dev
```

## Automated checks

| Where | Command | Expected |
| --- | --- | --- |
| `PMS-backend/` | `pytest`, `ruff check .`, `ruff format --check .` | All pass, no database test skipped |
| `PMS-frontend/` | `npx tsc -b --noEmit`, `npm run lint`, `npm test`, `npm run build` | 0 errors, all pass |

## Scenario 1: Role × location

```bash
API=http://localhost:8000/api/v1
curl -s -H "X-Mock-User-Id: user-meena" $API/me                            # one location: the OP pharmacy
curl -si -H "X-Mock-User-Id: user-meena" $API/locations/<ICU_ID>/reorder-params   # 403
curl -si $API/items                                                        # 401
```

Both errors have `Content-Type: application/problem+json` and the same fields.

## Scenario 2: Items

1. Sign in as Asha (administrator). Open Settings, then Master data.
2. Choose schedule H and go to page 3. Refresh. The filter and page stay.
3. Change an item's storage condition. `GET /audit-logs?record_type=item&record_id=…` shows who, when, old and new.
4. Deactivate the item. `GET /items/picker?q=…` no longer returns it.

## Scenario 3: Import

Upload a file of 100 rows with 3 bad ones. The drawer lists 3 rows with field and reason, and the item count
does not change. Upload the corrected file. The count rises by 100.

## Scenario 4: Mistyped GSTIN

1. Add a vendor with GSTIN `33AAACV1234A2Z5`. Then try to change it to `33AAACV1234A1Z6`: refused.
2. Deactivate the vendor and add it again with `33AAACV1234A1Z6` and the same PAN: accepted.
3. Repeat with a blacklisted vendor: refused.

## Scenario 5: Approvers

`GET /approval-rules/resolve?document_type=purchase_order&amount=100000.01` gives `head_of_finance`.
`document_type=emergency_purchase&amount=25000.01` gives `no_approver_set`.

## Scenario 6: Database security

```sql
set role anon;          select * from items;   -- permission denied
set role authenticated; select * from items;   -- permission denied
reset role;             delete from audit_logs; -- refused by the trigger, even for the owner
```

## Scenario 7: Mock login cannot reach other environments

`APP_ENV=staging MOCK_AUTH_ENABLED=true uvicorn app.main:app` stops and says why.
