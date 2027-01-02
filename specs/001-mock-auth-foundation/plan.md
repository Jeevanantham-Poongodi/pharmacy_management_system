# Implementation Plan: Mock Auth & Frontend Foundation (Week 2)

**Branch**: `001-mock-auth-foundation` | **Date**: 2026-12-23 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-mock-auth-foundation/spec.md`

> **Changed on 2027-01-02 (decision D-029).** This feature no longer has an API, user switching or placeholder
> pages. The parts of this plan about them, and about the backend, are kept as history. [tasks.md](tasks.md) says what is
> built. The types, `GET /me` and the error format come from `specs/002-master-data/contracts/openapi.yaml`.

## Summary

Replace the frontend shell with a Tailwind CSS + shadcn/ui layout driven by one route table,
add a mock sign-in and user switcher, and guard pages and actions by permission code. The backend
gains an in-memory mock identity layer: seeded users and locations, a `X-Mock-User-Id` request
header checked on every call, a session endpoint and three permission-protected placeholder
actions. Pydantic models and TypeScript types both mirror [contracts/openapi.yaml](contracts/openapi.yaml).
Mock sign-in is switched off in Vite production mode and refused by the backend when
`APP_ENV=production`. Technical decisions are in [research.md](research.md).

## Technical Context

**Language/Version**: TypeScript ~6.0 (`strict`), React 19.2, Vite 8, Node 24 (frontend);
Python 3.12 in Docker, 3.11 in the local venv (backend)

**Primary Dependencies**: React Router 7, Tailwind CSS 4 (`@tailwindcss/vite`), shadcn/ui (Radix,
`lucide-react`, `sonner`), Zustand; FastAPI 0.142, Pydantic v2

**Storage**: None. In-memory seed data (Constitution, Mock Phase)

**Testing**: Vitest + React Testing Library (jsdom); pytest + FastAPI TestClient; PyYAML for the
contract test

**Target Platform**: Current desktop browsers; Linux container for the API

**Project Type**: Web application in two Git submodules (`PMS-frontend/`, `PMS-backend/`)

**Performance Goals**: A user switch is reflected in navigation and actions within 1 second,
without a page reload (SC-002)

**Constraints**: Zero `any` and zero type errors (`npx tsc -b --noEmit`); no server lists in
Zustand; only Tailwind + shadcn/ui; mock sign-in unreachable in production

**Scale/Scope**: 7 mock users, 5 locations, 7 permission codes, 5 placeholder pages, 7 endpoints

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Result before Phase 0 and after Phase 1 design: **PASS**, with the approved exceptions in Complexity
Tracking. Corrected on 2026-12-24 after `/speckit-analyze`: the rows for VII, XVI, tenant isolation,
CI, branches and scope were wrong or missing.

| Item | Status | How this feature complies |
| --- | --- | --- |
| I–IV Batch, ledger, quarantine, FEFO | N/A | No stock in this feature |
| V Segregation of duties | Pass | Every mock user has a distinct identity; permission checks run in the backend (`require_permission`) |
| VI NDPS | N/A | No controlled-drug actions |
| VII Audit trail | Exception | Mock sign-ins are login-sensitive actions but are not audited; approved in Complexity Tracking. Placeholder actions change no data |
| VIII Configuration | Pass | No business thresholds |
| IX Test-first | Pass | Tests written first; negative tests for each MUST NOT (401, 403, hidden actions, prod refusal); contract test `tests/test_contract.py` |
| X Patient data | N/A | No patient data; mock users are fictional |
| XI Layering | Pass | Backend: routes → `app/mock` seed → `app/core/auth`; frontend: `api/` → `store/` + `hooks/` → `components/` |
| XII Contract-first | Pass | `/api/v1`, Pydantic validation, standard error envelope, contract written before code. Idempotency N/A (no posting endpoints) |
| XIII Errors | Pass | Errors use the envelope with request ID; frontend error boundary shows no internal details |
| XIV Traceability | Pass | FR → module/test map below |
| XV Strict TS | Pass | `strict: true`; oxlint `typescript/no-explicit-any` and `typescript/ban-ts-comment` as errors; `tests/` type-checked via `tsconfig.test.json` |
| XVI State separation | Pass | Zustand holds the user's identity, roles, permissions, location id and UI state. The mock user list, the location list and the user's allowed locations live in `useApiQuery` |
| XVII Tailwind + shadcn/ui | Pass | MUI, Ant Design and Emotion removed |
| XVIII Central RBAC | Pass | One `ProtectedRoute`, one route table, `PermissionGate` for actions; permission codes only |
| XIX Contract-matched mocks | Pass | Pydantic and TS types mirror `contracts/openapi.yaml` with snake_case fields; checked by `test_contract.py` (never skipped in CI) and `tests/contractTypes.test.ts` |
| XX Verification gate | Pass | `npx tsc -b --noEmit` is part of every task's definition of done |
| Mock Phase | Pass, one exception | Supabase Auth on hold; mock identity via header; frontend gate by Vite mode, backend gate by `APP_ENV`, set to `production` in `docker-compose.prod.yml`. The health check still contacts the database; see Complexity Tracking |
| Tenant isolation | Exception | Hospital scope comes from the seeded user and no endpoint accepts a hospital id. The cross-hospital negative test is postponed; see Complexity Tracking |
| Secrets | Pass | `PMS-frontend/.env` is untracked and ignored (T014, decision D-016). The rest of D-016 stays open and blocks production go-live |
| Scope and flow references | Pass | In scope by decision D-019; implements no diagram node (spec, Flow and Decision Traceability) |
| Feature branches | Pass | `001-mock-auth-foundation` in all three repositories (T001, decision D-008) |
| CI gates | Pass | A CI workflow in each submodule (T015, T016), required for merging (T067) |
| Technology changes | Pass | Tailwind, shadcn/ui and Zustand are adopted by Constitution v2.0.0; no other new technology |
| Testing tools (Playwright) | Exception | See Complexity Tracking |

## Project Structure

### Documentation (this feature)

```text
specs/001-mock-auth-foundation/
├── spec.md
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── openapi.yaml     # HTTP contract (source of truth)
│   └── ui-routes.md     # route table and permissions
├── checklists/
│   └── requirements.md
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code

