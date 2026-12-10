# Product Requirements Document (PRD)

## 1. Document control

| Field | Value |
|---|---|
| Product | Railway Express Tickets |
| Version | 0.3 (Draft) |
| Date | 2026-12-05 |
| Status | Planning approved for documentation |
| Positioning | Demo/reference implementation unless a lawful inventory partnership exists. Not affiliated with Bangladesh Railway. |
| Revision note | 0.3 records the manual 48-hour refund promise for paid-unfulfilled bookings, confirms MongoDB Atlas hosting, and confirms both client and API deploy as separate Vercel projects. |

## 2. Summary

Railway Express Tickets is a production-minded web app for intercity rail booking.

**MVP proof point:** a trustworthy booking flow with public search, login to book, availability-based checkout with an internal seat reservation, verified SSLCommerz payment in BDT, one confirmation email, and booking history. The MVP also provides operator/admin/inspector tools with strict RBAC and auditability.

There is **no user-facing timed hold** in this iteration. Seats are reserved internally at checkout so the last seat cannot be sold twice; the 10-minute hold UX is formally deferred (`docs/requirements/deferred-scope.md`, FS-01).

If a verified payment cannot be matched to a seat, the passenger sees: **"Ticket is not available anymore. Your payment will be refunded within 48 hours."** The refund is manual, not automatic (ADR-0006).

## 3. Problem

| Problem | Impact |
|---|---|
| Scarce seats and peak-time failures | Passengers cannot complete bookings reliably. |
| Unclear ticket/payment status | Users lose trust when payment and confirmation are ambiguous. |
| Fairness and reliability pain points in existing channels | The MVP must optimize for clarity, correctness, and zero oversell. |

## 4. Goals and non-goals

### 4.1 Goals

| ID | Goal |
|---|---|
| G1 | Complete search -> book -> pay in under 3 minutes. |
| G2 | Never oversell seats. |
| G3 | Confirm only on verified payment. |
| G4 | Make booking status and ticket proof unambiguous. |
| G5 | Enable operators/admins/inspectors to perform role-specific tasks safely. |

### 4.2 Non-goals (MVP)

| ID | Non-goal |
|---|---|
| NG-01 | Real Bangladesh Railway (BR) inventory integration/scraping. |
| NG-02 | Cancellation, refunds, automatic reversals, waitlist. Refunds are manual, promised within 48 hours for paid-unfulfilled bookings, and automated in a future iteration. |
| NG-03 | Seat classes, seat maps, seat selection. |
| NG-04 | Manual booking creation. |
| NG-05 | NID/OTP/email verification gate. |
| NG-06 | Password reset. |
| NG-07 | Native apps, loyalty, dynamic pricing. |
| NG-08 | A user-facing 10-minute hold with a countdown (deferred). |

## 5. Users and roles

| Role | Core need | Access |
|---|---|---|
| Guest | Find trains | Search only |
| Passenger | Book and prove ticket | Own bookings |
| Operator | Manage trains/fares | Train CRUD (capacity fixed), all bookings read-only |
| Admin | Control system | Full access, users/roles, audit, manual payment cases |
| Inspector | Verify passenger | Booking lookup read-only |

**Personas:** Rahima (Eid migrant), Tanvir (frequent traveller), Nusrat (books for family), Farhan (operator), Shirin (inspector), Adnan (admin). See `docs/product-discovery/user-personas.md`.

## 6. User journeys

### 6.1 Passenger journey

1. Search by origin, destination, and date (public).
2. View trains, times, fare, and seats remaining.
3. Select train and quantity.
4. Log in or register.
5. Enter one passenger name per ticket.
6. Review total (BDT).
7. Start checkout and pay via SSLCommerz.
8. System confirms only after verified payment.
9. Return to confirmation page.
10. Receive one confirmation email.
11. View booking in history.

### 6.2 Operator journey

1. Log in.
2. Create/edit/deactivate train (capacity fixed at 100).
3. View bookings (read-only).

