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

- [X] T001 Create the branch `001-mock-auth-foundation` in the root repository, `PMS-frontend/` and `PMS-backend/`, each from its current branch (D-008)
  - Check first that each repository has no uncommitted changes that belong to other work
  - Run `git switch -c 001-mock-auth-foundation` in each, and confirm with `git branch --show-current`
  - Do not push without the project owner's approval
- [X] T002 Check that `"strict": true` is set in `PMS-frontend/tsconfig.app.json`, and add it to `PMS-frontend/tsconfig.node.json`, where it is missing today
- [X] T003 Remove the old UI, Supabase and unused libraries from `PMS-frontend/package.json`, keeping the app bootable
  - First reduce `PMS-frontend/src/App.tsx` and `PMS-frontend/src/main.tsx` to a plain React title page with no UI library
  - Delete `PMS-frontend/src/supabaseClient.ts`, and make `PMS-frontend/src/api/index.ts` send no token
  - Update `PMS-frontend/tests/app.test.tsx` and `PMS-frontend/tests/baseUrl.test.ts` so they no longer mock `supabaseClient`
  - Then run `npm uninstall @mui/material @emotion/react @emotion/styled antd @ant-design/icons @supabase/supabase-js axios`
  - Remove the `mui`, `antd` and `supabase` chunk groups from `PMS-frontend/vite.config.ts`
- [X] T004 Install the new toolkit in `PMS-frontend/package.json`: `tailwindcss`, `@tailwindcss/vite`, `zustand`, `clsx`, `tailwind-merge`, `class-variance-authority`, `lucide-react`, `tw-animate-css`
- [X] T005 Add the Tailwind plugin and the `@` → `src` alias to `PMS-frontend/vite.config.ts`, and the matching `@/*` path to `PMS-frontend/tsconfig.app.json`
- [X] T006 Replace `PMS-frontend/src/index.css` with the Tailwind entry (`@import "tailwindcss"`, `tw-animate-css`) and the shadcn theme tokens. No other CSS files are allowed (Principle XVII)
- [X] T007 Create `PMS-frontend/components.json` (new-york style, CSS variables, aliases `@/components` and `@/lib/utils`) and `PMS-frontend/src/lib/utils.ts` with the `cn` helper
- [X] T008 Add the shadcn components to `PMS-frontend/src/components/ui/` with `npx shadcn@latest add button select card badge skeleton dropdown-menu separator alert sonner`
  - Remove any `any` from the generated files
  - If the generated `sonner.tsx` uses `next-themes`, remove that import and the dependency
- [X] T009 Create `PMS-frontend/tsconfig.test.json` (strict, `jsx: react-jsx`, `types: ["vite/client", "node"]`, `@/*` path, includes `tests` and `src`) and add it to `references` in `PMS-frontend/tsconfig.json`
  - Prove it works: put a deliberate type error in a test, see `npx tsc -b --noEmit` fail, then remove the error
- [X] T010 Configure Vitest in `PMS-frontend/vite.config.ts` (`test.environment: 'jsdom'`, automatic JSX, the `@` alias) and remove `import React` and the per-file jsdom comment from `PMS-frontend/tests/app.test.tsx`
  - If the `test` key causes a type conflict between Vitest 3 and Vite 8, use a separate `PMS-frontend/vitest.config.ts` and include it in `PMS-frontend/tsconfig.node.json`
- [X] T011 Add `"typescript/no-explicit-any": "error"` and `"typescript/ban-ts-comment": "error"` to `PMS-frontend/.oxlintrc.json`
  - Prove both rules are active: add a throwaway file with an `any` and a `@ts-ignore`, see `npm run lint` fail on both, then delete the file
  - Turn off `react/only-export-components` for `src/components/ui/**` only, because shadcn files export variants next to components
- [X] T012 Add the scripts `typecheck` (`tsc -b --noEmit`) and `build:mock` (`tsc -b && vite build --mode mock`) to `PMS-frontend/package.json`, and change `demo` to `npm run build:mock && vite preview --port 5173 --strictPort`
- [X] T013 [P] Prepare the backend settings in `PMS-backend/.env.example`, `PMS-backend/docker-compose.prod.yml` and `PMS-backend/requirements-dev.txt`
  - Add `APP_ENV=development` with a comment to `PMS-backend/.env.example`
  - Set `APP_ENV: production` under `environment` in `PMS-backend/docker-compose.prod.yml`, so the deployed API refuses mock identities even if the server's `.env` does not set it (FR-028)
  - Add a pinned `PyYAML` to `PMS-backend/requirements-dev.txt` and install it into the venv
