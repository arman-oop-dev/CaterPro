# 02 - CaterPro SRS (MVP)

**Source:** `docs/01-prd.md`, `docs/decisions.md`. **Scope:** MVP web app (Next.js frontend, Express/MongoDB backend, BetterAuth). Market BD/BDT.

## 1. Functional Requirements
| ID | Requirement | Story | Priority |
|---|---|---|---|
| FR-01 | System shall allow registration/login and role assignment (Admin/Manager/Customer) via BetterAuth. | US-01/05 | Must |
| FR-02 | System shall place new Catering Manager accounts in `Pending Approval`; only Admin can approve/suspend. | US-01/02 | Must |
| FR-03 | Server shall block unapproved/suspended managers from creating/publishing packages or accepting requests. | US-01/02 | Must |
| FR-04 | Admin shall manage categories (create/edit/disable) and commission rate (default 10%, 0-100, integer percent or basis points stored as integer). | US-03 | Must |
| FR-05 | Approved Manager shall CRUD fixed-price packages: name, category, description, menu items, fixed price (BDT poysha int), capacity (guests), service area, deposit-required flag, deposit amount (poysha int) when enabled, published flag. | US-04 | Must |
| FR-06 | System shall show published packages to customers with fixed price, menu, capacity, and reviews. | US-05 | Must |
| FR-07 | Customer shall submit booking request for a published package with event date/time, location, guest count, notes. | US-06 | Must |
| FR-08 | On request creation, system shall snapshot package price, deposit settings, commission-rate basis, package name/menu summary, and store guest count; booking starts `Pending`. | US-06 | Must |
| FR-09 | Manager shall accept (`Pending -> Confirmed`) or reject (`Pending -> Rejected`, reason required) own requests. | US-07 | Must |
| FR-10 | Customer shall cancel own booking when `Pending` or `Confirmed` and event/work not started; Manager shall cancel own `Confirmed` booking with reason (before/at-not-started only as per rule). | US-08 | Must |
| FR-11 | System shall auto-expire `Pending` requests with no manager action after 48 hours. | US-09 | Must |
| FR-12 | Manager shall update booking progress `Confirmed -> In Progress -> Completed`; timestamps recorded. | US-10 | Must |
| FR-13 | System shall create SSLCommerz sandbox payment session for amount due (deposit when deposit-required and unpaid; else full/balance after `Completed`). | US-11 | Must |
| FR-14 | System shall record gateway callback/IPN result as a Payment Transaction (`Pending Verification`/`Failed`/`Gateway Success`) with gateway IDs, amount, type (`deposit`/`balance`/`full`), raw ref. | US-11 | Must |
| FR-15 | Manager shall verify a gateway-successful payment; on verification system marks Payment `Verified` and updates booking payment state. | US-12 | Must |
| FR-16 | When total verified payments cover amount due for a `Completed` booking, system sets booking payment state `Paid (Verified)`, records gross/commission/net (poysha ints), creates payout record `Unsettled`. | US-12/13 | Must |
| FR-17 | Admin shall view payout records and mark `Settled`/`Unsettled` (tracking only). | US-13 | Must |
| FR-18 | Customer shall submit one review (rating 1-5, comment) only for own `Paid (Verified)` booking; one review per booking. | US-14 | Must |
| FR-19 | All state-changing actions shall be server-authorized by role, ownership, and resource state. | All | Must |

## 2. Business Rules
| ID | Rule |
|---|---|
| BR-01 | **Money:** all monetary values stored/processed as integer BDT minor units (poysha). No floating-point money math. |
| BR-02 | **Pricing:** flat fixed package price. `booking.total_price = package.price_snapshot` (guests do not affect price). Guest count must be > 0 and <= package capacity (or manager may reject). |
| BR-03 | **Snapshot:** booking stores price, deposit config, commission rate, package/menu identity at request time; later package edits do not affect existing bookings. |
| BR-04 | **Deposit:** optional per booking, default off. If required: `deposit_amount` fixed in snapshot; due before/while `Confirmed`. Remaining due = `total_price - verified_deposit`. |
| BR-05 | **Commission:** `commission_bdt = round(gross_bdt * rate / 100)` (integer). `manager_net_bdt = gross_bdt - commission_bdt`. Applied to total verified collected (deposit + final). Rate snapshotted per booking. |
| BR-06 | **Expiry:** `Pending` expires at `created_at + 48h` if no accept/reject/cancel. Expired requests are terminal. |
| BR-07 | **Cancellation:** Customer: `Pending` or `Confirmed` only, before event/work starts. Manager: reject `Pending` (reason), or cancel `Confirmed` (reason) before work starts. No cancel after `In Progress`/`Completed` except Admin support action (out of MVP UI, audit logged). |
| BR-08 | **No refunds in MVP:** system does not process refunds. Deposit/full payments recorded as collected; disputes handled offline. |
| BR-09 | **Reviews:** only after booking is `Completed` AND payment state `Paid (Verified)`; one per booking; customer owns booking. |

