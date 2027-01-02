# UI Contract: Routes and Permissions

> **Changed on 2027-01-02 (decision D-029).** Only these routes are built: `/login`, `/dashboard` (Home),
> `/no-access` and Not Found. Home is the only sidebar link. The list of expected sidebars is history.

The route table in `PMS-frontend/src/routes/routeConfig.ts` is the single source for protected
pages, sidebar links and their order (FR-011, FR-017). Access is decided by permission code only.

## Protected pages (sidebar order)

| Order | Path | Label | Required permission | Action buttons (permission) |
| --- | --- | --- | --- | --- |
| 1 | `/dashboard` | Home | `dashboard.view` | none |
| 2 | `/stock` | Stock | `stock.view` | none |
| 3 | `/indents` | Indents | `indent.view` | Approve Indent (`indent.approve`) |
| 4 | `/dispensing` | Dispensing | `dispense.view` | Dispense Stock (`dispense.post`) |
| 5 | `/users` | Users | `users.manage` | Manage Users (`users.manage`) |

## Other routes

| Path | Who | Shows |
| --- | --- | --- |
| `/login` | Anyone | Mock sign-in; `MockAuthDisabledPage` in production builds; signed-in users are redirected to their first permitted page |
| `/` | Signed in | Redirect to the first permitted page in the order above, or `/no-access` |
| `/access-denied` | Signed in | Access Denied screen (also rendered in place by the guard) |
| `/no-access` | Signed in | No-access screen for users without any page permission |
| `*` | Signed in | Not Found screen inside the layout (signed out → `/login`) |

## Expected sidebar per seeded user

| User | Sidebar links | First page after sign-in |
| --- | --- | --- |
| Asha (Admin) | Home, Stock, Indents, Dispensing, Users | `/dashboard` |
| Ravi (Chief Pharmacist) | Home, Stock, Indents, Dispensing | `/dashboard` |
| Meena (Pharmacist) | Home, Stock, Dispensing | `/dashboard` |
| Karthik (Store Keeper) | Home, Stock, Indents | `/dashboard` |
| Priya (Ward Nurse) | Home, Indents | `/dashboard` |
| Dr. Suresh (HOD) | Home, Indents | `/dashboard` |
| Guest (No Access) | none | `/no-access` |

## Guard behaviour

| Situation | Result |
| --- | --- |
| Signed out, opens a protected path | `/login`, then back to that path if the chosen user may see it |
| Signed in, opens a path without its permission | Access Denied screen with a link to the first permitted page |
| User switched while on a page the new user may not see | Navigate to the new user's first permitted page, or `/no-access` |
| Any backend 401 | Sign out; `/login` shows "Your session ended" |