- [X] T014 [P] Stop tracking `PMS-frontend/.env` and ignore it (decision D-016)
  - Add `.env`, `.env.*` and `!.env.example` to `PMS-frontend/.gitignore`
  - Keep a copy of `PMS-frontend/.env` outside the repository first: switching to an older branch that still tracks the file, and back, deletes the local copy
  - Run `git rm --cached .env` in `PMS-frontend/`, which leaves the file on disk
  - Check that `git ls-files` lists only `.env.example`, that `git check-ignore .env` matches, and that `.env` still exists locally
- [X] T015 Create `PMS-frontend/.github/workflows/ci.yml`: on pull requests and pushes to `main`, run `npm ci`, `npx tsc -b --noEmit`, `npm run lint`, `npm test` and `npm run build` on Node 24, with read-only permissions
- [X] T016 [P] Create `PMS-backend/.github/workflows/ci.yml` and make `PMS-backend/.github/workflows/deploy.yml` depend on it
  - `ci.yml` starts on `pull_request` and `workflow_call`, with read-only permissions, on Python 3.12 and without a database: `ruff check .`, `ruff format --check .`, `pytest`
  - It checks out the root repository first (the branch with the same name if it exists, otherwise `main`), then the backend into `PMS-backend/` inside it, so the contract file is found
  - `deploy.yml` keeps its triggers (push to `main`, manual). Add a `checks` job that calls `ci.yml`, let `build` need `checks` and `deploy` need `build`
  - Run `build` and `deploy` only if `github.ref == 'refs/heads/main'`, so a manual run from another branch deploys nothing
  - Change nothing else in the build and deploy steps

**Checkpoint**: All three repositories are on the feature branch. The app boots as a plain title page.
All frontend gates pass and now cover `tests/`, and the CI workflows are in place.

---

## Trimmed plan (decision D-029)

On 2027-01-02 the project owner cut this feature down to what feature 002 needs. Of the 51 tasks still open, **37
remain** and **14 are closed**. IDs have not changed, so some numbers are missing below. The original text is in git
history (commit `3544143`).

- All 37 tasks are in `PMS-frontend`, except the backend gates (T064) and the CI check (T067).
- Types, `GET /me` and the error format come from `specs/002-master-data/contracts/openapi.yaml`, so 002 does not
  have to rewrite them.
- There is no backend for them yet. Tests simulate the answers of `GET /me`.
- The API client has two calls: `health` and `me`.
- The branch is **not merged to `main`**. Feature 002 builds on it, and `main` keeps the legacy demo until 002 has
  working sign-in and master data.

## Phase 2: Foundation (frontend)

- [X] T027 [P] Create `PMS-frontend/src/types/auth.ts` (`Role`, `PermissionCode`, `ApproverLevel`, `LocationType`, `LocationRef`, `UserRef`, `MeAssignment`, `Me`, and the client-only `CurrentUser` with `id`, `display_name` and `roles`) and `PMS-frontend/src/types/api.ts` (`Health`, `Problem`, `ProblemError`), with the names and values of 002's contract
- [X] T028 [P] Create `PMS-frontend/src/config/mockPhase.ts` with `MOCK_AUTH_ENABLED = import.meta.env.MODE !== 'production'` and `MOCK_USER_HEADER = 'X-Mock-User-Id'`. The header name may only be used behind the flag
- [X] T029 Write `PMS-frontend/tests/authStore.test.ts`
  - `signIn`, `signOut` (with and without `'expired'`), `toggleSidebar`, and `setLocation`, which ignores a location that is not allowed
  - `refresh` with a new `/me` answer updates the permissions, and replaces a location that is no longer allowed
  - `signIn` starts with the sidebar collapsed below 768 px and expanded otherwise
  - The saved state has exactly the keys `mockUserId`, `currentUser`, `permissions`, `locationId`, `sidebarCollapsed` and `signOutReason`, and no list of locations (Principle XVI)
