---

description: "Task list for feature 001: Mock Auth & Frontend Foundation (Week 2)"
---

# Tasks: Mock Auth & Frontend Foundation (Week 2)

**Input**: Design documents from `/specs/001-mock-auth-foundation/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md),
[data-model.md](data-model.md), [contracts/](contracts/), [quickstart.md](quickstart.md)

**Tests**: Included. The constitution makes test-first mandatory (Principle IX), so each group
writes its tests before the implementation.

**Organization**: Tasks are grouped by user story, so each story can be built and tested on its
own. The requested five phases map as follows:

| Requested phase | Phase in this file |
| --- | --- |
| 1 Frontend tooling & strict setup | Phase 1 |
| 2 Backend mock auth layer | Phase 2A |
| 3 State & routing | Phase 2B |
| 4 UI & permission gates | Phases 3–6 (US1–US4) |
| 5 Verification gate | Phase 7 |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: The user story the task belongs to (US1–US4)
- All paths are relative to the root repository. `PMS-frontend/` and `PMS-backend/` are Git
  submodules with their own commits.

## Definition of done (every task)

- **Frontend task**: `npx tsc -b --noEmit`, `npm run lint` and `npm test` pass in `PMS-frontend/`
  (Principle XX).
- **Backend task**: `pytest`, `ruff check .` and `ruff format --check .` pass in `PMS-backend/`.
- **Test-first tasks**: run the new test and see it fail for the expected reason, but do not tick
  the task yet. Tick it together with the task that turns it green, because a failing test or an
  import of a file that does not exist yet also fails the gates above.

**Planning note**: IDs changed on 2026-12-24, when the findings of `/speckit-analyze` were fixed.
T001, T014, T015, T016 and T067 are new, and the other tasks moved up accordingly.

---

## Phase 1: Setup (Frontend Tooling & Strict Setup)

**Purpose**: The feature branch in all three repositories, strict type-checking and linting over all
frontend code, old UI libraries out, new UI toolkit in, and CI that enforces the gates.

- [ ] T001 Create the branch `001-mock-auth-foundation` in the root repository, `PMS-frontend/` and `PMS-backend/`, each from its current branch (D-008)
  - Check first that each repository has no uncommitted changes that belong to other work
  - Run `git switch -c 001-mock-auth-foundation` in each, and confirm with `git branch --show-current`
  - Do not push without the project owner's approval
- [ ] T002 Check that `"strict": true` is set in `PMS-frontend/tsconfig.app.json`, and add it to `PMS-frontend/tsconfig.node.json`, where it is missing today
- [ ] T003 Remove the old UI, Supabase and unused libraries from `PMS-frontend/package.json`, keeping the app bootable
  - First reduce `PMS-frontend/src/App.tsx` and `PMS-frontend/src/main.tsx` to a plain React title page with no UI library
  - Delete `PMS-frontend/src/supabaseClient.ts`, and make `PMS-frontend/src/api/index.ts` send no token
  - Update `PMS-frontend/tests/app.test.tsx` and `PMS-frontend/tests/baseUrl.test.ts` so they no longer mock `supabaseClient`
  - Then run `npm uninstall @mui/material @emotion/react @emotion/styled antd @ant-design/icons @supabase/supabase-js axios`
  - Remove the `mui`, `antd` and `supabase` chunk groups from `PMS-frontend/vite.config.ts`
- [ ] T004 Install the new toolkit in `PMS-frontend/package.json`: `tailwindcss`, `@tailwindcss/vite`, `zustand`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`, `tw-animate-css`
- [ ] T005 Add the Tailwind plugin and the `@` → `src` alias to `PMS-frontend/vite.config.ts`, and the matching `@/*` path to `PMS-frontend/tsconfig.app.json`
- [ ] T006 Replace `PMS-frontend/src/index.css` with the Tailwind entry (`@import "tailwindcss"`, `tw-animate-css`) and the shadcn theme tokens. No other CSS files are allowed (Principle XVII)
- [ ] T007 Create `PMS-frontend/components.json` (new-york style, CSS variables, aliases `@/components` and `@/lib/utils`) and `PMS-frontend/src/lib/utils.ts` with the `cn` helper
- [ ] T008 Add the shadcn components to `PMS-frontend/src/components/ui/` with `npx shadcn@latest add button select card badge skeleton dropdown-menu separator alert sonner`
  - Remove any `any` from the generated files
  - If the generated `sonner.tsx` uses `next-themes`, remove that import and the dependency
