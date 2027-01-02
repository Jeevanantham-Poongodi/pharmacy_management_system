# Data Model: Mock Auth & Frontend Foundation

> **Changed on 2027-01-02 (decision D-029).** The mock data in this file is not built. The browser state is:
> `mockUserId`, `currentUser`, `permissions`, `locationId`, `sidebarCollapsed` and `signOutReason`. Everything else
> follows `specs/002-master-data/contracts/openapi.yaml`.

All data is seeded and held in backend memory (Mock Phase). Field names are identical in the
Pydantic models, the TypeScript types and [contracts/openapi.yaml](contracts/openapi.yaml).

## Enumerations

| Name | Values |
| --- | --- |
| PermissionCode | `dashboard.view`, `stock.view`, `indent.view`, `indent.approve`, `dispense.view`, `dispense.post`, `users.manage` |
| RoleName | `admin`, `pharmacist`, `store_keeper`, `ward_nurse`, `hod`, `guest` |
| LocationKind | `store`, `pharmacy`, `ward` |
| ActionStatus | `not_implemented` |

## Location

| Field | Type | Rules |
| --- | --- | --- |
| `id` | string | Unique, stable (e.g. `loc-central-store`) |
| `name` | string | Non-empty |
| `kind` | LocationKind | |
| `hospital_id` | integer | Same for all seeded records (`1`) |

## MockUser

| Field | Type | Rules |
| --- | --- | --- |
| `id` | string | Unique, stable (e.g. `user-ravi`); sent as `X-Mock-User-Id` |
| `display_name` | string | Non-empty |
| `roles` | RoleName[] | At least one; descriptive only, never used for access |
| `permissions` | PermissionCode[] | May be empty (Guest); no duplicates |
| `hospital_id` | integer | `1` |
| `location_ids` | string[] | At least one; each is a seeded `Location.id` |

## Session

Returned by `GET /api/v1/session` for the identified user.

| Field | Type | Rules |
| --- | --- | --- |
| `user` | MockUser | The identified user |
| `locations` | Location[] | The user's allowed locations, in `location_ids` order |

## ActionResult

| Field | Type | Rules |
| --- | --- | --- |
| `action` | string | `indent.approve`, `dispense.post` or `users.manage` |
| `status` | ActionStatus | Always `not_implemented` in this feature |
| `message` | string | Short notice shown to the user |

## Seed data

Locations (all `hospital_id = 1`):

| id | name | kind |
| --- | --- | --- |
| `loc-central-store` | Central Store | store |
| `loc-main-pharmacy` | Main Pharmacy | pharmacy |
| `loc-ward-3` | Ward 3 (General Medicine) | ward |
| `loc-icu` | ICU | ward |
| `loc-ot` | Operation Theatre | ward |

Mock users (all `hospital_id = 1`):

| id | display_name | roles | permissions | location_ids |
| --- | --- | --- | --- | --- |
| `user-asha` | Asha (Admin) | admin | all seven | all five |
| `user-ravi` | Ravi (Chief Pharmacist) | pharmacist | dashboard.view, stock.view, indent.view, indent.approve, dispense.view, dispense.post | loc-main-pharmacy, loc-central-store |
| `user-meena` | Meena (Pharmacist) | pharmacist | dashboard.view, stock.view, dispense.view, dispense.post | loc-main-pharmacy |
| `user-karthik` | Karthik (Store Keeper) | store_keeper | dashboard.view, stock.view, indent.view | loc-central-store |
| `user-priya` | Priya (Ward Nurse) | ward_nurse | dashboard.view, indent.view | loc-ward-3, loc-icu |
| `user-suresh` | Dr. Suresh (HOD) | hod | dashboard.view, indent.view, indent.approve | loc-ward-3 |
| `user-guest` | Guest (No Access) | guest | (none) | loc-main-pharmacy |

## Client-only state (frontend, not in the contract)

### CurrentUser

The part of a `/session` response that the browser remembers.

| Field | Type | Rules |
| --- | --- | --- |
| `id` | string | The `MockUser.id`; sent as `X-Mock-User-Id` |
| `display_name` | string | Shown in the header |
| `roles` | RoleName[] | Shown in the header; never used for access |

### AuthState (Zustand, persisted to sessionStorage)

| Field | Type | Rules |
| --- | --- | --- |
| `currentUser` | CurrentUser \| null | Set only from a `/session` response |
| `permissions` | PermissionCode[] | Copy of the session's `user.permissions`; empty when signed out |
| `locationId` | string \| null | Must be one of the user's allowed locations when it is set |
| `sidebarCollapsed` | boolean | UI preference; starts `true` below 768 px, otherwise `false` |
| `signOutReason` | `'expired'` \| null | Set when a 401 ends the session; cleared on sign-in |

No other keys are persisted. The mock user list, the location list and the current user's allowed
locations are server data: they stay in `useApiQuery` and are never stored here (Principle XVI,
FR-029). Store actions receive the allowed locations as an argument, use them to check or choose
`locationId`, and do not keep them.

### NavigationItem (route table entry)

| Field | Type | Rules |
| --- | --- | --- |
| `path` | string | Unique |
| `label` | string | Shown in the sidebar |
| `permission` | PermissionCode | Required to see the link and open the page |
| `Component` | lazy component | Placeholder page |
| `nav` | boolean | Whether it appears in the sidebar |

## Session state transitions

```text
signed out ──signIn(session, location)──► signed in
signed in ──switchUser(session)──► signed in (new user; location kept if allowed, else first allowed)
signed in ──setLocation(id, allowed ids)──► signed in (new location; ignored if id is not allowed)
signed in ──signOut()──► signed out (signOutReason = null)
signed in ──any 401 from the backend──► signed out (signOutReason = 'expired')
```