## 3. States (separate)
### 3.1 Booking Status
| State | Entry | Allowed next | Notes |
|---|---|---|---|
| Pending | Customer submits request | Confirmed, Rejected, Cancelled, Expired | Awaiting manager action (<=48h). |
| Confirmed | Manager accepts | In Progress, Cancelled | Deposit (if any) may be paid while here; booking stays Confirmed. |
| In Progress | Manager starts work | Completed | Event/service underway. |
| Completed | Manager marks done | (terminal for booking) | Enables full/balance payment. |
| Rejected | Manager rejects Pending | terminal | Reason required. |
| Cancelled | Customer/Manager cancels allowed state | terminal | Reason recorded (manager-required). |
| Expired | 48h no action | terminal | System-generated. |

### 3.2 Payment Status (per booking aggregate) / Transaction Status
| Payment (aggregate) | Meaning | Set when |
|---|---|---|
| Not Due | No payable amount currently (Pending/Rejected/Cancelled/Expired; or Confirmed with no deposit) | default / non-payable states |
| Due | Amount payable (deposit due in Confirmed; or balance/full due after Completed) | Confirmed+deposit unpaid, or Completed with unpaid balance |
| Pending Verification | Gateway success received; manager not yet verified | gateway success callback/IPN recorded |
| Partially Paid | Verified deposit received, balance still due | deposit verified, booking not fully settled |
| Paid (Verified) | Total due fully verified | verified payments >= total due |
| Failed | Latest gateway attempt failed/cancelled (no verified funds) | gateway failure/cancel |

| Transaction Status | Meaning |
|---|---|
| Initiated | Session created, gateway not resolved |
| Gateway Success | SSLCommerz sandbox reports success (not yet trusted as verified) |
| Gateway Failed | Failed/cancelled/invalid |
| Verified | Manager confirmed against gateway record; counts toward totals |
| Rejected | Manager rejects mismatched/invalid record; does not count |

## 4. Permissions Matrix
| Action | Admin | Manager (approved) | Manager (unapproved/suspended) | Customer |
|---|---:|---:|---:|---:|
| Approve/suspend manager | Y | N | N | N |
| Manage categories/commission rate | Y | N | N | N |
| Create/edit/publish own package | N | Y | N | N |
| View published packages | Y | Y | Y | Y |
| Submit booking request | N | N | N | Y (logged in) |
| Accept/reject/cancel own booking | N | Y (own) | N | Cancel own (rules) |
| Update progress (own booking) | N | Y | N | N |
| Pay via SSLCommerz sandbox | N | N | N | Y (own booking, due) |
| Verify payment | N | Y (own booking) | N | N |
| View/mark payout settlement | Y | view own | N | N |
| Submit review | N | N | N | Y (own, Paid Verified) |

## 5. Edge Cases
| Case | Expected handling |
|---|---|
| Double-submit request/payment | Idempotency key per request submission and per payment attempt; reject duplicates. |
| Pending expires while manager is reviewing | Server rechecks state on accept; if expired, accept fails with "request expired". |
| Gateway success but callback missing/duplicated | IPN/callback handler idempotent by gateway tran_id; store raw event; manager verifies before Paid. |
| Amount mismatch (tampered/partial gateway) | Transaction recorded as mismatch; cannot be verified for full due; manager rejects. |
| Deposit paid then customer cancels | Booking cancels per rule; deposit remains recorded `Verified` (no refund in MVP); payout/commission still tracked per verified collected amount (flagged for admin review). |
| Manager suspended mid-flow | Cannot accept/update/verify; existing customer-visible data becomes non-bookable; Admin can handle exceptions. |
| Package edited after request | Booking uses snapshot; no change to existing booking totals. |
| Review before Paid (Verified) / duplicate review | Server rejects (403/409). |
| Invalid state transition | Server rejects with 409 and no side effects. |

## 6. Non-Functional (measurable)
| ID | Target |
|---|---|
| NFR-01 | **Load:** support ~500 registered users and ~100 bookings/month (MVP); handle 20 concurrent browsing users / 5 concurrent booking actions without data corruption. |
| NFR-02 | **Performance:** API p95 < 500 ms for read endpoints, < 800 ms for write endpoints under MVP load (excluding external gateway redirect). |
| NFR-03 | **Availability:** best-effort on Vercel/free tiers; no single action loses committed booking/payment record. |
| NFR-04 | **Security:** all protected endpoints server-authorized; BetterAuth sessions; input validation; no secrets in client. |
| NFR-05 | **Data integrity:** monetary values integer poysha; booking/payment state machines enforced server-side; audit fields (`createdAt`, `updatedAt`, actor, reason) for status/payment changes. |
| NFR-06 | **Payments:** SSLCommerz sandbox only; server-side validation of amount/tran_id before verification; store gateway refs. |
| NFR-07 | **Compatibility:** responsive English UI; works on latest Chrome/Edge/Firefox/mobile browsers. |
| NFR-08 | **Observability:** log state transitions, payment callbacks, and auth failures (no secrets/PII in logs). |

## 7. Open Issues
- Deposit-cancel business/legal confirmation (deposit collected, not refunded in-app) — see Decision 12/BR-08.
- Real SSLCommerz production onboarding is post-MVP; sandbox credentials/config needed for dev/test.
- Manager "cancel Confirmed" after deposit but before event: allowed by BR-07; financial handling is manual/offline (no refund).
- No automated overbooking prevention; manager uses capacity/requests to decide.
