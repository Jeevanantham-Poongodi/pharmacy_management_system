# Data Model: Master Data Foundation

Twelve tables. Field names match [contracts/openapi.yaml](contracts/openapi.yaml). Rules come from
[spec.md](spec.md).

## Table names

The brief uses singular names. The constitution requires plural table names, so the plan sets these:

| Brief | Table | Brief | Table |
| --- | --- | --- | --- |
| `item` | `items` | `reorder_param` | `reorder_params` |
| `formulary_alternative` | `formulary_alternatives` | `approval_rule` | `approval_rules` |
| `vendor` | `vendors` | `app_user` | `app_users` |
| `vendor_item` | `vendor_items` | `role_assignment` | `role_assignments` |
| `rate_contract` | `rate_contracts` | `doc_sequence` | `doc_sequences` |
| `location` | `locations` | `audit_log` | `audit_logs` |

## Rules for every table

- `id bigint generated always as identity` and `hospital_id integer not null`.
- Links between tables include `hospital_id`, for example `(hospital_id, item_id)`, so a record cannot point to
  another hospital's record. Row Level Security does not check links, so this is needed.
- `version integer`, raised by 1 on each change, on every table that a PATCH changes directly.
- Allowed values are `text` with a CHECK, not PostgreSQL enums, which are harder to change later.
- No row is deleted. Row Level Security is on. See [plan.md](plan.md#database-security).

## items

| Column | Type | Rules |
| --- | --- | --- |
| `item_code` | text | `ITM-` and a sequence number of at least 5 digits. Unique. Never changes |
| `generic_name`, `strength`, `dosage_form` | text | Required |
| `brand_name`, `manufacturer`, `therapeutic_class` | text | Optional |
| `category` | text | `medicine`, `iv_fluid`, `surgical_consumable`, `implant`, `reagent`, `nutrition` |
| `formulary_status` | text | `formulary`, `restricted_formulary`, `non_formulary` |
| `schedule` | text | `otc`, `h`, `h1`, `x`, `narcotic`, `psychotropic` |
| `is_controlled` | boolean | **Generated** from `schedule` (ADR 7). Cannot be written |
| `is_high_alert`, `is_lasa` | boolean | Default false |
| `storage_condition` | text | `room_temp`, `cold_2_8`, `frozen`, `protect_light` |
| `purchase_uom`, `issue_uom` | text | Required |
| `units_per_purchase_uom` | integer | Above 0 |
| `pack_integrity_rule` | text | `part_pack_allowed`, `sealed_only`, or empty |
| `hsn_code` | text | 4, 6 or 8 digits |
| `gst_rate` | numeric(5,2) | 0 to 100 |
| `mrp_per_pack` | numeric(14,2) | 0 or more, optional |
| `pricing_basis` | text | Optional. Rules come with feature 008 |
| `min_shelf_life_percent` | numeric(5,2) | Default 75. The shorter of this and the months applies |
| `min_shelf_life_months` | integer | Default 12 |
| `is_vendor_returnable` | boolean | Default false |
| `vendor_return_window_days` | integer | Above 0. Required when returnable |
| `is_active` | boolean | Default true |
| `identity_key` | text | **Generated**: name, strength, form, brand and manufacturer in small letters with single spaces. Unique in the hospital (FR-015) |

## formulary_alternatives

`item_id`, `alternative_item_id`, `is_active`. Unique pair, and an item cannot be its own alternative. The
domain layer checks that the item is non-formulary. Only active alternatives on the formulary are returned.

## vendors

| Column | Type | Rules |
| --- | --- | --- |
| `vendor_code` | text | `VEN-` and a sequence number. Unique |
| `legal_name`, `address`, `notice_email` | text | Required |
| `trade_name` | text | Optional |
| `gstin` | text | 15 characters in capitals, with a correct check digit. Unique in the hospital, including deactivated vendors. A trigger refuses a change |
| `pan` | text | Equal to characters 3 to 12 of the GSTIN. A trigger refuses a change |
| `drug_licences` | jsonb | 1 to 10 of `{ number, expires_on }` |
| `contacts` | jsonb | 1 to 10 of `{ name, phone, email }` |
| `payment_terms_days`, `payment_terms_from` | integer, text | From `grn_date` or `invoice_date` |
| `return_window_days`, `return_settlement` | integer, text | Optional. `credit` or `replacement` |
| `status` | text | `active`, `on_hold`, `blacklisted` |
| `is_active` | boolean | Default true |

**PAN rule**: unique among vendors that are active records or blacklisted:

```sql
create unique index vendors_pan_in_use on vendors (hospital_id, pan) where is_active or status = 'blacklisted';
```

This makes the approved fallback work (deactivate, then create again with the right GSTIN), and stops a
blacklisted vendor from returning under a new record.

## vendor_items

`vendor_id`, `item_id`, `is_active`. Unique pair.

## rate_contracts

| Column | Type | Rules |
| --- | --- | --- |
| `contract_number` | text | Unique for the vendor. Fixed |
| `vendor_id`, `item_id` | bigint | Fixed. The item must be on the vendor's approved list |
| `units_per_pack` | integer | Above 0 |
| `valid_from`, `valid_to` | date | `valid_to` is not before `valid_from`. Both days are included |
| `base_rate` | numeric(14,4) | Above 0, per pack |
| `discount_percent`, `gst_percent` | numeric(5,2) | 0 to 100 |
| `min_order_packs`, `max_order_packs` | numeric(14,3) | Above 0. The maximum is not below the minimum |
| `lead_time_days` | integer | 0 or more |
| `ceiling_value` | numeric(14,2) | Above 0 |
| `is_active` | boolean | Default true |

Calculated, not stored: `landed_cost_per_issue_unit` and `is_valid_today`.

## locations

| Column | Type | Rules |
| --- | --- | --- |
| `code` | text | 1 to 10 capitals, digits or hyphens. A quarantine gets `{code}-Q`. Unique. Fixed |
| `name`, `cost_centre` | text | Name is required |
| `type` | text | `central_store`, `pharmacy`, `ward`, `ot`, `icu`, `quarantine`. Fixed |
| `parent_id` | bigint | Empty only for `central_store` |
| `storage_zones` | text[] | `room_temp`, `cold_chain`, `controlled_cabinet` |
| `is_active` | boolean | Default true |

| Type | Allowed parent |
| --- | --- |
| `central_store` | None |
| `pharmacy` | `central_store` |
| `ward`, `ot`, `icu` | `pharmacy` |
| `quarantine` | Any type except `quarantine`. One for each store |

## reorder_params

One row for each item at each location. Quantities are numeric(14,3) in issue units, 0 or more, and optional.

- `reorder_level`, `safety_stock`, `max_stock_level`, `par_level`
- `abc_class`: `A`, `B`, `C`. `ved_class`: `vital`, `essential`, `desirable`
- `override_value`, `override_reason`, `override_until`: all three are set, or none is

Calculated: `effective_reorder_level` is the override while today is on or before `override_until`, then
`reorder_level`. A quarantine location has no reorder values.

## approval_rules

`document_type`, `measured_per`, `above_amount`, `up_to_amount` (empty means no limit), `required_levels`,
`is_retrospective`, `is_active`. Loaded by setup with the 10 rows of the spec's Approval Rules table. See
[ADR 3](../../docs/decisions/ADR-003-approver-level-and-value-bands.md).

## app_users

`auth_subject` (unique: the Supabase user id, or the mock user id in `local` and `test`), `display_name`,
`is_active`. Created by the setup script, not through the API.

## role_assignments

| Column | Type | Rules |
| --- | --- | --- |
| `user_id` | bigint | Fixed |
| `role` | text | The 17 roles in the contract. Fixed |
| `location_id` | bigint | Fixed. Empty means all locations |
| `approver_level` | text | Optional. The 8 levels of ADR 3 |
| `starts_at`, `ends_at` | timestamptz | Active from `starts_at` until just before `ends_at` |

- All locations is required for `pms_admin` and `auditor`, and allowed for `chief_pharmacist`,
  `purchase_officer`, `finance_approver`, `accounts_payable` and `drug_committee`.
- One open assignment for the same person, role and location.
- At least one `pms_admin` assignment without an end must remain. The check locks those rows first, so two
  administrators cannot end each other's access at the same moment.

## doc_sequences

`prefix` (2 to 5 capitals), `location_id`, `fy_start_year`, `last_number` (1 to 999999). Unique for prefix,
location and year. The financial year runs from 1 April to 31 March in the hospital's time zone, and 2026
is shown as `2026-27`. A trigger refuses a lower or equal `last_number`, and any change to the other columns.

## audit_logs

| Column | Type | Rules |
| --- | --- | --- |
| `occurred_at` | timestamptz | Database time |
| `actor_user_id`, `actor_name`, `actor_role`, `actor_location_id` | | Who, and the assignment they used. The name is `setup` for the setup script |
| `device`, `request_id` | text | Browser and device text from the request, and the request ID |
| `action` | text | `create`, `change`, `deactivate`, `reactivate`, `end`, `refused` |
| `record_type`, `record_id` | text, bigint | |
| `field`, `old_value`, `new_value` | text, jsonb | One row for each changed field. For `create`, one row holds the whole record |
| `reason` | text | Required for a reorder override |

Insert and read only. Triggers refuse UPDATE, DELETE and TRUNCATE for every role.

## Changes of state

```text
item, rate contract, location:  active ◄──► inactive
vendor record (is_active):      active ◄──► inactive     reactivating checks GSTIN and PAN again
vendor status:                  active ◄──► on_hold ◄──► blacklisted ◄──► active
role assignment:                open ──► ended           final; create a new one to restore access
reorder override:               none ──► set ──► expired after override_until, or removed
```
