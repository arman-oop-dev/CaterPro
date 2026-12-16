# 03 - Architecture (MVP)

**Source:** `docs/02-srs.md`, `docs/01-prd.md`, `docs/decisions.md`. **Scope:** One-repo MVP (Next.js frontend + Express/MongoDB backend). BD/BDT, integer poysha.

## 1. Modules
| Module | Responsibility | Key FR/BR |
|---|---|---|
| Web (Next.js) | English UI, session UX, calls Express API only; holds BetterAuth runtime. | FR-01, NFR-07 |
| Auth/Identity | BetterAuth runs on frontend (Next.js). Issues JWT; Express verifies JWT and resolves user/role/manager status. | FR-01, FR-19 |
| User/Manager Admin | Manager approval/suspension, categories, commission rate, payout tracking. | FR-02/03/04/17 |
| Catalog/Packages | Manager CRUD/publish fixed-price packages; public browse of published packages. | FR-05/06 |
| Booking/State Machine | Request creation, snapshot, accept/reject/cancel/expire/progress; server-enforced transitions. | FR-07..12, BR-03/06/07 |
| Payments (SSLCommerz) | Create sandbox session, record callback/IPN, server-validate gateway result, manager verification, aggregate payment state. | FR-13..16, BR-04/05/08 |
| Commission/Payout | Compute gross/commission/net on fully verified paid+completed booking; payout record `Unsettled/Settled` (tracking only). | FR-16/17, BR-05 |
| Reviews | One review per own `Paid (Verified)` booking. | FR-18, BR-09 |
| Files/Media | Package/menu images uploaded to imgbb (implemented by hand); API stores/validates image URL refs. | FR-05 |
| Audit/Observability | Status/payment audit fields, transition/callback/auth-failure logs (no secrets/PII). | FR-19, NFR-05/08 |

## 2. C4 Diagrams (Mermaid)

### C1 - System Context
```mermaid
C4Context
  title C1 - CaterPro Context
  Person(customer, "Customer", "Browses, requests, pays, reviews")
  Person(manager, "Catering Manager", "Manages packages/bookings, verifies payments")
  Person(admin, "Admin", "Approves managers, config, payout tracking")

  System(caterpro, "CaterPro", "One-repo catering booking platform (Next.js + Express)")
  System_Ext(sslcommerz, "SSLCommerz Sandbox", "Hosted payment + IPN/callback + validation API")
  System_Ext(imgbb, "imgbb", "Image hosting (manual integration)")

  Rel(customer, caterpro, "Uses", "HTTPS")
  Rel(manager, caterpro, "Uses", "HTTPS")
  Rel(admin, caterpro, "Uses", "HTTPS")
  Rel(caterpro, sslcommerz, "Create session / validate / receive IPN", "HTTPS")
  Rel(caterpro, imgbb, "Store image URL refs (upload by hand)", "HTTPS")
```

### C2 - Container
```mermaid
C4Container
  title C2 - CaterPro Containers
  Person(user, "User", "Customer / Manager / Admin")

  Container_Boundary(caterpro, "CaterPro (one repo)") {
    Container(web, "Next.js Web App", "TypeScript/Next.js", "UI; BetterAuth runs here; calls Express only")
    Container(api, "Express API", "Node/Express", "Business logic, RBAC, state machines, payments")
    ContainerDb(db, "MongoDB", "MongoDB", "Users/profiles, packages, bookings, payments, payouts, reviews, audit")
  }

  System_Ext(sslcommerz, "SSLCommerz Sandbox", "Payment gateway")
  System_Ext(imgbb, "imgbb", "Image storage")

  Rel(user, web, "Uses", "HTTPS")
  Rel(web, api, "REST/JSON + Bearer JWT", "HTTPS")
  Rel(api, db, "Reads/writes", "MongoDB driver")
  Rel(api, sslcommerz, "Init/validate; receives callback/IPN", "HTTPS")
  Rel(web, imgbb, "Image upload (manual impl)", "HTTPS")
```