```text
PMS-backend/
├── .github/workflows/
│   ├── ci.yml                 # new: ruff + pytest, with the contract checked out
│   └── deploy.yml             # main only; runs only after ci.yml passes
├── app/
│   ├── core/
│   │   ├── config.py          # + app_env, mock_auth_enabled
│   │   └── auth.py            # mock identity from X-Mock-User-Id; require_permission();
│   │                          #   verify_token/bearer_token kept for after the Mock Phase
│   ├── mock/
│   │   ├── __init__.py
│   │   └── seed.py            # PERMISSION_CODES, LOCATIONS, MOCK_USERS (frozen)
│   ├── api/v1/
│   │   ├── schemas.py         # Health, Location, MockUser, Session, ActionResult, Literals
│   │   ├── routes.py          # health (unchanged)
│   │   ├── mock_routes.py     # GET /mock/users, /mock/locations
│   │   └── session_routes.py  # GET /session, POST /actions/*
│   └── main.py                # include routers; CORS allows X-Mock-User-Id
├── tests/
│   ├── test_health.py         # unchanged (FR-032)
│   ├── test_auth_tokens.py    # unchanged
│   ├── test_mock_auth.py      # 401 / 403 / production refusal / 7×3 permission matrix
│   ├── test_session_routes.py # mock lists, session payloads
│   └── test_contract.py       # app.openapi() vs contracts/openapi.yaml
├── .env.example               # + APP_ENV=development
├── docker-compose.prod.yml    # + APP_ENV: production
└── requirements-dev.txt       # + PyYAML

PMS-frontend/
├── .github/workflows/ci.yml   new: tsc, oxlint, Vitest, build
├── .gitignore            + .env, .env.*, !.env.example (and .env is untracked)
├── src/
│   ├── types/            auth.ts, api.ts
│   ├── config/           mockPhase.ts
│   ├── api/              client.ts, index.ts
│   ├── hooks/            useApiQuery.ts
│   ├── store/            authStore.ts
│   ├── lib/              utils.ts, permissions.ts
│   ├── routes/           routeConfig.ts, router.tsx
│   ├── components/
│   │   ├── ui/           shadcn: button, card, select, dropdown-menu, badge, skeleton,
│   │   │                 separator, alert, sonner
│   │   ├── layout/       AppLayout, Sidebar, Header, UserSwitcher, LocationSwitcher,
│   │   │                 RouteLoading, RouteErrorBoundary
│   │   └── auth/         ProtectedRoute, PermissionGate
│   ├── pages/            LoginPage, HomePage, StockPage, IndentsPage, DispensingPage,
│   │                     UsersPage, AccessDeniedPage, NoAccessPage, NotFoundPage,
│   │                     MockAuthDisabledPage
│   ├── main.tsx          RouterProvider + Toaster
│   └── index.css         Tailwind entry + theme tokens
├── tests/                authStore, permissions, protectedRoute, permissionGate, sidebar,
│                         userSwitch, login, errorBoundary, client, baseUrl, useApiQuery,
│                         contractTypes
├── components.json       shadcn config
├── tsconfig.test.json    new; referenced from tsconfig.json
├── .oxlintrc.json        + no-explicit-any, ban-ts-comment
└── package.json          deps swapped; scripts typecheck, build:mock
```

