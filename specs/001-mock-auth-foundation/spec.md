# Feature Specification: Mock Auth & Frontend Foundation (Week 2)

**Feature Branch**: `001-mock-auth-foundation`

**Created**: 2026-12-17

**Status**: Draft

**Input**: User description: "Create a feature specification for Week 2: Frontend Foundation,
Role-Based Auth UI, and In-Memory Mock Auth Layer (aligned with Constitution v2.0.0). Core Features
to Specify: 1. Mock Login & Role Switcher Screen: Users select from a seeded set of in-memory mock
users (each with fixed roles, permission codes, and a hospital_id) and pick their current
location/ward. Switching mock users immediately updates active permissions, sends the new mock
user identifier on backend requests, and redirects if the current route is no longer permitted.
Mock login/switcher is strictly scoped to the mock phase and gated from production builds.
2. Shared App Layout & Navigation: Persistent sidebar and top header using React Router
`<Outlet />`, built exclusively with Tailwind CSS and shadcn/ui (removing any MUI/Ant Design
dependencies). Sidebar links dynamically show/hide based on the active user's permission codes.
Dedicated loading fallback (skeleton/spinner) and error boundary screen for route-level failures.
3. Centralized Permission-Based UI & Protected Routes: Every protected route passes through a
single central route guard checking permission codes (not role names), redirecting unauthorized
access to an Access Denied or Login screen. Action buttons (e.g., "Approve Indent", "Dispense
Stock", "Manage Users") render only when the user holds the required permission code.
4. FastAPI In-Memory Mock Auth & Session Layer: Lightweight mock endpoints returning seeded mock
users, their roles/permission codes, and locations, with backend request authorization verifying
the mock user identifier on every call. Acceptance Criteria: `npx tsc -b --noEmit` passes in
`PMS-frontend` with zero errors and zero `any`. Zustand stores only client/UI state (current mock
user, permissions, location, UI toggles)—no server list data. Switching mock users visibly
updates navigation and action buttons without a page reload."

## User Scenarios & Testing *(mandatory)*

### Scope change of 2027-01-02 (decision D-029)

This section overrides the rest of the document where they differ. The feature is cut down to the shared frontend
shell that feature 002 needs. Mock-only parts that 002 would replace at once are not built.

| Requirements | Now |
| --- | --- |
| FR-001 to FR-005, FR-015, FR-024 to FR-026, FR-032 | Not built here. Feature 002 delivers people, access and sign-in in the backend. The health check is unchanged |
| FR-008, FR-009, FR-023 | Changing location stays. Switching to another user is dropped: sign out and in again |
| FR-006 | The sign-in screen takes a mock user id. It does not list the users |
| FR-016 | The header has no switch-user control |
| FR-017 | The sidebar starts with Home. Each later feature adds its own pages |
| FR-022 | Dropped, with the placeholder pages and buttons |
| FR-027 | Types match `specs/002-master-data/contracts/openapi.yaml` |
| FR-029 | The browser also remembers the mock user id |
| FR-007, FR-010 to FR-014, FR-018 to FR-021, FR-028, FR-030, FR-031 | Unchanged |
| SC-002, SC-003 | Dropped. Feature 002 tests access for every role |
| SC-001, SC-004 to SC-007 | Unchanged, checked with simulated answers |

The feature stays on its own branch and is not merged to `main` before feature 002 is ready.

This feature is the foundation every later pharmacy flow builds on. It runs in the
constitution's **Mock Phase**: there is no real sign-in and no database. People act as one of a
fixed set of mock users, so that access control can be built and tested before real sign-in
exists. No pharmacy workflow (indent, dispensing, procurement, expiry, recall) is built here;
those screens appear only as placeholders.

### User Story 1 - Sign in as a mock user and switch roles (Priority: P1)

A developer, tester or demo presenter opens the app and sees a mock sign-in screen listing the
seeded mock users, with each user's name, roles and hospital. They choose a user and one of that
user's allowed locations (store, pharmacy or ward) and enter the app. At any time they can switch
to another mock user or another location from the header. The screen they are on immediately
reflects the new user's access, without the page reloading.

**Why this priority**: Every other story depends on there being a current user. Switching users
quickly is how role-based behaviour is tested and demonstrated in the Mock Phase.

**Independent Test**: Start the app signed out, sign in as each seeded user in turn, switch
between two users with different access, and sign out. Delivers value alone: a team can see who
they are acting as and change it in seconds.

**Acceptance Scenarios**:

1. **Given** the app is open and no one is signed in, **When** the person opens any page,
   **Then** the mock sign-in screen lists every seeded mock user with display name, roles and
   hospital.
2. **Given** the sign-in screen, **When** the person picks a user, **Then** they can choose only
   from that user's allowed locations, and the first allowed location is preselected.
3. **Given** a user and location are chosen, **When** the person confirms, **Then** they land on
   the first page that user may see, and the header shows the user's name, roles and current
   location.
4. **Given** a signed-in user, **When** the person switches to another mock user from the header,
   **Then** the navigation, action buttons and header update within 1 second without a full page
   reload, and every later request to the backend identifies the new user.
5. **Given** a signed-in user on a page the next user may not see, **When** the person switches to
   that next user, **Then** they are taken to the first page the new user may see (or to the
   no-access screen if there is none).
6. **Given** a signed-in user, **When** the person changes location from the header, **Then** the
   header shows the new location, and only that user's allowed locations are offered.
7. **Given** a signed-in user, **When** the person signs out, **Then** they return to the mock
   sign-in screen and no user identity is sent on later requests.

---

### User Story 2 - Central access control for pages and backend requests (Priority: P1)

Every protected page is checked in one central place against the permission codes of the current
user. A person who is not signed in is sent to the mock sign-in screen and, after signing in, is
returned to the page they originally asked for if they may see it. A signed-in person without the
required permission sees an Access Denied screen instead of the page. The backend applies the
same rules: every request must identify a known mock user, and requests that need a permission are
refused without it.

**Why this priority**: Access control is a constitution requirement (Principles V and XVIII) and
the core purpose of this feature. Without the backend check, hiding things in the UI gives no
protection.

**Independent Test**: For each seeded user, open every protected page by direct address and call
each protected backend operation directly; compare the outcome with the permission matrix below.

**Acceptance Scenarios**:

1. **Given** no one is signed in, **When** the person opens a protected page by its address,
   **Then** they are shown the mock sign-in screen, and after signing in as a user who may see that
   page they arrive on it.
2. **Given** a signed-in user without the page's permission, **When** they open that page by its
   address, **Then** they see an Access Denied screen that names no internal details and offers a
   way back to a page they may see.
3. **Given** two users who share a role name but have different permission codes, **When** each
   opens the same page, **Then** access follows the permission codes, not the role name.
4. **Given** a backend request with no mock user identity, or with an identity that does not
   belong to a seeded user, **When** it reaches the backend, **Then** it is refused as
   unauthenticated, using the standard error format.
5. **Given** a backend request from a known user who lacks the operation's permission, **When** it
   reaches the backend, **Then** it is refused as forbidden, using the standard error format.

---

### User Story 3 - Shared layout and permission-driven navigation (Priority: P2)

Once signed in, every page shares one layout: a persistent sidebar with navigation links and a top
header with the current user, location and the switch and sign-out controls. The sidebar shows
only the links the current user may open. While a page is loading, a loading placeholder is shown
in the content area; if a page fails, an error screen with a Retry action appears in the content
area while the sidebar and header keep working.

**Why this priority**: The layout is what every later feature plugs into, but access control and
sign-in must exist first.

**Independent Test**: Sign in as each seeded user and compare the visible sidebar links with the
permission matrix; force a page to load slowly and to fail, and check the placeholder and the
error screen.

**Acceptance Scenarios**:

1. **Given** a signed-in user, **When** any page is shown, **Then** the same sidebar and header
   are present and the current page's link is visibly highlighted.
2. **Given** a signed-in user, **When** the sidebar is shown, **Then** it contains exactly the
   links whose permission the user holds, in a fixed order.
3. **Given** a page that takes time to load, **When** the person opens it, **Then** a loading
   placeholder appears in the content area until the page is ready.
4. **Given** a page that fails while loading or showing, **When** the failure happens, **Then** an
   error screen with a short message and a Retry action replaces the content area only, and the
   person can still use the sidebar and header.
5. **Given** a screen narrower than 768 pixels, **When** the person signs in, **Then** the sidebar
   starts collapsed so the page content is readable, the person can expand and collapse it, and
   that choice is remembered while they stay signed in.

---

### User Story 4 - Permission-gated action buttons (Priority: P2)

Placeholder pages show the action buttons later features will use: "Approve Indent" on the Indents
page, "Dispense Stock" on the Dispensing page and "Manage Users" on the Users page. Each button is
shown only to users who hold its permission code, and disappears or appears immediately when the
current user is switched.

**Why this priority**: It proves the pattern every later feature must follow for actions, but it
has no business behaviour of its own yet.

**Independent Test**: Sign in as users with and without each action's permission, open the
relevant page, and check whether the button is present; switch users while on the page and check
the button updates.

**Acceptance Scenarios**:

1. **Given** a user holding `indent.approve`, **When** they open the Indents page, **Then** the
   "Approve Indent" button is shown; for a user without it, the button is not present at all
   (not merely disabled).
2. **Given** a user on the Dispensing page, **When** the current user is switched to one without
   `dispense.post`, **Then** the "Dispense Stock" button disappears without a page reload.
3. **Given** a user holding the button's permission, **When** they press a placeholder action
   button, **Then** a notice states the action is not available yet; no data changes.

### Edge Cases

- A request carries the identity of a mock user that does not exist (for example after the
  backend's seeded data changed): the backend refuses it as unauthenticated, and the frontend
  signs the person out and returns to the sign-in screen with a short explanation.
- The remembered session refers to a user the backend no longer knows after a backend restart:
  the same sign-out-and-explain behaviour applies.
- A user with no permissions at all signs in: they see a no-access screen in the layout with an
  empty navigation and a way to switch user or sign out; nothing else is reachable.
- The remembered location is not among the newly selected user's allowed locations: the first
  allowed location is selected instead.
- The backend is unreachable on the sign-in screen: the list of users cannot be shown, and the
  screen says the server cannot be reached and offers Retry.
- The person opens the sign-in screen while already signed in: they are taken to the first page
  they may see.
- The person opens an address that matches no page: a Not Found screen is shown inside the layout
  (or the sign-in screen if signed out).
- A production build or production configuration is used: the mock sign-in and switcher are not
  available, and the app does not offer any way to act as a mock user.

## Requirements *(mandatory)*

### Flow and Decision Traceability

- **Approved decision**: this feature is in scope because of decision D-019 in
  `docs/decisions.md`, not because of the flow diagram.
- **Diagram nodes implemented**: none. The Indents and Dispensing pages and their action buttons
  are placeholders for later features (Flow 2, ward indent, and Flow 3, patient dispensing). No
  branch of a flow is decided here, so there is no branch-to-test map; the plan maps every
  requirement to its tests instead.
- **Other decisions relied on**: D-001 (the browser reaches application data only through the
  backend), D-006 (one hospital, scoped by `hospital_id`), D-008 (matching feature branches in
  the three repositories) and D-010 (the diagram is the only business-process reference).

### Functional Requirements

**Mock users and locations (seeded, held in memory)**

- **FR-001**: The system MUST provide a fixed, seeded set of mock users. Each mock user MUST have
  a unique identifier, a display name, one or more role names, a set of permission codes, a
  `hospital_id`, and a non-empty list of allowed locations.
- **FR-002**: The seeded set MUST match the Mock User Matrix below, including one user with no
  permissions.
- **FR-003**: The system MUST provide a fixed, seeded set of locations, each with an identifier, a
  name and a kind (store, pharmacy or ward), all in the same hospital.
- **FR-004**: Permission codes MUST be stable machine-readable codes of the form `area.action`.
  The starting set is: `dashboard.view`, `stock.view`, `indent.view`, `indent.approve`,
  `dispense.view`, `dispense.post`, `users.manage`.
- **FR-005**: Mock users, roles, permissions and locations MUST be held only in the backend's
  memory, not in a database (Constitution, Mock Phase; Principle XIX).

**Sign-in, switching and sign-out**

- **FR-006**: The mock sign-in screen MUST list every seeded mock user with display name, roles
  and hospital, and let the person choose one user and one of that user's allowed locations.
- **FR-007**: After sign-in, every request to the backend MUST identify the current mock user.
- **FR-008**: A signed-in person MUST be able to switch to any other seeded user, and to any of
  the current user's allowed locations, from the header at any time, without a full page reload.
- **FR-009**: After a user switch, if the current page is not permitted for the new user, the
  person MUST be taken to the first permitted page in navigation order, or to the no-access screen
  if there is none.
- **FR-010**: Signing out MUST clear the current user, permissions and location and return to the
  sign-in screen.

**Central access control**

- **FR-011**: Every protected page MUST be checked by one central access check, using a single
  declared list that pairs each page with the permission code it requires.
- **FR-012**: Access decisions in the UI and in the backend MUST be made on permission codes,
  never on role names.
- **FR-013**: A person who is not signed in and opens a protected page MUST be shown the sign-in
  screen, and after signing in MUST be returned to the requested page if the chosen user may see
  it; otherwise to the first permitted page.
- **FR-014**: A signed-in person who lacks a page's permission MUST see an Access Denied screen
  that offers a way back to a permitted page.
- **FR-015**: The backend MUST identify the mock user on every request other than the health
  check and the list of mock users and locations, refusing missing or unknown identities as
  unauthenticated (401) and missing permissions as forbidden (403), using the project's standard
  error format (Principle XII).

**Layout and navigation**

- **FR-016**: All signed-in pages MUST share one layout with a persistent sidebar and a top header
  showing the current user's name, roles and location, a switch-user control, a change-location
  control and a sign-out control.
- **FR-017**: The sidebar MUST show exactly the navigation items whose permission the current user
  holds, in a fixed order: Home (`dashboard.view`), Stock (`stock.view`), Indents
  (`indent.view`), Dispensing (`dispense.view`), Users (`users.manage`).
- **FR-018**: While a page is loading, the content area MUST show a loading placeholder.
- **FR-019**: If a page fails, the content area MUST show an error screen with a short message and
  a Retry action, while the sidebar and header stay usable. Internal error details MUST NOT be
  shown.
- **FR-020**: The sidebar MUST be collapsible, and the collapsed or expanded choice MUST be kept
  while the person stays signed in. On screens narrower than 768 pixels it MUST start collapsed
  after sign-in; on wider screens it MUST start expanded.

**Permission-gated actions**

- **FR-021**: Action controls MUST be rendered only when the current user holds the action's
  permission; for others they MUST NOT be present (hidden, not disabled).
- **FR-022**: The placeholder pages MUST show these actions: "Approve Indent" on Indents
  (`indent.approve`), "Dispense Stock" on Dispensing (`dispense.post`), "Manage Users" on Users
  (`users.manage`). Pressing one MUST only show a "not available yet" notice.
- **FR-023**: Action controls and navigation MUST update immediately when the current user
  changes.

**Backend mock session**

- **FR-024**: The backend MUST provide the list of seeded mock users (with roles, permission
  codes, `hospital_id` and allowed locations) and the list of locations, so the sign-in screen can
  be built.
- **FR-025**: The backend MUST return the current session for the identified user: identity,
  roles, permission codes, `hospital_id` and allowed locations.
- **FR-026**: The backend MUST provide one protected placeholder operation per gated action in
  FR-022, refusing users without the permission (403); these change no data.
- **FR-027**: The shapes of all data exchanged between the frontend and the backend MUST match
  exactly on both sides (Principle XIX).

**Mock Phase safeguards and quality gates**

- **FR-028**: The mock sign-in and user switcher MUST NOT be available in production builds or
  production configuration, and the backend MUST refuse mock identities when running with
  production configuration (Constitution, Mock Phase).
- **FR-029**: Session state kept in the browser MUST be limited to the current user's identity,
  roles, permission codes, current location, UI preferences (such as the sidebar state) and the
  reason for the last sign-out. Data lists fetched from the backend (the mock user list, the
  location list and the current user's allowed locations) MUST NOT be kept in that session state
  (Principle XVI).
- **FR-030**: The frontend MUST pass the project type-check gate with zero errors and contain no
  untyped values (Principles XV and XX).
- **FR-031**: The shared layout and screens MUST use only the project's mandated UI toolkit; the
  previous UI component libraries MUST be removed from the frontend (Principle XVII).
- **FR-032**: The existing health check MUST keep working unchanged.

### Mock User Matrix

| Mock user | Roles | Permission codes | Allowed locations |
| --- | --- | --- | --- |
| Asha (Admin) | admin | all seven codes | all locations |
| Ravi (Chief Pharmacist) | pharmacist | `dashboard.view`, `stock.view`, `indent.view`, `indent.approve`, `dispense.view`, `dispense.post` | Main Pharmacy, Central Store |
| Meena (Pharmacist) | pharmacist | `dashboard.view`, `stock.view`, `dispense.view`, `dispense.post` | Main Pharmacy |
| Karthik (Store Keeper) | store_keeper | `dashboard.view`, `stock.view`, `indent.view` | Central Store |
| Priya (Ward Nurse) | ward_nurse | `dashboard.view`, `indent.view` | Ward 3 (General Medicine), ICU |
| Dr. Suresh (HOD) | hod | `dashboard.view`, `indent.view`, `indent.approve` | Ward 3 (General Medicine) |
| Guest (No Access) | guest | none | Main Pharmacy |

Ravi and Meena share the role name `pharmacist` but have different permission codes; they are the
test pair for FR-012. All users belong to the same seeded hospital. Seeded locations: Central
Store (store), Main Pharmacy (pharmacy), Ward 3 (General Medicine) (ward), ICU (ward), Operation
Theatre (ward).

### Key Entities

- **Mock User**: a seeded person to act as; identifier, display name, roles, permission codes,
  hospital, allowed locations.
- **Role**: a descriptive label for a job (admin, pharmacist, store keeper, ward nurse, HOD,
  guest). Shown to people; never used for access decisions.
- **Permission Code**: an `area.action` code that grants one capability; the only basis for
  access decisions.
- **Location**: a place stock is held or used (store, pharmacy or ward) within the hospital.
- **Mock Session**: the current user and current location for one browser session, plus UI
  preferences.
- **Navigation Item**: a sidebar entry with a label, a target page and the permission code it
  requires.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A tester can sign in as any seeded mock user and reach that user's first page in
  under 15 seconds.
- **SC-002**: After switching the current user, navigation, header and action buttons reflect the
  new user within 1 second, with no full page reload, in 100% of switches between the seeded
  users.
- **SC-003**: For every seeded user and every protected page and backend operation, access
  outcomes match the Mock User Matrix in 100% of cases, both when using the screens and when
  calling the backend directly.
- **SC-004**: The frontend type-check gate reports zero errors and zero untyped values.
- **SC-005**: In a production build and production configuration, no screen or request path
  allows acting as a mock user (0 reachable mock sign-in paths).
- **SC-006**: Every seeded user sees exactly the sidebar items the matrix allows them, and no
  others.
- **SC-007**: When a page fails, the person can recover by Retry or by navigating elsewhere
  without reloading the browser, in 100% of tested failure cases.

## Assumptions

- The mock session survives a browser reload within the same tab and ends on sign-out, when the
  tab is closed, or when the backend no longer knows the user.
- One hospital is served (decision D-006); all mock users and locations belong to it.
- The current location is informational in this feature: it is shown and changeable, but does not
  yet filter any data. Later features use it.
- Home, Stock, Indents, Dispensing and Users are placeholder pages; their real content comes in
  later features.
- Replacing the current frontend UI libraries with the mandated toolkit is in scope, because the
  layout is rebuilt in this feature.
- Real sign-in (Supabase Auth) is on hold for the Mock Phase; the current sign-in-token check is
  replaced by the mock identity check for this phase.
- The permission-code list is a starting set; later features may add codes through their own
  specs.
- Segregation-of-duties rules (Principle V) apply when real approvals exist; this feature only
  ensures each mock user has a distinct identity so those rules can be enforced later.
- Mock sign-ins and user switches are not audited. This is an approved exception for fictional
  users in the Mock Phase, recorded in the plan's Complexity Tracking.
- Out of scope: real pharmacy workflows, data persistence, user administration, audit trail
  entries, and multi-hospital support.