- [ ] T009 Create `PMS-frontend/tsconfig.test.json` (strict, `jsx: react-jsx`, `types: ["vite/client", "node"]`, `@/*` path, includes `tests` and `src`) and add it to `references` in `PMS-frontend/tsconfig.json`
  - Prove it works: put a deliberate type error in a test, see `npx tsc -b --noEmit` fail, then remove the error
- [ ] T010 Configure Vitest in `PMS-frontend/vite.config.ts` (`test.environment: 'jsdom'`, automatic JSX, the `@` alias) and remove `import React` and the per-file jsdom comment from `PMS-frontend/tests/app.test.tsx`
  - If the `test` key causes a type conflict between Vitest 3 and Vite 8, use a separate `PMS-frontend/vitest.config.ts` and include it in `PMS-frontend/tsconfig.node.json`
- [ ] T011 Add `"typescript/no-explicit-any": "error"` and `"typescript/ban-ts-comment": "error"` to `PMS-frontend/.oxlintrc.json`
  - Prove both rules are active: add a throwaway file with an `any` and a `@ts-ignore`, see `npm run lint` fail on both, then delete the file
  - Turn off `react/only-export-components` for `src/components/ui/**` only, because shadcn files export variants next to components
- [ ] T012 Add the scripts `typecheck` (`tsc -b --noEmit`) and `build:mock` (`tsc -b && vite build --mode mock`) to `PMS-frontend/package.json`, and change `demo` to `npm run build:mock && vite preview --port 5173 --strictPort`
- [ ] T013 [P] Prepare the backend settings in `PMS-backend/.env.example`, `PMS-backend/docker-compose.prod.yml` and `PMS-backend/requirements-dev.txt`
  - Add `APP_ENV=development` with a comment to `PMS-backend/.env.example`
  - Set `APP_ENV: production` under `environment` in `PMS-backend/docker-compose.prod.yml`, so the deployed API refuses mock identities even if the server's `.env` does not set it (FR-028)
  - Add a pinned `PyYAML` to `PMS-backend/requirements-dev.txt` and install it into the venv
- [ ] T014 [P] Stop tracking `PMS-frontend/.env` and ignore it (decision D-016)
  - Add `.env`, `.env.*` and `!.env.example` to `PMS-frontend/.gitignore`
  - Keep a copy of `PMS-frontend/.env` outside the repository first: switching to an older branch that still tracks the file, and back, deletes the local copy
  - Run `git rm --cached .env` in `PMS-frontend/`, which leaves the file on disk
  - Check that `git ls-files` lists only `.env.example`, that `git check-ignore .env` matches, and that `.env` still exists locally
- [ ] T015 Create `PMS-frontend/.github/workflows/ci.yml`: on pull requests and pushes to `main`, run `npm ci`, `npx tsc -b --noEmit`, `npm run lint`, `npm test` and `npm run build` on Node 24, with read-only permissions
- [ ] T016 [P] Create `PMS-backend/.github/workflows/ci.yml` and make `PMS-backend/.github/workflows/deploy.yml` depend on it
  - `ci.yml` starts on `pull_request` and `workflow_call`, with read-only permissions, on Python 3.12 and without a database: `ruff check .`, `ruff format --check .`, `pytest`
  - It checks out the root repository first (the branch with the same name if it exists, otherwise `main`), then the backend into `PMS-backend/` inside it, so the contract file is found
  - `deploy.yml` keeps its triggers (push to `main`, manual). Add a `checks` job that calls `ci.yml`, let `build` need `checks` and `deploy` need `build`
  - Run `build` and `deploy` only if `github.ref == 'refs/heads/main'`, so a manual run from another branch deploys nothing
  - Change nothing else in the build and deploy steps

**Checkpoint**: All three repositories are on the feature branch. The app boots as a plain title page.
All frontend gates pass and now cover `tests/`, and the CI workflows are in place.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The mock identity layer, the client session store and the routing skeleton that every
story needs.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

### Phase 2A: Backend mock auth layer

Tests first:

