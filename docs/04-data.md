# 04 - Data Model (MVP)

**Source:** `docs/02-srs.md` (FR/BR), `docs/03-architecture.md`. **DB:** MongoDB. **Money:** integer BDT poysha only.

## 1. Mermaid ERD
```mermaid
erDiagram
  USER ||--o| MANAGER_PROFILE : has
  USER ||--o{ PACKAGE : manages
  USER ||--o{ BOOKING : places_as_customer
  USER ||--o{ BOOKING : handles_as_manager
  CATEGORY ||--o{ PACKAGE : categorizes
  PACKAGE ||--o{ BOOKING : requested_for
  BOOKING ||--o{ PAYMENT_TRANSACTION : has
  BOOKING ||--o| PAYOUT_RECORD : settles
  BOOKING ||--o| REVIEW : receives
  BOOKING ||--o{ BOOKING_STATUS_HISTORY : logs
  PAYMENT_TRANSACTION ||--o{ PAYMENT_STATUS_HISTORY : logs
  USER ||--o{ AUDIT_LOG : acts

  USER {
    string _id PK
    string auth_user_id UK "BetterAuth subject"
    string name
    string email UK
    string role "admin|manager|customer"
    string status "active|suspended"
    datetime created_at
  }

  MANAGER_PROFILE {
    string _id PK
    string user_id FK UK
    string business_name
    string approval_status "pending|approved|suspended"
    string approved_by_admin_id FK
    datetime approved_at
    string suspension_reason
  }

  CATEGORY {
    string _id PK
    string name UK
    string slug UK
    bool is_active
    string created_by_admin_id FK
  }

  PLATFORM_CONFIG {
    string _id PK
    int commission_rate_bps "default 1000 = 10%, 0-10000"
    string updated_by_admin_id FK
    datetime updated_at
  }

  PACKAGE {
    string _id PK
    string manager_id FK
    string category_id FK
    string name
    string description
    string[] menu_items
    int price_bdt_poysha
    int capacity_guests
    string service_area
    bool deposit_required
    int deposit_amount_bdt_poysha "0 when not required"
    bool is_published
    string[] image_urls "imgbb URLs (manual)"
    string status "draft|published|disabled"
  }

  BOOKING {
    string _id PK
    string customer_id FK
    string manager_id FK
    string package_id FK
    string booking_status "Pending|Confirmed|In Progress|Completed|Rejected|Cancelled|Expired"
    string payment_status "Not Due|Due|Pending Verification|Partially Paid|Paid (Verified)|Failed"
    datetime event_at
    string event_location
    int guest_count
    string notes
    string package_name_snapshot
    string[] menu_snapshot
    int total_price_bdt_poysha
    bool deposit_required_snapshot
    int deposit_amount_bdt_poysha_snapshot
    int commission_rate_bps_snapshot
    int verified_deposit_bdt_poysha
    int verified_total_bdt_poysha
    datetime expires_at "created_at + 48h"
    string cancel_reason
    datetime accepted_at
    datetime started_at
    datetime completed_at
  }

  PAYMENT_TRANSACTION {
    string _id PK
    string booking_id FK
    string customer_id FK
    string type "deposit|balance|full"
    int amount_bdt_poysha
    string currency "BDT"
    string status "Initiated|Gateway Success|Gateway Failed|Verified|Rejected"
    string tran_id UK "merchant/gateway tran id"
    string val_id
    string gateway_session_id
    string gateway_status_raw
    object gateway_payload_raw
    string idempotency_key UK
    string verified_by_manager_id FK
    datetime verified_at
    string mismatch_reason
  }

  PAYOUT_RECORD {
    string _id PK
    string booking_id FK UK
    string manager_id FK
    int gross_bdt_poysha
    int commission_bdt_poysha
    int manager_net_bdt_poysha
    string status "Unsettled|Settled"
    string settled_by_admin_id FK
    datetime settled_at
  }

  REVIEW {
    string _id PK
    string booking_id FK UK "one per booking"
    string package_id FK
    string customer_id FK
    int rating "1-5"
    string comment
    datetime created_at
  }

  BOOKING_STATUS_HISTORY {
    string _id PK
    string booking_id FK
    string from_status
    string to_status
    string actor_user_id FK
    string reason
    datetime created_at
  }

  PAYMENT_STATUS_HISTORY {
    string _id PK
    string payment_transaction_id FK
    string booking_id FK
    string from_status
    string to_status
    string actor_user_id FK
    string reason
    datetime created_at
  }

  AUDIT_LOG {
    string _id PK
    string actor_user_id FK
    string action
    string entity_type
    string entity_id
    object metadata_safe "no secrets/PII"
    datetime created_at
  }
```