**Removed**: `src/App.tsx`, `src/supabaseClient.ts`, `tests/app.test.tsx`; dependencies
`@mui/material`, `@emotion/react`, `@emotion/styled`, `antd`, `@ant-design/icons`,
`@supabase/supabase-js`, `axios`. Supabase is restored by the amendment that ends the Mock Phase.

**Structure Decision**: Web application across the two existing submodules. The backend keeps
its route → core layering and adds `app/mock/` for seed data. The frontend is reorganised into
`types/`, `store/`, `routes/`, `components/layout/` and `components/auth/` as requested, with
`api/` and `hooks/` holding all server data.

## Key Designs

### Backend

- **Configuration**: `app_env: Literal["development", "test", "production"] = "development"`;
  property `mock_auth_enabled = app_env != "production"`.
- **Identity**: `current_user(request)` reads `X-Mock-User-Id`.
  - Mock auth disabled → 401 `MOCK_AUTH_DISABLED`.
  - Header missing, or no seeded user with that id → 401 `UNAUTHENTICATED`.
  - Otherwise returns `CurrentUser(user_id, display_name, roles, permissions, hospital_id,
    location_ids)`.
- **Authorisation**: `require_permission(code)` returns a dependency that raises 403 `FORBIDDEN`
  when `code` is not in the user's permissions. Role names are never checked.
- **Mock lists**: `/mock/users` and `/mock/locations` need no identity (the sign-in screen uses
  them) and return 404 `NOT_FOUND` when mock auth is disabled.
- **Placeholder actions**: each returns 200 `{"action": ..., "status": "not_implemented",
  "message": ...}` and changes nothing.
- **CORS**: add `X-Mock-User-Id` to `allow_headers`; origins still come from `CORS_ORIGINS`.

### Frontend

- **`useAuthStore`** (Zustand `persist`, `sessionStorage`, key `pms-auth`):
  - state: `currentUser: CurrentUser | null` (only `id`, `display_name` and `roles`),
    `permissions: PermissionCode[]`, `locationId: string | null`, `sidebarCollapsed: boolean`,
    `signOutReason: 'expired' | null`;
  - actions: `signIn(session, locationId)`, `switchUser(session)` (keeps the location when the
    new user is allowed it, else their first allowed location), `setLocation(id, allowedIds)`
    (ignored if not allowed), `signOut(reason?)`, `toggleSidebar()`;
  - `signIn` and `switchUser` read the session they are given and keep only the fields above. The
    allowed locations are used to choose `locationId` and are not stored (Principle XVI);
  - `partialize` persists exactly these state keys; no lists.
- **API client** (`api/client.ts`): `createApiClient(baseUrl, getHeaders, onUnauthorized)`.
  `getHeaders` returns `{ 'X-Mock-User-Id': id }` when signed in; any 401 calls
  `signOut('expired')`.