- [ ] T017 [P] Write `PMS-backend/tests/test_contract.py`: compare `app.openapi()` with `specs/001-mock-auth-foundation/contracts/openapi.yaml`
  - Every path and method in the contract exists in the app
  - `Health`, `Location`, `MockUser`, `Session` and `ActionResult` have the same property names, required lists, types and enum values
  - Resolve `$ref` on both sides before comparing (FastAPI inlines `Literal` types), and ignore titles and descriptions
  - When the root repository's `specs/` folder is not present: fail if the `CI` environment variable is set, so CI can never pass without the check; otherwise skip with a clear reason, because the backend can be cloned on its own
- [ ] T018 [P] Write `PMS-backend/tests/test_session_routes.py`
  - `GET /api/v1/mock/users` returns the 7 users and `GET /api/v1/mock/locations` the 5 locations, equal to the seed tables in data-model.md
  - `GET /api/v1/session` as `user-suresh` returns that user and only `loc-ward-3`
  - `locations` are "The user's allowed locations, in `location_ids` order" (check with `user-ravi`)
- [ ] T019 [P] Write `PMS-backend/tests/test_mock_auth.py`
  - No `X-Mock-User-Id` → 401 `UNAUTHENTICATED`; unknown id → 401 `UNAUTHENTICATED`, both in the standard error envelope
  - `user-priya` on `POST /api/v1/actions/indent-approve` → 403 `FORBIDDEN`; `user-suresh` → 200 `not_implemented`
  - With `APP_ENV=production`: `/session` → 401 `MOCK_AUTH_DISABLED`, `/mock/users` and `/mock/locations` → 404, `/health` still 200
  - A CORS preflight from `http://localhost:5173` allows `X-Mock-User-Id`

Implementation:

- [ ] T020 Add `app_env: Literal["development", "test", "production"] = "development"` and the property `mock_auth_enabled` (`app_env != "production"`) to `PMS-backend/app/core/config.py`, and correct the outdated comment there about `scripts/bootstrap.py`
- [ ] T021 [P] Add the contract models to `PMS-backend/app/api/v1/schemas.py`, with field names and types exactly as in data-model.md
  - `PermissionCode`: `dashboard.view`, `stock.view`, `indent.view`, `indent.approve`, `dispense.view`, `dispense.post`, `users.manage`
  - `RoleName`: `admin`, `pharmacist`, `store_keeper`, `ward_nurse`, `hod`, `guest`
  - `LocationKind`: `store`, `pharmacy`, `ward`
  - `Location` (`id`, `name`, `kind`, `hospital_id`) and `MockUser` (`id`, `display_name`, `roles`, `permissions`, `hospital_id`, `location_ids`)
  - `Session` (`user`, `locations`) and `ActionResult` (`action`, `status`: "Always `not_implemented` in this feature", `message`)
- [ ] T022 Create `PMS-backend/app/mock/__init__.py` and `PMS-backend/app/mock/seed.py` with the immutable `LOCATIONS` and `MOCK_USERS` from the data-model.md seed tables, plus `get_user(user_id)` and `locations_for(user)`
  - Check these rules when the module loads: `roles` "At least one"; `permissions` "May be empty (Guest); no duplicates"; `location_ids` "At least one; each is a seeded `Location.id`"; ids unique; `hospital_id` is `1`
- [ ] T023 Replace the identity part of `PMS-backend/app/core/auth.py`
  - Keep `verify_token` and `bearer_token` unchanged for after the Mock Phase
  - `CurrentUser` holds `user_id`, `display_name`, `roles`, `permissions`, `hospital_id` and `location_ids`
  - `current_user` reads `X-Mock-User-Id`: mock auth disabled → 401 `MOCK_AUTH_DISABLED`; missing or unknown → 401 `UNAUTHENTICATED`
  - `require_permission(code)` returns a dependency that raises 403 `FORBIDDEN`. It never looks at role names (FR-012)
- [ ] T024 Create `PMS-backend/app/api/v1/mock_routes.py` with `GET /api/v1/mock/users` and `GET /api/v1/mock/locations`: no identity required, 404 `NOT_FOUND` when mock auth is disabled
- [ ] T025 Create `PMS-backend/app/api/v1/session_routes.py`
  - `GET /api/v1/session` returns the `Session` of the current user
  - `POST /api/v1/actions/indent-approve` requires `indent.approve`
  - `POST /api/v1/actions/dispense-stock` requires `dispense.post`
  - `POST /api/v1/actions/manage-users` requires `users.manage`
  - Each action returns an `ActionResult` with status `not_implemented` and changes no data
