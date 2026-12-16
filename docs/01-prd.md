# 01 - CaterPro PRD (MVP)

**Source:** `docs/00-brief.md`, `docs/decisions.md` (Decisions 1-13). **Date:** 2026-12-17. **Market:** Bangladesh, BDT, English UI. **Deadline:** 2026-12-23.

## 1. Goals
| Goal | Why | MVP measure |
|---|---|---|
| G1. Make catering discoverable/bookable online | Customers currently compare/contact manually | Customer can browse packages and submit a request without offline contact |
| G2. Give managers one request-to-payment workflow | Managers track requests/menus/events/payments by hand | Manager can accept/reject, track status, verify sandbox payment in one place |
| G3. Trustworthy booking/payment records | Money/state confusion creates disputes | Booking and payment states are separate; prices snapshotted; money in integer poysha |
| G4. Controlled marketplace onboarding | Low-quality/spam businesses harm trust | Only Admin-approved managers can publish/accept; Admin can suspend |
| G5. MVP-ready launch on free tier | Budget/time constrained | Runs on Vercel free tier + free-tier backend/DB; supports ~500 users, ~100 bookings/month |

## 2. Roles
| Role | Capabilities (MVP) |
|---|---|
| Admin | Approve/suspend Catering Manager accounts; manage users; manage categories; configure commission rate (default 10%); view bookings/payments; mark payout Settled/Unsettled (tracking only). |
| Catering Manager | (After Admin approval) Create/manage fixed-price packages & menus; review requests; accept/reject/cancel with reason; set optional deposit; update booking progress; verify SSLCommerz sandbox payments; view commission/net payout record. |
| Customer | Register/login; browse packages; submit booking request (date, location, guests, notes); cancel allowed requests; pay deposit/full online via SSLCommerz sandbox; track booking/payment status; review after verified Paid. |

## 3. MVP Scope
- **In scope:** Auth (BetterAuth); role-based access; admin approval/suspension; package/catalog browse (category, price, capacity info); fixed-price package booking request; manager accept/reject; booking progress tracking; optional deposit (per booking, manager-set, default off); SSLCommerz **sandbox** online payment; manager payment verification; separate booking/payment states; commission/payout tracking (record + settle flag, no transfer); reviews after verified Paid; BDT integer minor units (poysha); English UI.
- **Pricing rule:** Flat fixed package price. Guest count captured for planning/capacity only (no per-guest charge).
- **Core flow (default):** browse > view fixed-price package > request (date, location, guests, notes) > manager accepts/rejects > `Confirmed` (no payment) > progress > `Completed` > full online payment > manager verifies > `Paid (Verified)` > review.
- **Deposit flow (optional):** if deposit required, customer pays deposit while `Confirmed` (verified deposit recorded); booking stays `Confirmed`; remaining balance paid after `Completed`, then verified.

## 4. Out of Scope (MVP)
- Custom quote revision / negotiated pricing; per-guest pricing.
- Real SSLCommerz production credentials / real money settlement.
- Actual payout/commission money transfer to managers (tracking only).
- Refunds / automated refund processing (no refunds in MVP; deposit collected is not refunded in-app).
- In-app chat, real-time messaging, push notifications.
- Multi-currency, Bengali UI, mobile native apps.
- Advanced availability calendar optimization / overbooking engine beyond basic date-conflict check.
- Admin approval of individual listings (approval is at manager-account level).