- **`useApiQuery<T>(key, load)`**: returns `{ status: 'loading' | 'error' | 'success', data, error,
  reload }`. It loads again when `key` changes and ignores answers for an older key, so a slow
  answer for the previous user is never shown. Server data stays in this hook's state and is passed
  down as props.
- **Route table** (`routes/routeConfig.ts`): one `readonly` array of `{ path, label, permission,
  Component, nav }`, with `Component` loaded by `React.lazy`. It drives the routes, the sidebar
  order and `firstPermittedPath(permissions)`. See [contracts/ui-routes.md](contracts/ui-routes.md).
- **Router** (`createBrowserRouter`):
  - `/login`: `LoginPage`, or `MockAuthDisabledPage` when `!MOCK_AUTH_ENABLED`.
  - `/`: `<ProtectedRoute>` (session only) → `<AppLayout>`, with one pathless child carrying
    `errorElement: <RouteErrorBoundary />` so errors render inside the layout. Its children:
    index (redirect to first permitted page or `/no-access`), one `<ProtectedRoute
    requiredPermission>` per route-table entry, `access-denied`, `no-access`, `*` (Not Found).
- **`ProtectedRoute`**: no session → `<Navigate to="/login" state={{ from }} replace />`;
  missing permission → `<AccessDeniedPage />`; otherwise `<Outlet />`.
- **`PermissionGate`**: renders children only if the permission is held; renders nothing
  otherwise.
- **`AppLayout`**: sidebar + header + `<Suspense fallback={<RouteLoading />}><Outlet /></Suspense>`.
  It loads `/session` with `useApiQuery`, keyed by the current user's id, and passes the allowed
  locations to the header. This one query also re-checks a saved session (see below).
- **`LocationSwitcher`**: receives the allowed locations as a prop, shows the current one's name
  (a skeleton while loading) and calls `setLocation(id, allowedIds)`.
- **`Sidebar`**: starts collapsed after sign-in on screens narrower than 768 px and expanded on
  wider ones; `toggleSidebar` changes it, and the choice is kept while signed in (FR-020).
- **`UserSwitcher`**: fetches `/session` for the chosen user, calls `switchUser`, then
  navigates to `firstPermittedPath` (or `/no-access`) if the current path is no longer permitted.
- **Sign-in**: `LoginPage` loads users and locations with `useApiQuery`; on submit it fetches
  `/session` for the chosen id, calls `signIn`, and navigates to `state.from` when permitted,
  else `firstPermittedPath`, else `/no-access`.
- **Session check on start**: for a saved session, the `/session` query in `AppLayout` confirms the
  user. On success it calls `switchUser(session)`, which refreshes the permissions and replaces a
  location that is no longer allowed; a 401 signs out with the "expired" notice.
- **Production gate** (`config/mockPhase.ts`): `MOCK_AUTH_ENABLED = import.meta.env.MODE !==
  'production'`. Vite replaces the expression at build time, so the login code is dropped from
  production bundles. The header name and `getHeaders` logic sit behind the same constant, so
  `X-Mock-User-Id` does not appear in a production bundle (checked in quickstart).

### Tooling

- `tsconfig.test.json`: strict, `jsx: react-jsx`, `types: ["vite/client", "node"]`, includes
  `tests` and `src`; added to `tsconfig.json` references so `tsc -b` checks it.
- Vitest config in `vite.config.ts` (`test.environment: 'jsdom'`) with the automatic JSX
  runtime, so tests do not import `React`.
- `.oxlintrc.json`: `"typescript/no-explicit-any": "error"`, `"typescript/ban-ts-comment":
  "error"` (confirmed by running the linter during implementation).
- `package.json` scripts: `typecheck` = `tsc -b --noEmit`; `build:mock` =
  `tsc -b && vite build --mode mock`; `demo` = `npm run build:mock && vite preview --port 5173
  --strictPort`.
- `@/*` alias in `tsconfig.app.json`, `tsconfig.test.json` and `vite.config.ts` (shadcn
  convention).

### Continuous integration

- **`PMS-frontend/.github/workflows/ci.yml`**: on every pull request and on pushes to `main`, runs
  `npm ci`, `npx tsc -b --noEmit`, `npm run lint`, `npm test` and `npm run build` on Node 24.