### C3 - Backend Components (Express)
```mermaid
C4Component
  title C3 - Express API Components
  Container_Boundary(api, "Express API") {
    Component(router, "Routes/Controllers", "Express", "HTTP surface, input validation")
    Component(authz, "AuthN/AuthZ Middleware", "JWT verify + RBAC", "Verifies BetterAuth JWT; enforces role/ownership/state")
    Component(adminsvc, "Admin Service", "Service", "Manager approval/suspension, categories, commission, payout settlement")
    Component(pkgsvc, "Package Service", "Service", "Package CRUD/publish, snapshot source")
    Component(booksvc, "Booking Service", "Service", "Create request, snapshot, transitions, expiry, cancel rules")
    Component(paysvc, "Payment Service", "Service", "Session init, amount calc, transaction records, verification, aggregate state")
    Component(webhook, "SSLCommerz Webhook/IPN Handler", "Controller", "Idempotent callback ingest, server-side validation")
    Component(payoutsvc, "Commission/Payout Service", "Service", "Gross/commission/net (poysha) + payout record")
    Component(reviewsvc, "Review Service", "Service", "Paid-verified-only, one-per-booking review")
    Component(filesvc, "File Ref Service", "Service", "Accept/validate imgbb URL refs on packages")
    Component(audit, "Audit/Logger", "Service", "State/payment/audit logs; no secrets/PII")
    Component(repo, "Repositories/Models", "Mongoose/DB", "Persistence, indexes, constraints")
  }

  ContainerDb(db, "MongoDB", "MongoDB")
  System_Ext(sslcommerz, "SSLCommerz Sandbox", "Gateway")

  Rel(router, authz, "Uses")
  Rel(router, adminsvc, "Calls")
  Rel(router, pkgsvc, "Calls")
  Rel(router, booksvc, "Calls")
  Rel(router, paysvc, "Calls")
  Rel(router, webhook, "Routes callbacks")
  Rel(router, reviewsvc, "Calls")
  Rel(booksvc, pkgsvc, "Reads package snapshot")
  Rel(paysvc, booksvc, "Reads booking due/snapshot")
  Rel(paysvc, payoutsvc, "Triggers on fully verified paid")
  Rel(webhook, paysvc, "Records gateway result")
  Rel(paysvc, sslcommerz, "Init/validate")
  Rel(adminsvc, repo, "Uses")
  Rel(pkgsvc, repo, "Uses")
  Rel(booksvc, repo, "Uses")
  Rel(paysvc, repo, "Uses")
  Rel(reviewsvc, repo, "Uses")
  Rel(filesvc, repo, "Uses")
  Rel(repo, db, "Queries")
  Rel(booksvc, audit, "Emits")
  Rel(paysvc, audit, "Emits")
```

## 3. Auth
- **BetterAuth runs on frontend (Next.js).** Frontend handles registration/login/session UX and obtains a BetterAuth JWT for API calls.
- **Next.js -> Express only:** browser/UI calls Express through frontend-controlled API client; no direct browser-to-DB or Next.js-to-DB business-data path.
- **Express trust model:** `Authorization: Bearer <jwt>` verified by Express (BetterAuth JWT verification key/JWKS/secret per config). Express derives trusted identity (`sub`, role, manager approval/suspension status) and loads/links local user record.
- **Authorization (server-side, every protected mutation):** RBAC + resource ownership + resource-state guard (FR-19). Unapproved/suspended managers are blocked from publish/accept/verify/progress (FR-02/03). Client role/IDs are never trusted for authorization.
- **Session/security:** HTTPS only, short-lived JWT, validate `iss/aud/exp`, least-privilege roles, audit auth failures (NFR-04/08).

## 4. Payment (SSLCommerz sandbox)
**Default flow:** `Completed -> full payment -> manager verifies -> Paid (Verified)`. **Deposit flow:** deposit due while `Confirmed` (verified deposit recorded, booking stays `Confirmed`) -> after `Completed` balance due -> verify -> `Paid (Verified)`.