- [ ] T026 Include both routers in `PMS-backend/app/main.py` and add `X-Mock-User-Id` to the CORS `allow_headers`, then make T017–T019 pass along with the existing `PMS-backend/tests/test_health.py` and `PMS-backend/tests/test_auth_tokens.py`

**Checkpoint**: The backend answers the whole contract. The curl checks in quickstart Scenario 4 work.

### Phase 2B: Frontend state & routing

- [ ] T027 [P] Create `PMS-frontend/src/types/auth.ts` (`PermissionCode`, `RoleName`, `LocationKind`, `Location`, `MockUser`, `Session`, `ActionResult`; snake_case fields exactly as in `contracts/openapi.yaml`; plus the client-only `CurrentUser` with `id`, `display_name` and `roles`) and `PMS-frontend/src/types/api.ts` (`Health`, `ApiErrorBody`)
- [ ] T028 [P] Create `PMS-frontend/src/config/mockPhase.ts` with `MOCK_AUTH_ENABLED = import.meta.env.MODE !== 'production'` and `MOCK_USER_HEADER = 'X-Mock-User-Id'`. The header name may only be used behind the flag
- [ ] T029 Write `PMS-frontend/tests/authStore.test.ts`
  - `signIn`, `signOut` (with and without `'expired'`) and `toggleSidebar`
  - `switchUser` keeps the location if the new user is allowed it, otherwise picks their first allowed location
  - `setLocation(id, allowedIds)` ignores a location that is not allowed
  - `signIn` starts with the sidebar collapsed below 768 px and expanded otherwise (FR-020)
  - The saved sessionStorage state has exactly the keys `currentUser`, `permissions`, `locationId`, `sidebarCollapsed` and `signOutReason`, `currentUser` has exactly `id`, `display_name` and `roles`, and no location list or `location_ids` is saved anywhere in it (FR-029)
- [ ] T030 Create `PMS-frontend/src/store/authStore.ts`: `useAuthStore` with Zustand `persist` on `sessionStorage`, key `pms-auth`, and `partialize`. Makes T029 pass
  - `currentUser` (`CurrentUser | null`): "Set only from a `/session` response". Keep only its three fields and drop the rest of the session
  - `permissions`: "Copy of the session's `user.permissions`; empty when signed out"
  - `locationId`: "Must be one of the user's allowed locations when it is set". The allowed locations arrive as an argument and are not stored (Principle XVI)
  - `sidebarCollapsed`: "UI preference; starts `true` below 768 px, otherwise `false`"
  - `signOutReason`: "Set when a 401 ends the session; cleared on sign-in"
- [ ] T031 Update `PMS-frontend/tests/client.test.ts`: the client sends the headers given by `getHeaders`, sends no identity when signed out, calls `onUnauthorized` on a 401 but not on a 403, and still turns the error envelope into an `ApiError`
- [ ] T032 Change `PMS-frontend/src/api/client.ts` to `createApiClient(baseUrl, getHeaders, onUnauthorized)`. Makes T031 pass
- [ ] T033 Rewrite `PMS-frontend/src/api/index.ts`, keeping `resolveBaseUrl` and `describeError`
  - Typed calls: `health`, `mockUsers`, `mockLocations`, `session(userId?)`, `approveIndent`, `dispenseStock`, `manageUsers`
  - `getHeaders` sends `currentUser.id` from `useAuthStore`; `session(userId)` identifies the chosen user instead of the current one
  - A 401 calls `signOut('expired')`