## 2. Constraints
| Area | Constraint |
|---|---|
| Money | All money fields are integer poysha (`>= 0`). No floats. `commission_bdt_poysha = round(gross_bdt_poysha * commission_rate_bps_snapshot / 10000)`. `manager_net = gross - commission`. |
| Identity/roles | `USER.auth_user_id` unique; `role` enum `admin/manager/customer`; `status` enum `active/suspended`. Manager-only actions require `MANAGER_PROFILE.approval_status == approved` and user not suspended. |
| Manager profile | One profile per manager user (`user_id` unique). `approval_status` enum `pending/approved/suspended`. |
| Category | `name`/`slug` unique. Disabled categories cannot be used for new published packages (existing snapshots unaffected). |
| Package | `price_bdt_poysha > 0`, `capacity_guests > 0`. If `deposit_required=false`, `deposit_amount_bdt_poysha=0`; if true, `0 < deposit_amount_bdt_poysha <= price_bdt_poysha`. `is_published` only when manager approved and required fields valid. `image_urls` must be validated imgbb URLs. |
| Booking snapshot | Immutable snapshot fields: `package_name_snapshot`, `menu_snapshot`, `total_price_bdt_poysha`, `deposit_required_snapshot`, `deposit_amount_bdt_poysha_snapshot`, `commission_rate_bps_snapshot`, `manager_id`, `package_id`. Package edits never mutate existing bookings (BR-03). |
| Booking validity | `guest_count > 0` and `<=` package capacity at request time. `event_at` required. `expires_at = created_at + 48h` for Pending. `total_price_bdt_poysha == package.price snapshot` (BR-02). |
| Booking state machine | Allowed only: `Pending -> Confirmed|Rejected|Cancelled|Expired`; `Confirmed -> In Progress|Cancelled`; `In Progress -> Completed`. Terminal: Rejected/Cancelled/Expired/Completed (for booking status). Reject requires reason; manager cancel requires reason (BR-07). No cancel after In Progress/Completed. |
| Payment state | Aggregate is derived from verified transactions + booking status. Only `Verified` transactions count toward totals. `Paid (Verified)` only when booking `Completed` and `verified_total_bdt_poysha >= total_price_bdt_poysha` (or equivalent due logic incl. deposit). `Partially Paid` only for verified deposit with remaining due. |
| Payment transaction | `tran_id` unique. `amount_bdt_poysha > 0`. `type` enum `deposit|balance|full`. `status` enum `Initiated|Gateway Success|Gateway Failed|Verified|Rejected`. Verify allowed only from `Gateway Success` for matching booking/amount/currency; amount mismatch cannot be verified (record `mismatch_reason`). |
| Idempotency | Unique `idempotency_key` per payment-init/request action; duplicate callbacks/events for same `tran_id` are no-ops (upsert). Conditional updates enforce expected current state. |
| Payout | One payout per booking (`booking_id` unique). Created only when fully verified paid + completed. Gross equals verified collected amount; commission/net stored as integer poysha snapshot. Status `Unsettled|Settled` (tracking only). |
| Review | One review per booking (`booking_id` unique). Allowed only when reviewer owns booking and booking is `Completed` AND `Paid (Verified)` (FR-18/BR-09). `rating` integer 1-5. |
| Audit | Status/payment transitions append history rows with actor/reason/timestamp. Logs/audit metadata must exclude secrets/PII (NFR-08). |

## 3. Indexes
| Collection | Index | Purpose |
|---|---|---|
| `users` | `auth_user_id` unique; `email` unique; `{role,status}` | JWT identity lookup, login/admin lists |
| `manager_profiles` | `user_id` unique; `{approval_status}` | Approval gate checks/admin queue |
| `categories` | `slug` unique; `{is_active,name}` | Admin manage / public filter |
| `packages` | `{is_published,category_id,price_bdt_poysha}`; `{manager_id,created_at}`; text/name index (optional) | Public browse/filter; manager dashboard |
| `bookings` | `{customer_id,created_at}`; `{manager_id,booking_status,created_at}`; `{booking_status,expires_at}`; `{package_id}` | Customer/manager views, expiry job, conflict checks |
| `payment_transactions` | `tran_id` unique; `idempotency_key` unique (sparse); `{booking_id,created_at}`; `{booking_id,status}` | IPN idempotency, booking payment history, verification queue |
| `payout_records` | `booking_id` unique; `{manager_id,status,created_at}`; `{status,created_at}` | Payout tracking/admin settle view |
| `reviews` | `booking_id` unique; `{package_id,created_at}`; `{customer_id,created_at}` | One-per-booking enforcement, package review list |
| `booking_status_history` | `{booking_id,created_at}` | Audit timeline |
| `payment_status_history` | `{payment_transaction_id,created_at}`; `{booking_id,created_at}` | Payment audit |
| `audit_logs` | `{entity_type,entity_id,created_at}`; `{actor_user_id,created_at}` | Support/observability |

## 4. State Notes (data-level)
- Booking status and payment status are separate fields (SRS 3.1/3.2).
- Expiry job sets `Pending` + `expires_at <= now` -> `Expired` (idempotent conditional update); accept/reject rechecks current state.
- Verified totals (`verified_deposit_bdt_poysha`, `verified_total_bdt_poysha`) are updated transactionally/atomically when a transaction becomes `Verified`.