- **`PMS-backend/.github/workflows/ci.yml`**: on every pull request and when called by the deploy
  workflow, runs `ruff check .`, `ruff format --check .` and `pytest` on Python 3.12, without a
  database.
  - It checks out the root repository first and the backend into `PMS-backend/` inside it, so
    `tests/test_contract.py` finds `specs/`. It uses the root branch with the same name when there
    is one (D-008), otherwise `main`.
  - When the `CI` environment variable is set, a missing contract file fails the test instead of
    skipping it.
- **`PMS-backend/.github/workflows/deploy.yml`**: still starts on pushes to `main` or by hand. It
  first calls `ci.yml`, `build` needs that job, `deploy` needs `build`, and both run only when the
  ref is `refs/heads/main`, so a manual run from another branch deploys nothing.
- **Blocking merges**: workflow files alone cannot do this. Branch protection on `main` must
  require the CI checks; the project owner sets it in GitHub (T067).

## Requirement Traceability

| Requirements | Implemented in | Tested by |
| --- | --- | --- |
| FR-001–005 | `app/mock/seed.py` | `test_session_routes.py`, `test_mock_auth.py` |
| FR-006–010 | `LoginPage`, `UserSwitcher`, `LocationSwitcher`, `AppLayout`, `authStore` | `login`, `userSwitch`, `authStore` tests |
| FR-011–014 | `routeConfig`, `router`, `ProtectedRoute`, `AccessDeniedPage` | `protectedRoute` test |
| FR-015 | `app/core/auth.py` | `test_mock_auth.py` |
| FR-016–020 | `AppLayout`, `Sidebar`, `Header`, `RouteLoading`, `RouteErrorBoundary` | `sidebar`, `errorBoundary` tests |
| FR-021–023 | `PermissionGate`, placeholder pages | `permissionGate`, `userSwitch` tests |
| FR-024–026 | `mock_routes.py`, `session_routes.py` | `test_session_routes.py`, `test_mock_auth.py` |
| FR-027 | `schemas.py`, `types/auth.ts` | `test_contract.py`, `contractTypes` test |
| FR-028 | `config/mockPhase.ts`, `config.py`, `docker-compose.prod.yml` | production tests in `test_mock_auth.py`; `npm run build` then search `dist/` |
| FR-029 | `authStore` state and `partialize`, `useApiQuery` | `authStore`, `useApiQuery` tests |
| FR-030 | whole frontend | `npx tsc -b --noEmit`, `npm run lint` |
| FR-031 | `package.json`, components | dependency check in quickstart |
| FR-032 | `routes.py` | `test_health.py` |

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
| --- | --- | --- |
| No Playwright test (Constitution: end-to-end flows use Playwright) | This feature has no pharmacy flow; sign-in, switching and the guard are covered by React Testing Library and pytest. Playwright is added with the first flow feature. Approved by the project owner during planning (2026-12-23). | Installing Playwright and browsers now adds a large download and a two-server CI setup to test only the shell. |
| Mock sign-ins and user switches are not audited (Principle VII: login-sensitive actions; Principle XIX: the mock honours audit lists) | The mock users are fictional, no action changes data, and there is no real sign-in to account for. Approved by the project owner for the Mock Phase only (2026-12-24). The amendment that brings back real sign-in must bring sign-in auditing with it. | An in-memory audit list would be lost on every restart, so it would prove nothing to an auditor. |
| `GET /api/v1/health` still contacts the Supabase database (Mock Phase: Supabase data on hold) | FR-032 keeps the health check unchanged. It only runs `select 1` and reads no application data. Without `DATABASE_URL` it reports `not_configured`, and nothing else in this feature needs a database. Approved by the project owner (2026-12-24). | Removing the check would change an endpoint that Docker and the deployment already use, and it would have to be added back after the Mock Phase. |
| No cross-hospital negative test (Tenant isolation: every hospital-scoped endpoint needs one) | Only one hospital is seeded (D-006), so there is no other hospital's data to refuse. Hospital scope comes from the seeded user, and no endpoint accepts a hospital id. Approved by the project owner (2026-12-24). The first feature with hospital data adds a second test hospital and this test. | A second fictional hospital now would add seed data and rules that no endpoint uses. |