- [ ] T034 [P] Create `PMS-frontend/src/hooks/useApiQuery.ts`: `useApiQuery(key, load)` returning `{ status, data, error, reload }`, with a test in `PMS-frontend/tests/useApiQuery.test.tsx` for loading, success, error, reload, loading again when `key` changes, and ignoring a late answer for the previous key. Fetched data stays in the hook and never goes into Zustand (Principle XVI)
- [ ] T035 Write `PMS-frontend/tests/permissions.test.ts`: `hasPermission`, and `firstPermittedPath` for all seven seeded users (`/dashboard` for six, `null` for Guest)
- [ ] T036 Create the placeholder pages `PMS-frontend/src/pages/HomePage.tsx`, `PMS-frontend/src/pages/StockPage.tsx`, `PMS-frontend/src/pages/IndentsPage.tsx`, `PMS-frontend/src/pages/DispensingPage.tsx` and `PMS-frontend/src/pages/UsersPage.tsx`, each with a title and a short description in a shadcn `Card`
- [ ] T037 Create `PMS-frontend/src/routes/routeConfig.ts` (one readonly table from `contracts/ui-routes.md`: `/dashboard`, `/stock`, `/indents`, `/dispensing`, `/users`, each with label, permission, `nav` and a `React.lazy` component) and `PMS-frontend/src/lib/permissions.ts` (`hasPermission`, `firstPermittedPath`). Makes T035 pass
- [ ] T038 Create the guard in `PMS-frontend/src/components/auth/ProtectedRoute.tsx` and the loading and error states in `PMS-frontend/src/components/layout/`
  - `PMS-frontend/src/components/auth/ProtectedRoute.tsx`: no session → `/login`, remembering the requested path; missing `requiredPermission` → a plain "Access Denied" heading (replaced by the full screen in T051); otherwise `<Outlet />`
  - `PMS-frontend/src/components/layout/RouteLoading.tsx`: a shadcn `Skeleton`
  - `PMS-frontend/src/components/layout/RouteErrorBoundary.tsx`: `useRouteError`, a generic message and Retry, no internal details
- [ ] T039 Create the layout shell in `PMS-frontend/src/components/layout/AppLayout.tsx` and the router in `PMS-frontend/src/routes/router.tsx`
  - `PMS-frontend/src/components/layout/AppLayout.tsx`: places for sidebar and header, and `<Suspense fallback={<RouteLoading />}><Outlet /></Suspense>`
  - `PMS-frontend/src/routes/router.tsx`: `/login`; `/` behind `ProtectedRoute` and `AppLayout`; a pathless child with `errorElement` inside the layout; one guarded route per route-table entry; index redirect to the first permitted page or `/no-access`
  - Minimal versions of `PMS-frontend/src/pages/LoginPage.tsx` and `PMS-frontend/src/pages/NoAccessPage.tsx`, completed in T043 and T050
- [ ] T040 Change `PMS-frontend/src/main.tsx` to `RouterProvider` plus the `Toaster`, and delete `PMS-frontend/src/App.tsx` and `PMS-frontend/tests/app.test.tsx`

**Checkpoint**: Opening any page while signed out leads to `/login`. All gates pass in both
submodules, and user stories can start.

---

## Phase 3: User Story 1 - Sign in as a mock user and switch roles (Priority: P1) 🎯 MVP

**Goal**: Pick a seeded user and location, enter the app, switch user or location at any time
without a reload, and sign out.

**Independent Test**: Sign in as each seeded user, switch between two users with different access,
and sign out (quickstart Scenario 1).

### Tests for User Story 1

- [ ] T041 [P] [US1] Write `PMS-frontend/tests/login.test.tsx`
  - Lists all seven users with name, roles and hospital
  - Offers only the chosen user's locations, with the first one preselected
  - Signing in opens the requested page if permitted, otherwise the first permitted page, and `/no-access` for Guest
  - Shows "Your session ended" after an expired sign-out
  - Shows a message and Retry when the backend cannot be reached
  - Redirects away when already signed in
- [ ] T042 [P] [US1] Write `PMS-frontend/tests/userSwitch.test.tsx`
  - Switching updates name, roles and location in the header without a reload, and later requests carry the new user's id
  - Switching on a page the new user may not see leads to their first permitted page, or `/no-access`
  - The location control offers only the current user's allowed locations, and changes them after a switch
  - All 42 switches between two different seeded users give the right header and landing page (SC-002)
  - Signing out returns to `/login`, and later requests carry no identity
  - A saved session whose user the backend no longer knows is signed out with the "session ended" notice

### Implementation for User Story 1

