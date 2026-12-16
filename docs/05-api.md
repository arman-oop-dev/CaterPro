# 05 - API (MVP)

**Source:** `docs/02-srs.md`, `docs/03-architecture.md`, `docs/04-data.md`. **Style:** REST JSON, Express. **Base:** `/api/v1`. **Auth:** BetterAuth JWT from frontend as `Authorization: Bearer <jwt>`. Express verifies JWT and enforces role + ownership + resource-state on every protected endpoint.

## 1. Conventions
- **Roles:** `admin`, `manager` (approved unless noted), `customer`. `public` = no auth.
- **Money:** integer BDT poysha in requests/responses.
- **IDs:** Mongo ObjectId strings.
- **Errors (common):** `400` validation, `401` unauthenticated/invalid JWT, `403` forbidden (role/ownership/approval/suspended), `404` not found, `409` invalid state/conflict/duplicate/idempotency replay, `422` business rule violation (e.g., amount mismatch), `500` server/gateway integration error.
- **Idempotency:** clients send `Idempotency-Key` for create/pay actions; server stores key+result and returns same outcome for safe retries. Webhook/IPN is deduped by `tran_id`/event key.
- **Pagination:** `?page&limit` -> `{ data, page, limit, total }` (where listed).

## 2. Endpoint Table
| Endpoint | Role | Request | Response | Errors |
|---|---|---|---|---|
| `GET /health` | public | - | `200 { status:"ok" }` | `500` |
| `GET /auth/me` | authenticated | Bearer JWT | `200 { user:{id,role,status,managerApprovalStatus?} }` | `401` |
| `POST /admin/managers/:userId/approve` | admin | `{ approved:true }` | `200 { manager:{userId,approvalStatus,approvedAt} }` | `400,401,403,404,409` |
| `POST /admin/managers/:userId/suspend` | admin | `{ reason }` | `200 { manager:{userId,approvalStatus,reason} }` | `400,401,403,404,409` |
| `GET /admin/managers` | admin | `?status=pending|approved|suspended&page&limit` | `200 paged manager list` | `401,403` |
| `POST /admin/categories` | admin | `{ name, slug?, isActive? }` | `201 { category }` | `400,401,403,409` |
| `PATCH /admin/categories/:id` | admin | `{ name?, isActive? }` | `200 { category }` | `400,401,403,404,409` |
| `GET /categories` | public | `?active=true` | `200 { categories:[...] }` | `400` |
| `GET /admin/config/commission` | admin | - | `200 { commissionRateBps }` | `401,403` |
| `PUT /admin/config/commission` | admin | `{ commissionRateBps }` (0-10000 int) | `200 { commissionRateBps, updatedAt }` | `400,401,403` |
| `POST /manager/packages` | manager (approved) | `{ name,categoryId,description,menuItems[],priceBdtPoysha,capacityGuests,serviceArea,depositRequired,depositAmountBdtPoysha?,imageUrls[],isPublished? }` | `201 { package }` | `400,401,403,422` |
| `PATCH /manager/packages/:id` | manager (owner, approved) | partial package fields | `200 { package }` | `400,401,403,404,409` |
| `POST /manager/packages/:id/publish` | manager (owner, approved) | `{ isPublished:true|false }` | `200 { package:{id,isPublished} }` | `400,401,403,404,409` |
| `GET /manager/packages` | manager (owner) | `?page&limit` | `200 paged own packages` | `401,403` |
| `GET /packages` | public | `?categoryId&minPrice&maxPrice&capacity&page&limit` | `200 paged published packages` | `400` |
| `GET /packages/:id` | public | - | `200 { package, reviewsSummary }` | `404` |
| `POST /bookings` | customer | `Idempotency-Key`; `{ packageId,eventAt,eventLocation,guestCount,notes? }` | `201 { booking }` (Pending, snapshot fields) | `400,401,403,404,409,422` |
| `GET /bookings/my` | customer | `?status&page&limit` | `200 paged own bookings` | `401,403` |
| `GET /manager/bookings` | manager | `?status&page&limit` | `200 paged own-manager bookings` | `401,403` |
| `GET /bookings/:id` | customer/manager owner, admin | - | `200 { booking, paymentSummary }` | `401,403,404` |
| `POST /manager/bookings/:id/accept` | manager (owner, approved) | - | `200 { booking:{id,status:"Confirmed"} }` | `401,403,404,409` (expired/invalid) |
| `POST /manager/bookings/:id/reject` | manager (owner, approved) | `{ reason }` | `200 { booking:{id,status:"Rejected",reason} }` | `400,401,403,404,409` |
| `POST /bookings/:id/cancel` | customer owner or manager owner (approved) | `{ reason? }` (manager reason required) | `200 { booking:{id,status:"Cancelled"} }` | `400,401,403,404,409` |
| `POST /manager/bookings/:id/progress` | manager (owner, approved) | `{ status:"In Progress"|"Completed" }` | `200 { booking:{id,status,timestamps} }` | `400,401,403,404,409` |
| `POST /bookings/:id/payments/sslcommerz/session` | customer (owner) | `Idempotency-Key`; `{ type:"deposit"|"balance"|"full" }` | `201 { paymentTransactionId, tranId, gatewayUrl, amountBdtPoysha }` | `400,401,403,404,409,422` |
| `POST /payments/sslcommerz/ipn` | SSLCommerz (server callback) | gateway payload (`tran_id,val_id,status,...`) | `200 { received:true }` (idempotent) | `400,409,422` (invalid sig/amount mismatch recorded) |
| `POST /payments/sslcommerz/success` | gateway redirect (public) | gateway payload | `302/200` redirect to frontend result page; no trust for settlement | `400` |
| `POST /payments/sslcommerz/fail` | gateway redirect (public) | gateway payload | `302/200` redirect to frontend result page | `400` |
| `POST /payments/sslcommerz/cancel` | gateway redirect (public) | gateway payload | `302/200` redirect to frontend result page | `400` |
| `GET /bookings/:id/payments` | customer/manager owner, admin | - | `200 { transactions:[...], summary }` | `401,403,404` |
| `POST /manager/payments/:transactionId/verify` | manager (owner, approved) | `{ approve:true|false, reason? }` | `200 { transaction, bookingPaymentStatus, payout? }` | `400,401,403,404,409,422` |
| `GET /manager/payouts` | manager (owner) | `?status&page&limit` | `200 paged own payouts` | `401,403` |
| `GET /admin/payouts` | admin | `?status&managerId&page&limit` | `200 paged payouts` | `401,403` |
| `PATCH /admin/payouts/:id` | admin | `{ status:"Settled"|"Unsettled" }` | `200 { payout }` | `400,401,403,404,409` |
| `POST /bookings/:id/review` | customer (owner) | `{ rating, comment }` | `201 { review }` | `400,401,403,404,409` |
| `GET /packages/:id/reviews` | public | `?page&limit` | `200 paged reviews + summary` | `404` |
| `POST /admin/bookings/:id/expire` (internal/admin ops) | admin/system job token | `{ reason? }` (optional internal trigger) | `200 { booking:{id,status:"Expired"} }` | `401,403,404,409` |