### 6.3 Inspector journey

1. Log in.
2. Enter booking reference.
3. View status, train, date/time, passenger names, and quantity.
4. Perform no modification actions.

### 6.4 Admin journey

1. Manage users and roles.
2. View audit log.
3. Review manual payment cases (paid but unfulfilled).

## 7. Functional requirements (MVP)

### 7.1 FR-01 Search

| ID | Requirement |
|---|---|
| FR-01.1 | Public search by origin, destination, and date. |
| FR-01.2 | Show train code/name, route, departure, arrival, fare (BDT), and seats remaining. |
| FR-01.3 | Hide/disable departed trains for booking. |

### 7.2 FR-02 Accounts

| ID | Requirement |
|---|---|
| FR-02.1 | Register/login with email + password. |
| FR-02.2 | No verification gate in MVP. |
| FR-02.3 | Email normalised and unique. |
| FR-02.4 | Rate-limit auth endpoints. |
| FR-02.5 | Server-side sessions and roles; the client never authorizes. |

### 7.3 FR-03 Booking

| ID | Requirement |
|---|---|
| FR-03.1 | Login required. |
| FR-03.2 | Select quantity (>=1 and <= seats remaining). |
| FR-03.3 | Collect one passenger name per ticket. |
| FR-03.4 | Account holder may book for others. |
| FR-03.5 | Create booking and an internal checkout reservation atomically. |
| FR-03.6 | Block booking after departure. |
| FR-03.7 | No user-facing timed hold in this iteration. |

### 7.4 FR-04 Payment

| ID | Requirement |
|---|---|
| FR-04.1 | SSLCommerz hosted checkout. |
| FR-04.2 | Standard methods enabled by merchant account. |
| FR-04.3 | Server computes payable amount. |
| FR-04.4 | Confirm only via verified server-side gateway result. |
| FR-04.5 | Idempotent callback handling. |
| FR-04.6 | No automatic refund or reversal; a paid-unfulfilled booking is refunded manually within 48 hours. |

### 7.5 FR-05 Confirmation and ticket

| ID | Requirement |
|---|---|
| FR-05.1 | Confirmed booking gets unique reference. |
| FR-05.2 | One confirmation email to account holder. |
| FR-05.3 | Email includes reference, train details, passenger names, and total paid. |
| FR-05.4 | Email failure does not block confirmation; retry/log. |

### 7.6 FR-06 Booking history

| ID | Requirement |
|---|---|
| FR-06.1 | Passenger sees own bookings only. |
| FR-06.2 | Fields: reference, train details, passengers, total paid, status. |
| FR-06.3 | Statuses: Pending, Confirmed, Failed, Expired, Paid unfulfilled. |

### 7.7 FR-07 Operator

| ID | Requirement |
|---|---|
| FR-07.1 | Create/edit train: code, name, origin, destination, departure, arrival, fare. |
| FR-07.2 | Capacity fixed at 100, non-editable. |
| FR-07.3 | Soft deactivate train. |
| FR-07.4 | View bookings read-only. |

### 7.8 FR-08 Admin

| ID | Requirement |
|---|---|
| FR-08.1 | Full access. |
| FR-08.2 | Manage users and roles. |
| FR-08.3 | View audit log. |
| FR-08.4 | Review manual payment cases and record refunds issued within the 48-hour deadline. |

### 7.9 FR-09 Inspector

| ID | Requirement |
|---|---|
| FR-09.1 | Lookup by booking reference. |
| FR-09.2 | Read-only verification view. |

## 8. Business rules