- [ ] T043 [US1] Complete `PMS-frontend/src/pages/LoginPage.tsx`: load users and locations with `useApiQuery`; on submit call `api.session(id)`, then `signIn`, then navigate as described in T041
- [ ] T044 [P] [US1] Create `PMS-frontend/src/pages/MockAuthDisabledPage.tsx` ("Sign-in unavailable") and show it at `/login` in `PMS-frontend/src/routes/router.tsx` when `MOCK_AUTH_ENABLED` is false, so that the login page is not imported in a production build (FR-028)
- [ ] T045 [US1] Create `PMS-frontend/src/components/layout/UserSwitcher.tsx` (shadcn `DropdownMenu`; `api.session` → `switchUser` → redirect if the current page is no longer permitted) and `PMS-frontend/src/components/layout/LocationSwitcher.tsx` (shadcn `Select` over the allowed locations it receives as a prop, never from Zustand; a skeleton while they load)
- [ ] T046 [US1] Create `PMS-frontend/src/components/layout/Header.tsx` (name, role badges, location, both switchers, sign out), add it to `PMS-frontend/src/components/layout/AppLayout.tsx`, and load the session there
  - `AppLayout` calls `useApiQuery(currentUser.id, api.session)` and passes the allowed locations to `Header`
  - The same query re-checks a saved session: on success call `switchUser(session)` to refresh permissions and correct a location that is no longer allowed; a 401 signs out as expired
- [ ] T047 [US1] Make `PMS-frontend/tests/login.test.tsx` and `PMS-frontend/tests/userSwitch.test.tsx` pass, then walk through Scenario 1 in `specs/001-mock-auth-foundation/quickstart.md`, except the sidebar checks (US3)

**Checkpoint**: The MVP works: sign in, switch user or location, sign out.

---

## Phase 4: User Story 2 - Central access control for pages and backend requests (Priority: P1)

**Goal**: Every protected page and backend operation is allowed or refused by permission code, in
one place on each side.

**Independent Test**: As each seeded user, open every protected page by address and call every
protected operation directly; compare with the Mock User Matrix in spec.md.

### Tests for User Story 2

- [ ] T048 [P] [US2] Write `PMS-frontend/tests/protectedRoute.test.tsx`
  - All 7 users × 5 pages: page shown or Access Denied, exactly as the matrix says
  - Signed out → `/login`, then back to the requested page after sign-in
  - Ravi and Meena share the role `pharmacist` but get different results on `/indents` (FR-012)
  - Access Denied links to a permitted page and shows no internal details
  - Guest at `/` → `/no-access`
  - An unknown address → Not Found inside the layout when signed in, and `/login` when signed out
- [ ] T049 [P] [US2] Extend `PMS-backend/tests/test_mock_auth.py` with all 7 users × 3 actions (200 or 403 as in the matrix), including Meena refused and Ravi allowed on `indent.approve` despite the same role. The rules exist since T023, so this may pass at once; prove it can fail by temporarily changing one expected value

### Implementation for User Story 2

- [ ] T050 [US2] Create `PMS-frontend/src/pages/AccessDeniedPage.tsx` (link to the first permitted page) and `PMS-frontend/src/pages/NotFoundPage.tsx`, and complete `PMS-frontend/src/pages/NoAccessPage.tsx` (explains that the user has no access; switch user or sign out)
- [ ] T051 [US2] Show `AccessDeniedPage` in place from `PMS-frontend/src/components/auth/ProtectedRoute.tsx`, and add the `access-denied`, `no-access` and `*` routes to `PMS-frontend/src/routes/router.tsx`
- [ ] T052 [US2] Make `PMS-frontend/tests/protectedRoute.test.tsx` and `PMS-backend/tests/test_mock_auth.py` pass, then run the curl checks of Scenario 4 in `specs/001-mock-auth-foundation/quickstart.md`

**Checkpoint**: Access outcomes match the matrix on both sides (SC-003).

---

## Phase 5: User Story 3 - Shared layout and permission-driven navigation (Priority: P2)

**Goal**: One persistent layout whose sidebar shows only permitted links, with loading and error
states inside the content area.

**Independent Test**: Compare each user's sidebar with the table in `contracts/ui-routes.md`; make a
page load slowly and make a page fail.

### Tests for User Story 3

- [ ] T053 [P] [US3] Write `PMS-frontend/tests/sidebar.test.tsx`
  - For each of the 7 users, the links equal the `contracts/ui-routes.md` table, in order; Guest sees an empty state
  - The current page's link is highlighted
  - The links are right after all 42 switches between two different seeded users (FR-023, SC-002)
  - Collapse and expand work, and the choice is kept while signed in (FR-020)
  - Below 768 px the sidebar starts collapsed and can be expanded; on wider screens it starts expanded
- [ ] T054 [P] [US3] Write `PMS-frontend/tests/errorBoundary.test.tsx`
  - A page that throws shows the error screen in the content area, without the error's own text, and the sidebar still navigates
  - Retry shows the page again once it no longer throws
  - A lazy page shows the loading skeleton until it is ready, with sidebar and header visible