## 3. Key Request/Response Notes
- **Booking create response:** includes immutable snapshot (`totalPriceBdtPoysha`, `depositRequiredSnapshot`, `depositAmountBdtPoyshaSnapshot`, `commissionRateBpsSnapshot`, package/menu snapshot, `expiresAt`).
- **Payment session:** server selects amount due: deposit if `Confirmed` + deposit required + deposit not verified; balance/full if `Completed` and remaining due > 0. Reject if not payable (`409/422`).
- **IPN handler:** validates with SSLCommerz validation API; updates/creates transaction by `tran_id` idempotently; never marks booking `Paid (Verified)` directly (manager verification required by default).
- **Verify payment:** allowed only for own booking, transaction `Gateway Success`, amount/currency/tran match. On approve -> transaction `Verified`, recompute aggregate; on reject -> `Rejected` with reason.
- **Review:** server enforces booking owner + `Completed` + `Paid (Verified)` + unique booking review.

## 4. State/Rule Enforcement (server-side)
- Booking transitions follow SRS 3.1 exactly; invalid transitions -> `409` no side effects.
- Expiry: system job/scheduled task marks Pending past 48h as `Expired`; accept endpoint also rechecks and rejects expired.
- Cancellation: customer only `Pending/Confirmed` before work start; manager reject `Pending` or cancel `Confirmed` before start with reason.
- AuthZ: every protected route checks JWT, local user status, role, manager approval (where required), and resource ownership.

## 5. Uncovered Requirement IDs
| ID | Status | Note |
|---|---|---|
| FR-01 | Partial (API-side) | API consumes/verifies BetterAuth JWT (`/auth/me`); registration/login/role-assignment UX is BetterAuth/frontend responsibility, not an Express endpoint. |
| FR-02..FR-19 | Covered | Mapped to admin/manager/package/booking/payment/payout/review endpoints above. |
| BR-01..BR-09 | Covered | Enforced by booking/payment/review business rules and data constraints. |
| NFR-01 | Not covered by API | Load/concurrency target; requires load testing/capacity planning. |
| NFR-02 | Not covered by API | Latency target; requires perf budgets/monitoring. |
| NFR-03 | Not covered by API | Availability/deploy target (Vercel/free-tier ops concern). |
| NFR-04 | Partial | AuthZ/validation endpoints exist; secret management, HTTPS, secure config are deployment/code practices. |
| NFR-05 | Covered | Status/payment history + audit endpoints/data model support integrity/audit fields. |
| NFR-06 | Covered | SSLCommerz sandbox session/IPN/validation/verification flow covered. |
| NFR-07 | Not covered by API | Responsive English UI/browser compatibility (frontend concern). |
| NFR-08 | Partial | Audit/log events specified; actual log pipeline/redaction/monitoring setup is implementation/ops. |

**No uncovered functional FR IDs.** Uncovered/partial items are mainly NFR/ops/frontend concerns (FR-01 login UI is BetterAuth/frontend).