| ID | Rule |
|---|---|
| BR-01 | `available = 100 - reserved - confirmed` per train run. |
| BR-02 | Checkout reservation TTL is configurable (default 15 minutes) and is not a user-facing hold. |
| BR-03 | No oversell; reservations are atomic and conditional. |
| BR-04 | Fixed fare per train; total = fare * quantity. |
| BR-05 | BDT integer poisha. |
| BR-06 | Confirmation only on verified payment. |
| BR-07 | One name per ticket. |
| BR-08 | No manual bookings. |
| BR-09 | No cancellation or waitlist; refunds are manual only for paid-unfulfilled bookings (48-hour promise); no automatic refunds. |
| BR-10 | Late paid + no seat => `PAID_UNFULFILLED` manual case; passenger sees "Ticket is not available anymore. Your payment will be refunded within 48 hours."; no automatic reversal. |
| BR-11 | Booking snapshot immutable after confirmation. |
| BR-12 | Asia/Dhaka display, UTC storage. |
| BR-13 | Email is copy; history is authoritative. |

## 9. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Performance | Search p95 < 1.5s; booking p95 < 2s. |
| NFR-02 | Availability | 99.9% target. |
| NFR-03 | Security | OWASP ASVS L2 baseline, RBAC server-side, no secrets in repo. |
| NFR-04 | Privacy | Minimal PII, encrypted at rest, no PII logs. |
| NFR-05 | Accessibility | WCAG 2.2 AA. |
| NFR-06 | Reliability | Idempotent payments/emails, zero oversell. |
| NFR-07 | Observability | Structured logs, metrics, alerts. |
| NFR-08 | Localisation | Bangla/English, BDT formatting. |
| NFR-09 | Integrity | Mongo inventory reconciliation: available + reserved + confirmed = 100. |

## 10. Edge cases

See SRS §9 for full list.

| ID | Critical edge case |
|---|---|
| EC-01 | Concurrent last-seat booking. |
| EC-02 | Reservation expires during payment. |
| EC-03 | Duplicate webhooks. |
| EC-04 | Email failure. |
| EC-05 | Train edit after confirmation. |
| EC-06 | Mistyped account email. |
| EC-07 | Reference enumeration. |
| EC-08 | Paid but no seat (`PAID_UNFULFILLED`). |

## 11. Metrics

| Metric | Target |
|---|---|
| Checkout->paid conversion | >=80% |
| Payment success | >=95% |
| Oversell incidents | 0 |
| `PAID_UNFULFILLED` incidents | 0 in sandbox; alert on any |
| Paid-unfulfilled refunds within 48h | 100% of cases |
| Ticket email delivered | <2 min, >=98% |
| Search p95 | <1.5s |
| Support contacts/1000 bookings | <20 |

## 12. Release criteria

| ID | Criterion |
|---|---|
| RC-01 | All MVP acceptance criteria pass. |
| RC-02 | Concurrency test proves no oversell. |
| RC-03 | SSLCommerz sandbox end-to-end passes. |
| RC-04 | RBAC tests pass for Guest/Passenger/Operator/Admin/Inspector. |
| RC-05 | Audit log records privileged actions. |
| RC-06 | No secrets committed. |
| RC-07 | No automatic refund/reversal code path exists. |
| RC-08 | Paid-unfulfilled bookings show the 48-hour refund message and track `refundDueAt`. |

## 13. Open questions

| ID | Question | Default (if unanswered) |
|---|---|---|
| Q-01 | Demo or real sales/legal inventory path? (blocking) | Demo/reference only. |
| Q-02 | Seat numbers none or auto-assigned? | None. |
| Q-03 | Per-booking cap? | None + rate limit. |
| Q-04 | Booking cutoff at departure? | Yes. |
| Q-05 | Password reset? | No. |
| Q-06 | Manual payment-case owner? | Admin queue, no money movement. |
| Q-07 | Passenger service fee? | None. |
| Q-08 | Admin can manage trains? | Yes. |
| Q-09 | Inspector can mark boarded? | No. |
| Q-10 | Keep operator role separate from admin? | Yes. |
| Q-11 | API host and domains? | Both apps on Vercel; custom `app.`/`api.` subdomains (ADR-0007). |
| Q-12 | Reservation TTL value? | 15 minutes, configurable. |