### Implementation for User Story 3

- [ ] T055 [US3] Create `PMS-frontend/src/components/layout/Sidebar.tsx` (links from `routeConfig` filtered with `hasPermission`, active style with `NavLink`, collapse with `toggleSidebar`) and add it to `PMS-frontend/src/components/layout/AppLayout.tsx`
  - Below 768 px the collapsed sidebar must leave the page content readable, and the toggle must stay reachable
- [ ] T056 [US3] Make `PMS-frontend/tests/sidebar.test.tsx` and `PMS-frontend/tests/errorBoundary.test.tsx` pass, correcting `PMS-frontend/src/components/layout/RouteErrorBoundary.tsx` if Retry does not recover the page

**Checkpoint**: Every user sees exactly the links they may use (SC-006), and a failed page can be
recovered without a browser reload (SC-007).

---

## Phase 6: User Story 4 - Permission-gated action buttons (Priority: P2)

**Goal**: Action buttons exist only for users who hold the action's permission.

**Independent Test**: Open Indents, Dispensing and Users as users with and without each
permission, and switch users while on the page (quickstart Scenario 2).

### Tests for User Story 4

- [ ] T057 [P] [US4] Write `PMS-frontend/tests/permissionGate.test.tsx`
  - Without the permission, the button is absent from the page, not disabled (FR-021)
  - "Approve Indent" disappears when switching from Ravi to Priya on `/indents`, without a reload
  - All 7 users × 3 buttons match the Mock User Matrix, for example "Manage Users" only for Asha
  - Pressing a button shows the "not available yet" notice

### Implementation for User Story 4

- [ ] T058 [US4] Create `PMS-frontend/src/components/auth/PermissionGate.tsx` (`permission: PermissionCode`; renders nothing without it)
- [ ] T059 [US4] Add the gated buttons to the pages in `PMS-frontend/src/pages/`, each calling its placeholder action and showing the returned `message` as a toast
  - "Approve Indent" (`indent.approve`) in `PMS-frontend/src/pages/IndentsPage.tsx`
  - "Dispense Stock" (`dispense.post`) in `PMS-frontend/src/pages/DispensingPage.tsx`
  - "Manage Users" (`users.manage`) in `PMS-frontend/src/pages/UsersPage.tsx`
- [ ] T060 [US4] Make `PMS-frontend/tests/permissionGate.test.tsx` pass, then walk through Scenario 2 in `specs/001-mock-auth-foundation/quickstart.md`

**Checkpoint**: All four user stories work.

---

## Phase 7: Polish & Verification Gate

**Purpose**: Prove that the whole feature meets the constitution's gates and the spec's success
criteria.

- [ ] T061 [P] Write `PMS-frontend/tests/contractTypes.test.ts`: copy the `Session` example from `contracts/openapi.yaml` and type it with `satisfies Session`, its `user` with `satisfies MockUser` and its first location with `satisfies Location`, so that a mismatch fails the type check (FR-027)
- [ ] T062 [P] Update `README.md`, `PMS-frontend/README.md`, `PMS-backend/README.md` and `PMS-frontend/.env.example`: mock sign-in, `APP_ENV`, the new scripts and folders, and that the Supabase settings are not used during the Mock Phase
- [ ] T063 Run the frontend gates in `PMS-frontend/`: `npx tsc -b --noEmit` (0 errors), `npm run lint` (0 findings) and `npm test` (all pass)
- [ ] T064 Run the backend gates in `PMS-backend/`: `pytest` (all pass, with `tests/test_contract.py` run and not skipped), `ruff check .` and `ruff format --check .`
- [ ] T065 Run the production checks on `PMS-frontend/dist/` and `PMS-backend/`
  - `npm run build` in `PMS-frontend/`, then `grep -rl "X-Mock-User-Id" dist/` finds nothing
  - The production build shows "Sign-in unavailable" at `/login`
  - The backend with `APP_ENV=production` refuses mock identities and hides the mock lists
  - `grep -E "@mui|antd|@ant-design|@emotion|@supabase|axios" package.json` in `PMS-frontend/` finds nothing
- [ ] T066 Run Scenarios 1–4 in `specs/001-mock-auth-foundation/quickstart.md` in a browser and confirm SC-001 to SC-007 from `specs/001-mock-auth-foundation/spec.md`
  - For SC-002, time at least three switches in the browser's performance tools, including Asha → Guest, and record the times; each must be under 1 second with no page load
  - Repeat the sidebar check with the window narrower than 768 px