- [X] T030 Create `PMS-frontend/src/store/authStore.ts`: `useAuthStore` with Zustand `persist` on `sessionStorage`, key `pms-auth`. Makes T029 pass
- [X] T031 Update `PMS-frontend/tests/client.test.ts`: the client sends the headers given by `getHeaders`; calls `onUnauthorized` on a 401, but not on a 403 and not while signing in; and turns `application/problem+json` into an `ApiError` with `status`, `code`, `message`, `errors` and `requestId`
- [X] T032 Change `PMS-frontend/src/api/client.ts` to `createApiClient(baseUrl, getHeaders, onUnauthorized)`. Makes T031 pass
- [X] T033 Rewrite `PMS-frontend/src/api/index.ts` with the calls `health` and `me` only, keeping `resolveBaseUrl` and `describeError`. A 401 signs out with `'expired'`
- [X] T034 [P] Create `PMS-frontend/src/hooks/useApiQuery.ts`: `useApiQuery(key, load)` returning `{ status, data, error, reload }`, with a test in `PMS-frontend/tests/useApiQuery.test.tsx` for loading, success, error, reload, a new `key`, and a late answer for the previous key
- [X] T035 Write `PMS-frontend/tests/permissions.test.ts`: `hasPermission`, and `firstPermittedPath` with and without `dashboard.view`
- [X] T036 Create `PMS-frontend/src/pages/HomePage.tsx`, with a title and a short text in a shadcn `Card`. Other pages come with their own features
- [X] T037 Create `PMS-frontend/src/routes/routeConfig.ts` (one readonly table, with Home only), `PMS-frontend/src/routes/lazyPage.tsx` (loads a page again after a failed download) and `PMS-frontend/src/lib/permissions.ts`. Makes T035 pass
- [X] T038 Create the guard in `PMS-frontend/src/components/auth/ProtectedRoute.tsx`, and `PMS-frontend/src/components/layout/RouteLoading.tsx` and `PMS-frontend/src/components/layout/RouteErrorBoundary.tsx` (a general message and Retry, no internal details)
- [X] T039 Create `PMS-frontend/src/components/layout/AppLayout.tsx` and the router in `PMS-frontend/src/routes/router.tsx`: `/login`; `/` behind the guard and the layout; errors shown inside the layout; one guarded route for each entry of the table
- [X] T040 Change `PMS-frontend/src/main.tsx` to `RouterProvider` plus the `Toaster`, and delete `PMS-frontend/src/App.tsx` and `PMS-frontend/tests/app.test.tsx`

## Phase 3: User Story 1 - Sign in, choose a location, sign out (Priority: P1)

**Independent Test**: With a simulated `/me`, sign in, change location and sign out.

- [X] T041 [P] [US1] Write `PMS-frontend/tests/login.test.tsx`: a mock user id is typed and sent to `/me`; the requested page opens if permitted, otherwise the first permitted one, or `/no-access`; an unknown id, an unreachable server and an expired session each show a clear message; someone already signed in is sent on
- [X] T043 [US1] Create `PMS-frontend/src/pages/LoginPage.tsx` and the form in `PMS-frontend/src/components/auth/MockSignIn.tsx`, with `input` and `label` added from shadcn/ui
- [X] T044 [P] [US1] Show "Sign-in is not available yet" on `PMS-frontend/src/pages/LoginPage.tsx` in production builds, which must not contain the mock sign-in code
- [X] T045 [US1] Create `PMS-frontend/src/components/layout/LocationSwitcher.tsx`: a shadcn `Select` with the allowed locations that it receives as a prop
- [X] T046 [US1] Create `PMS-frontend/src/components/layout/Header.tsx` (menu button, location, roles, name, sign out) and add it to `PMS-frontend/src/components/layout/AppLayout.tsx`, which loads `/me` once and checks a saved session with it
- [X] T047 [US1] Make `PMS-frontend/tests/login.test.tsx` pass, and write `PMS-frontend/tests/appLayout.test.tsx` for the header, the location switcher, sign-out and a saved session that is no longer valid

## Phase 4: User Story 2 - One guard for every page (Priority: P1)

**Independent Test**: Open pages by address while signed out, signed in, and signed in without the permission.

- [X] T048 [P] [US2] Write `PMS-frontend/tests/protectedRoute.test.tsx`: signed out → `/login` and back again; without the permission → Access Denied, with a link to a permitted page; no permission at all → `/no-access`; unknown address → Not Found inside the layout
- [X] T050 [US2] Create `PMS-frontend/src/pages/AccessDeniedPage.tsx`, `PMS-frontend/src/pages/NotFoundPage.tsx` and `PMS-frontend/src/pages/NoAccessPage.tsx`
- [X] T051 [US2] Show `AccessDeniedPage` in place from `PMS-frontend/src/components/auth/ProtectedRoute.tsx`, and add the `no-access` and `*` routes to `PMS-frontend/src/routes/router.tsx`
- [X] T052 [US2] Make `PMS-frontend/tests/protectedRoute.test.tsx` pass

