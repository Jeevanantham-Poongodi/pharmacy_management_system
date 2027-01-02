# UI Contract: Master Data Screens

Screens in scope: C-05, C-D1, C-D2, C-D4, C-D5 from `docs/pms-ui-handoff.md`, and the vendor drawer, which is
not drawn. Data comes from [openapi.yaml](openapi.yaml).

## Routes

| Path | Tab | Permission to see it | Main (blue) button | Drawers |
| --- | --- | --- | --- | --- |
| `/settings/master-data` | – | Any of the four below | – | Goes to the first permitted tab |
| `/settings/master-data/items` | Items | `item.view` | + Add Item | C-D1, C-D2 |
| `/settings/master-data/vendors` | Vendors | `vendor.view` | + Add Vendor | Vendor |
| `/settings/master-data/rate-contracts` | Rate contracts (**Cut-1**) | `contract.view` | + Add Rate Contract | C-D4 |
| `/settings/master-data/locations` | Locations & people (**Cut-2**) | `location.view` | + Add Location | C-D5 |

- The settings gear in the header links to the page. It is hidden when none of the four permissions is held.
- Main buttons appear only with the matching `.manage` permission. People who can only view open the same
  drawer with read-only fields and no main button.

## State in the address (FR-059)

| Parameter | Used on | Example |
| --- | --- | --- |
| `q` | All tabs | `q=morphine` |
| `schedule` | Items | `schedule=narcotic` |
| `status` | Vendors | `status=on_hold` |
| `active` | All tabs; left out when it is `active` | `active=all` |
| `page` | Items, vendors, rate contracts; left out when it is 1 | `page=3` |
| `open` | All tabs: the record in the drawer, or `new`, or `import` | `open=412` |

- Changing the search or a filter removes `page`.
- An unknown value is ignored, with a short notice. A page past the end offers "Go to First Page".

## Drawers

| Drawer | Buttons | Special rules |
| --- | --- | --- |
| C-D1 Item | Add Item or Update Item; Deactivate Item or Reactivate Item | Item code and Controlled are shown, not edited |
| C-D2 Import | Import Items, then Upload Corrected File; Download Error List | Table of row, field and reason |
| Vendor | Add Vendor or Update Vendor; Deactivate Vendor or Reactivate Vendor | GSTIN and PAN are read-only after creation. Help text: "Typed wrongly? Deactivate this vendor and add it again." |
| C-D4 Rate contract | Add Rate Contract or Update Rate Contract; Deactivate Rate Contract | Editing is for `contract.manage` only |
| C-D5 Location | Add Location or Update Location; + Add Person; End Access; Deactivate Location | A pharmacist sees "Set Override" only |

All drawers use `Sheet` with `side="right"`, a fixed header and footer, and scrolling content.

## Errors

| Answer | What the screen does |
| --- | --- |
| 422 with `errors` | Shows each `reason` beside its field, and moves focus to the first one |
| 409 `STALE_RECORD` | Keeps what was typed and offers "Reload Record" |
| Other 409 | Shows `detail` at the top of the drawer |
| 403 | Shows `detail` at the top of the drawer, or the Access Denied screen for a whole page |
| 401 | Signs out and shows "Your session ended" |
| No answer, or 5xx | Shows `detail` with the request ID and "Try Again" |