## 5. User Stories (Given/When/Then)
| ID | Story | Acceptance (Given/When/Then) |
|---|---|---|
| US-01 | As an Admin, I approve managers so only trusted businesses operate. | **Given** a manager registered and pending approval, **When** Admin approves, **Then** manager can publish packages/accept requests; **Given** unapproved, **When** manager tries to publish/accept, **Then** server denies. |
| US-02 | As an Admin, I suspend users to protect the platform. | **Given** an active user/manager, **When** Admin suspends, **Then** the account cannot perform protected actions and suspended manager packages are not bookable. |
| US-03 | As an Admin, I manage categories and commission rate. | **Given** Admin is authenticated, **When** they create/edit a category or set commission rate (default 10%), **Then** the value is saved and used for package grouping / new payment calculations. |
| US-04 | As a Manager, I create fixed-price packages. | **Given** an approved manager, **When** they create a package with name, category, fixed price (BDT), menu, capacity, deposit-optional setting, **Then** package is saved with integer-poysha price and visible to customers. |
| US-05 | As a Customer, I browse and view a package. | **Given** published packages exist, **When** a customer browses/views a package, **Then** they see fixed price, menu, capacity, location/service info, and reviews (if any). |
| US-06 | As a Customer, I submit a booking request. | **Given** a logged-in customer viewing a published package, **When** they submit date, location, guests, notes, **Then** a request is created as `Pending` with a price snapshot and guests recorded (no price change). |
| US-07 | As a Manager, I accept or reject a request. | **Given** a `Pending` request, **When** manager accepts, **Then** booking becomes `Confirmed`; **When** manager rejects with reason, **Then** booking becomes `Rejected` and customer sees reason. |
| US-08 | As a Customer/Manager, I cancel under allowed rules. | **Given** a `Pending` or `Confirmed` booking before event/work starts, **When** customer cancels (or manager cancels `Confirmed` with reason), **Then** booking becomes `Cancelled`; **When** cancel is attempted after work starts/Completed, **Then** server denies. |
| US-09 | As the system, I expire stale pending requests. | **Given** a `Pending` request with no manager action for 48 hours, **When** expiry job runs, **Then** booking becomes `Expired` and cannot be accepted. |
| US-10 | As a Manager, I track booking progress. | **Given** a `Confirmed` booking, **When** manager marks it in progress then completed, **Then** booking moves `Confirmed -> In Progress -> Completed` and customer can track status. |
| US-11 | As a Customer, I pay online via SSLCommerz sandbox. | **Given** a `Completed` booking (or `Confirmed` with deposit required), **When** customer pays the due amount via SSLCommerz sandbox, **Then** gateway result is recorded as a payment transaction with amount/type (`deposit`/`full`/`balance`) and status `Pending Verification`/gateway-failed. |
| US-12 | As a Manager, I verify payments. | **Given** a sandbox payment marked successful by gateway, **When** manager verifies it, **Then** payment becomes `Verified`; when full due is verified, booking payment state becomes `Paid (Verified)` and commission/net are recorded. |
| US-13 | As an Admin, I track commission/payout settlement. | **Given** a fully verified paid booking, **When** Admin views payout records, **Then** they see gross, commission, manager net (BDT poysha) and can mark payout `Settled`/`Unsettled` (tracking only). |
| US-14 | As a Customer, I review after verified payment. | **Given** my booking is `Paid (Verified)`, **When** I submit one review/rating, **Then** review is saved and shown on the package; **Given** not Paid (Verified), **Then** server denies. |

## 6. Metrics
| Metric | Target (first 30 days post-launch) | How measured |
|---|---|---|
| Activation | >= 60% of registered customers view a package | accounts with package_view / registered customers |
| Request submission | >= 20% of package viewers submit a request | requests / unique package viewers |
| Manager response time | Median < 12h; 90% before 48h expiry | accept/reject timestamp - request timestamp |
| Booking completion | >= 70% of Confirmed bookings reach Completed | completed / confirmed |
| Payment verification time | Median < 24h after successful sandbox payment | verified_at - gateway_success_at |
| Expiry/cancellation rate | Expired < 20% of Pending; cancellations tracked by role/reason | status counts |
| Reliability | 99% successful page loads for core flows on free tier (best effort) | uptime/error monitoring |

## 7. Open Issues / Assumptions
- Default resolutions applied (Decisions 12-13): no `Awaiting Deposit` state; 10% default commission, tracking-only payout. Confirm if business wants different.
- "No refunds in MVP" with optional deposit: deposit may be collected but not refunded in-app; needs business/legal confirmation before production.
- SSLCommerz sandbox requires merchant sandbox credentials and server-side validation of callbacks/IPN.
- Capacity is informational unless manager rejects; no automatic overbooking prevention beyond manager review.