## Phase 5: User Story 3 - Navigation, loading and errors (Priority: P2)

**Independent Test**: Compare the sidebar with the permissions held, then make a page load slowly and make one fail.

- [X] T053 [P] [US3] Write `PMS-frontend/tests/sidebar.test.tsx`: only permitted links; the current page is marked; an empty state; collapse and expand, kept while signed in
- [X] T054 [P] [US3] Write `PMS-frontend/tests/errorBoundary.test.tsx`: a page that throws, and a page whose download fails, show the error screen inside the layout without internal details, and Retry recovers both; a slow page shows the loading state
- [X] T055 [US3] Create `PMS-frontend/src/components/layout/Sidebar.tsx`. Below 768 px the collapsed sidebar leaves the content readable, and the menu button stays reachable
- [X] T056 [US3] Make `PMS-frontend/tests/sidebar.test.tsx` and `PMS-frontend/tests/errorBoundary.test.tsx` pass

## Phase 6: User Story 4 - Permission-based controls (Priority: P2)

**Independent Test**: Show a control with and without its permission.

- [X] T057 [P] [US4] Write `PMS-frontend/tests/permissionGate.test.tsx`: without the permission the control is absent, not disabled, and it goes away when the permissions change
- [X] T058 [US4] Create `PMS-frontend/src/components/auth/PermissionGate.tsx`
- [X] T060 [US4] Make `PMS-frontend/tests/permissionGate.test.tsx` pass

## Phase 7: Gates

- [X] T061 [P] Write `PMS-frontend/tests/contractTypes.test.ts`: examples of `Me` and `Problem` from 002's contract, checked with `satisfies`
- [X] T062 [P] Update `PMS-frontend/README.md` and `PMS-frontend/.env.example`: the code layout, the scripts and mock sign-in
- [X] T063 Run the frontend gates in `PMS-frontend/package.json`: `npx tsc -b --noEmit` (0 errors), `npm run lint` (0 findings) and `npm test` (all pass)
- [X] T064 Run the backend gates on the existing tests in `PMS-backend/tests/`: `pytest`, `ruff check .` and `ruff format --check .`
- [X] T065 Run `npm run build` in `PMS-frontend/`, and check that `PMS-frontend/dist/` contains no `X-Mock-User-Id` and none of the removed UI libraries
- [ ] T067 (Owner) Push the branch when 002 is ready, confirm that `PMS-frontend/.github/workflows/ci.yml` and `PMS-backend/.github/workflows/ci.yml` pass, and make the checks required on `main` in GitHub

---

## Closed: superseded by feature 002

These 14 tasks are not built. The right-hand column names the task in `specs/002-master-data/tasks.md` that covers the need.

| Closed task | What it was | Covered in 002 by |
| --- | --- | --- |
| T017 | Contract test for this feature's API | T028 |
| T018, T019, T049 | Tests for mock sessions and mock permissions | T024, T026, T031, T032 |
| T020 | `APP_ENV` `development` setting | T018 |
| T021, T022 | Mock data models and seeded permissions | T015, T027, T030 |
| T023 | Mock-only `current_user` | T027 |
| T024, T025, T026 | `/mock/users`, `/mock/locations`, `/session` and the placeholder actions | `/mock/users`: T027. `/session`: T033. The others are not needed |
| T042 | Tests for switching users | Not needed: sign out and in again |
| T059 | Placeholder buttons | Not needed: real screens replace them |
| T066 | Walkthrough with the mock backend | T100 |

---

## Dependencies & Execution Order

- T027, T028 → T029–T030 → T031–T033. T034 stands alone.
- T035–T037 → T038 → T039 → T040.
- US1 → US2 → US3. US4 needs only T030.
- T067 waits for the release check in `specs/002-master-data/tasks.md`.

## Notes

- Commit inside `PMS-frontend`, with the feature number and task IDs in the message (Principle XIV).
- Do not push or merge. `v0-legacy-demo` marks the demo that `main` still runs, in both code repositories.