- [ ] T067 Confirm the CI runs and make them block merges to `main` in `PMS-frontend/` and `PMS-backend/`
  - Push the feature branches and open the pull requests only after the project owner approves
  - Confirm that `PMS-frontend/.github/workflows/ci.yml` and `PMS-backend/.github/workflows/ci.yml` pass, and that the backend log shows the contract test as run, not skipped
  - The project owner turns on branch protection for `main` in GitHub and requires these checks. This cannot be done from a file in the repository
  - Merge the root pull request first: the backend's checks on `main` read the contract from the root repository's `main`, and the deployment waits for them

---

## Dependencies & Execution Order

### Phase dependencies

```text
Phase 1 Setup ──► Phase 2A Backend  ──┐
              └─► Phase 2B Frontend ──┴─► US1 (P1) ──► US2 (P1) ──► US3 (P2) ──► US4 (P2) ──► Phase 7
```

- **Setup**: T001 comes first, before any file changes. T002–T012 run in order, because they share
  the same config files. T015 follows T012, because CI runs the scripts and checks they set up.
- **Phase 2A and 2B**: can run side by side; each needs only Setup. Both must finish before the
  user stories start.
- **Phase 7**: after all four stories.

### User story dependencies

- **US1**: needs only Phase 2.
- **US2**: needs only Phase 2. Its tests can put a session straight into the store.
- **US3**: needs only Phase 2. The "links change on switch" test calls `switchUser` directly.
- **US4**: needs only Phase 2, for the same reason.
- The stories can therefore be built in any order. If several people work at once, these files are
  shared: `AppLayout.tsx` (US1, US3) and `router.tsx` (US1, US2).

### Within each group

- Tests come first and must fail, then the implementation, then the task that turns them green.
- T020–T021 → T022 → T023 → T024–T025 → T026.
- T027 → T029–T030 → T033; T031–T032 → T033; T035–T036 → T037 → T039 → T040.

### Parallel opportunities

- T013, T014 and T016 alongside T002–T012.
- T017, T018 and T019. T021 alongside T020.
- T027, T028 and T034.
- T041 and T042; T048 and T049; T053 and T054; T061 and T062.

---

## Parallel Examples

```bash
# Phase 2A: backend tests together
Task: "T017 Contract test in PMS-backend/tests/test_contract.py"
Task: "T018 Session route tests in PMS-backend/tests/test_session_routes.py"
Task: "T019 Mock auth tests in PMS-backend/tests/test_mock_auth.py"

# User Story 1: tests together
Task: "T041 Sign-in tests in PMS-frontend/tests/login.test.tsx"
Task: "T042 User switch tests in PMS-frontend/tests/userSwitch.test.tsx"

# User Story 2: frontend and backend tests together
Task: "T048 Guard tests in PMS-frontend/tests/protectedRoute.test.tsx"
Task: "T049 Permission matrix in PMS-backend/tests/test_mock_auth.py"

# User Story 3: tests together
Task: "T053 Sidebar tests in PMS-frontend/tests/sidebar.test.tsx"
Task: "T054 Error and loading tests in PMS-frontend/tests/errorBoundary.test.tsx"
```

User Story 4 has one test file (T057), so nothing runs in parallel inside it.

---

## Implementation Strategy

### MVP first

1. Phase 1: Setup.
2. Phase 2: Foundational (2A and 2B).
3. Phase 3: User Story 1.
4. **Stop and check**: sign in, switch and sign out in the browser.

### Incremental delivery

1. Add US2 next. It is also P1, and access control must be complete before any real screen is
   built on this foundation.
2. Add US3, then US4. Check each story on its own before starting the next.
3. Finish with Phase 7.

---

## Notes

- Commit after each task or small group, inside the submodule that changed. Then commit the updated
  submodule pointer in the root repository, with the feature number and task IDs in the message
  (Principle XIV).
- Work on the `001-mock-auth-foundation` branch from T001. Pushing to `main` in `PMS-backend`
  deploys to EC2, after T016 only when the checks pass. The mock sign-in must not reach a shared
  environment.
- Approved exceptions are in Complexity Tracking in plan.md: no Playwright yet, no audit of mock
  sign-ins, the unchanged health check, and no cross-hospital test yet.