1. **Create session (server):** Customer requests pay for own booking with amount due. Express computes due from booking snapshot (`deposit`/`balance`/`full`), creates SSLCommerz sandbox session with amount (poysha->BDT as gateway requires), stores `PaymentTransaction` (`Initiated`, tran_id, booking_id, type, expected_amount).
2. **Customer pays on gateway:** browser redirected to SSLCommerz sandbox; gateway returns via success/fail/cancel redirect.
3. **Webhook/IPN (server-to-server):** Express receives callback/IPN, records raw ref, and marks transaction `Gateway Success`/`Gateway Failed` **only after server validation**.
4. **Server verification:** for success signals, call SSLCommerz validation API with `val_id`/tran_id; confirm `tran_id`, booking, amount, currency, and sandbox merchant context match expected transaction. Amount mismatch/tamper -> record mismatch, do not verify.
5. **Manager verification (manual, default):** manager reviews gateway-successful transaction for own booking and verifies it; transaction becomes `Verified` (or `Rejected` if invalid). Only verified amounts count.
6. **Aggregate/payment state:** recompute booking payment state from verified totals: `Due` / `Pending Verification` / `Partially Paid` / `Paid (Verified)` / `Failed`. When `Completed` and verified total covers due, set `Paid (Verified)`, compute `commission_bdt = round(gross_bdt * rate/100)`, `manager_net_bdt = gross - commission` (integer poysha), create payout `Unsettled`.
7. **Idempotency:** unique `tran_id` (and gateway event key where available); callback/IPN handler is upsert/dedupe and safe on retries/duplicates; payment-init uses idempotency key per booking+type+amount; state updates are conditional/atomic (no double-apply). Redirect is informational; IPN/validation is source of record.

## 5. Notifications
Not required for MVP (per product decision). No email/SMS/push/in-app notification delivery in this design. Audit logs and booking/payment status APIs provide user-visible state.

## 6. Files
- **Images (packages/menus):** uploaded to imgbb (manual implementation by hand). Frontend/upload flow returns imgbb URL/metadata; Express stores only allowed image URL refs on package records.
- **Server-side controls:** validate URL format/domain allowlist (imgbb), count/size/type constraints as applicable, associate image to manager-owned package, sanitize metadata; no executable uploads or arbitrary file serving from API.
- **Scope note:** "all files/img" for MVP are handled as imgbb image refs; non-image file workflows are out of scope.

## 7. Tradeoffs
| Decision | Benefit | Cost / Mitigation |
|---|---|---|
| Modular monolith Express + Next.js (one repo) | Fast MVP delivery, simple deploy/debug | Clear module boundaries; can split later |
| Next.js calls Express only | Single business-logic surface, consistent authz | Extra network hop; keep API contracts typed |
| BetterAuth on frontend, JWT trusted by Express | Leverages BetterAuth UX; stateless API auth | Key/JWKS rotation and strict JWT validation required |
| MongoDB + app-level invariants | Flexible schema, quick iteration | Strong validation, unique indexes, atomic conditional updates for state/money |
| Manager manual payment verification | Safer for sandbox/MVP; human check on gateway record | Slower settlement; audit trail required |
| Polling/expiry job (no queue) | Simple/free-tier friendly | Expiry may be slightly delayed; accept/recheck on access |
| Payout tracking only | Meets MVP scope | No real transfer/refund automation |
| imgbb manual image handling | Minimal infra | External dependency; store stable refs and validate |

## 8. Top Security Risks & Fixes
| Risk | Fix |
|---|---|
| Cross-user access / IDOR (view/accept/pay/verify/review another user's booking) | Server-side auth on every endpoint: verify BetterAuth JWT, resolve local user, enforce RBAC + ownership (`customer_id`/`manager_id`) + resource-state checks. Never trust client-supplied user/role. Use 403/404 safely, audit denials. |
| Payment tampering (amount/tran_id/booking mismatch, fake success callback) | Server computes amount due from immutable booking snapshot; binds expected amount+type to booking+tran_id. Accept gateway success only after SSLCommerz server-side validation API confirms val_id/tran_id/amount/currency/status. Reject/flag mismatches; only manager-verified, validated transactions affect totals. |
| Duplicate callbacks / double-submit (replayed IPN, repeated pay/cancel/review) | Idempotency keys for create/pay actions; unique DB constraints on `tran_id` and one-review-per-booking; webhook handler upsert by event/tran key; conditional atomic state transitions (`where status == expected`) so retries are no-ops. Log duplicates. |
| Invalid state transitions | Central state machine; reject with 409 and no side effects. |
| Auth/token abuse | HTTPS, short JWT TTL, strict `iss/aud/exp` validation, role/approval recheck from DB for sensitive actions, rate limit auth/payment endpoints. |
| Data leakage / injection | Input schema validation, Mongo query sanitization, least-privilege responses, no secrets/PII in logs, secure env vars. |
