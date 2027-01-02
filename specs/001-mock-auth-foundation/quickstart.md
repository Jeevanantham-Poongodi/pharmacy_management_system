# Quickstart: Validate Mock Auth & Frontend Foundation

> **Changed on 2027-01-02 (decision D-029).** The scenarios below need the mock backend, which is not built.
> Use the gates in [tasks.md](tasks.md) (T063 to T065), and later the quickstart of feature 002.

How to prove feature 001 works end to end. Data shapes are in [data-model.md](data-model.md),
endpoints in [contracts/openapi.yaml](contracts/openapi.yaml), routes and expected sidebars in
[contracts/ui-routes.md](contracts/ui-routes.md).

## Prerequisites

- Python venv in `PMS-backend/venv` with `pip install -r requirements-dev.txt`
- `npm install` done in `PMS-frontend/`
- `PMS-backend/.env` has `APP_ENV=development` and `CORS_ORIGINS=http://localhost:5173`

## Run

```bash
# Terminal 1
cd PMS-backend && uvicorn main:app --reload      # http://localhost:8000
# Terminal 2
cd PMS-frontend && npm run dev                   # http://localhost:5173
```

## Scenario 1: Sign in and switch users (US1)

1. Open http://localhost:5173/indents while signed out. Expected: the mock sign-in screen lists
   all seven users with roles and hospital.
2. Choose **Dr. Suresh (HOD)**; the location list offers only Ward 3. Sign in. Expected: you
   arrive on `/indents`, and the header shows Dr. Suresh, `hod` and Ward 3.
3. Switch to **Meena (Pharmacist)** from the header. Expected, without a page reload: you are
   moved to `/dashboard` (Meena has no `indent.view`), and the sidebar shows Home, Stock,
   Dispensing.
4. Switch to **Guest (No Access)**. Expected: empty sidebar and the no-access screen.
5. Sign out. Expected: back on the sign-in screen.

## Scenario 2: Guard and actions (US2, US4)

1. Sign in as **Karthik (Store Keeper)** and open `/users`. Expected: Access Denied, with a link
   to Home.
2. Sign in as **Ravi** and open `/indents`. Expected: **Approve Indent** is shown; pressing it
   shows "not available yet". Switch to **Priya**: the button disappears.
3. For each user, compare the sidebar with the table in `contracts/ui-routes.md`.

## Scenario 3: Layout states (US3)

- Throttle the network in the browser devtools and open a page you haven't visited: a loading
  skeleton shows in the content area only.
- Error screen: covered by `tests/errorBoundary.test.tsx` (a page that throws shows the error
  screen and Retry, while the sidebar stays usable).

## Scenario 4: Backend checks

```bash
curl -i http://localhost:8000/api/v1/session                                     # 401 UNAUTHENTICATED
curl -i -H "X-Mock-User-Id: nobody" http://localhost:8000/api/v1/session        # 401 UNAUTHENTICATED
curl -i -H "X-Mock-User-Id: user-priya" -X POST \
  http://localhost:8000/api/v1/actions/indent-approve                            # 403 FORBIDDEN
curl -i -H "X-Mock-User-Id: user-suresh" -X POST \
  http://localhost:8000/api/v1/actions/indent-approve                            # 200 not_implemented
```

## Quality gates (all must pass)

```bash
cd PMS-frontend
npx tsc -b --noEmit        # zero errors (Principle XX)
npm run lint               # zero findings, including no-explicit-any
npm test                   # Vitest

cd ../PMS-backend
pytest
ruff check . && ruff format --check .
```

Dependency check (FR-031): `grep -E "@mui|antd|@ant-design|@emotion" PMS-frontend/package.json`
finds nothing.

## Production checks (FR-028)

```bash
cd PMS-frontend && npm run build
grep -rl "X-Mock-User-Id" dist/   # finds nothing: the mock sign-in is not in the production bundle
```

Opening the production build shows the "Sign-in unavailable" screen. On the backend, run with
`APP_ENV=production`: `/api/v1/session` with any `X-Mock-User-Id` returns 401 `MOCK_AUTH_DISABLED`,
and `/api/v1/mock/users` returns 404.
