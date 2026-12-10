# Software Requirements Specification (SRS)

## 1. Document control

| Field | Value |
|---|---|
| Product | Railway Express Tickets |
| Version | 0.3 (Draft) |
| Date | 2026-12-05 |
| Based on | PRD v0.3, ADR-0001..0007, confirmed planning decisions |
| Status | Draft |
| Revision note | 0.3 records MongoDB Atlas hosting, both apps as separate Vercel projects, the manual 48-hour refund promise, and the formal deferral of the 10-minute hold. |

## 2. Introduction

### 2.1 Purpose

This SRS defines functional and non-functional requirements for the Railway Express Tickets MVP. It is intended for engineering, QA, design, and stakeholders.

### 2.2 Scope

A web-based railway ticket booking system with public search, authenticated booking, SSLCommerz payment, booking history, and role-based administration. Demo/reference positioning unless a lawful inventory partnership exists.

The system has two deployables: a Next.js client and a TypeScript API (ADR-0001). The API owns authentication, authorization, business rules, and all database writes.

### 2.3 Definitions

| Term | Definition |
|---|---|
| Train run | A train on a specific service date/time; owns capacity and counters. |
| Checkout reservation | Internal seat reservation created with a `PENDING_PAYMENT` booking; not a user-facing hold. |
| Reservation TTL | Configurable lifetime of a checkout reservation (default 15 minutes). |
| Booking reference | Unique non-sequential public booking ID. |
| Confirmed | Paid and verified booking. |
| Expired | Reservation ended without verified payment. |
| Paid unfulfilled | Verified payment with no seat available; manual resolution case with a 48-hour refund deadline. |
| Snapshot | Immutable train/fare data copied to booking. |
| Refund / reversal | Manual; paid-unfulfilled cases promise a refund within 48 hours and are settled through the provider dashboard. No automatic money movement in MVP. |

## 3. Overall description

### 3.1 User classes

| Role | Description |
|---|---|
| Guest | Unauthenticated user; can search trains. |
| Passenger | Authenticated user; can book and view own bookings. |
| Operator | Staff role; manages trains/fares and views bookings (read-only). |
| Admin | Full access; manages users/roles, audit log, and manual payment cases. |
| Inspector | Staff role; verifies bookings by reference (read-only). |

### 3.2 Assumptions

| ID | Assumption |
|---|---|
| A1 | Demo/sandbox unless authorised for real sales. |
| A2 | Train data is operator-entered or synthetic and labelled. |
| A3 | No email/OTP/NID verification gate in MVP. |
| A4 | No password reset in MVP. |
| A5 | No seat numbers. |
| A6 | At most one active checkout reservation per user per train run (recommended control). |
| A7 | Booking cutoff at departure. |
| A8 | No passenger service fee. |
| A9 | MongoDB Atlas replica set provides transactional support. |
| A10 | Client and API share one registrable domain (custom subdomains) so cookies are first-party. |
| A11 | Both client and API deploy on Vercel as two separate projects. |
| A12 | MongoDB is hosted on MongoDB Atlas (replica set). |

### 3.3 Constraints

| ID | Constraint |
|---|---|
| C1 | BDT only. |
| C2 | SSLCommerz hosted checkout. |
| C3 | Asia/Dhaka display; UTC storage. |
| C4 | Capacity fixed at 100 per train run. |
| C5 | No manual booking creation. |
| C6 | No cancellation or waitlist; refunds are manual only for paid-unfulfilled bookings; no automatic refund or reversal. |
| C7 | 10-minute user-facing hold is deferred. |
| C8 | Client and API deploy separately; API is the only database writer. |
| C9 | Both client and API deploy on Vercel as separate projects. |
| C10 | User-facing 10-minute hold with countdown and sweep is deferred (FS-01); the internal reservation remains in scope. |

## 4. External interface requirements

### 4.1 User interfaces

| ID | Requirement |
|---|---|
| UI-01 | Responsive web UI (mobile-first). |
| UI-02 | Bangla and English. |
| UI-03 | Accessible forms, errors, focus states, and keyboard navigation. |
| UI-04 | Clear copy that confirmation happens only after verified payment and that refunds are manual. |

### 4.2 Software interfaces

| ID | Interface | Notes |
|---|---|---|
| SI-01 | MongoDB Atlas via the official `mongodb` driver | Primary data store. |
| SI-02 | SSLCommerz hosted checkout + server-side validation/callback | Payment provider. |
| SI-03 | Email provider adapter (Resend default) | Confirmation email delivery. |
| SI-04 | Better Auth (API-owned) | Sessions, password hashing, RBAC integration. |
| SI-05 | Health endpoint | Liveness/readiness for the API. |
| SI-06 | No cron dependency | Reservation expiry is lazy (ADR-0005). |

### 4.3 Communication interfaces

| ID | Requirement |
|---|---|
| CI-01 | HTTPS only. |
| CI-02 | Signed/validated webhook payloads. |
| CI-03 | Structured JSON logs internally. |
| CI-04 | Explicit CORS allowlist; no wildcard with credentials. |

## 5. System features / functional requirements

### 5.1 Search (SRCH)

| ID | Requirement |
|---|---|
| SRCH-01 | System shall allow public search by origin, destination, and Dhaka-local date. |
| SRCH-02 | System shall show train code, name, route, departure, arrival, fare, and seats remaining. |
| SRCH-03 | Seats remaining = 100 - reserved - confirmed, after applying lazy reservation expiry. |
| SRCH-04 | Departed trains shall not be bookable. |
| SRCH-05 | Empty results shall show a clear message. |

### 5.2 Authentication (AUTH)

| ID | Requirement |
|---|---|
| AUTH-01 | System shall register users with unique normalised email and password. |
| AUTH-02 | System shall not require email/OTP/NID verification before booking in MVP. |
| AUTH-03 | System shall hash passwords with a memory-hard KDF and explicit, documented parameters (Argon2id preferred, otherwise tuned scrypt equivalent). |
| AUTH-04 | System shall rate-limit signup/login. |
| AUTH-05 | System shall enforce server-side session auth in the API. |
| AUTH-06 | Password reset is out of scope in MVP. |
| AUTH-07 | System shall rotate the session on login and on privilege change. |
| AUTH-08 | A role change shall take effect in the API authorization check without requiring re-login. |

### 5.3 Booking (BOOK)

| ID | Requirement |
|---|---|
| BOOK-01 | System shall require login before booking. |
| BOOK-02 | System shall accept quantity from 1 to seats remaining. |
| BOOK-03 | System shall require one passenger name per ticket. |
| BOOK-04 | Passenger names shall accept Unicode letters/marks/spaces/hyphens/apostrophes, trimmed, 1-100 chars. |
| BOOK-05 | System shall create the booking and checkout reservation atomically. |
| BOOK-06 | Reservation shall expire at `created_at + CHECKOUT_RESERVATION_TTL` (default 15 minutes). |
| BOOK-07 | System shall prevent availability from dropping below zero. |
| BOOK-08 | System shall store booking snapshot at confirmation. |
| BOOK-09 | System shall mark lapsed reservations as `EXPIRED` and release capacity lazily. |
| BOOK-10 | System shall block new booking after departure. |
| BOOK-11 | System shall not present a user-facing countdown or promise a 10-minute hold. |

### 5.4 Payment (PAY)

| ID | Requirement |
|---|---|
| PAY-01 | System shall initiate SSLCommerz hosted checkout in BDT. |
| PAY-02 | System shall compute amount server-side as fare * quantity. |
| PAY-03 | System shall store provider transaction/session IDs. |
| PAY-04 | System shall confirm booking only after verified gateway success. |
| PAY-05 | System shall treat callbacks as idempotent. |
| PAY-06 | System shall ignore client tampering with amount/status. |
| PAY-07 | Late successful payment after expiry shall attempt an atomic re-reserve; if it fails, the booking becomes `PAID_UNFULFILLED`, a manual case opens with `refundDueAt = now + 48h`, and the passenger is shown "Ticket is not available anymore. Your payment will be refunded within 48 hours." No automatic reversal. |
| PAY-08 | Failed/cancelled payments shall not confirm booking. |
| PAY-09 | System shall not store raw card data. |
| PAY-10 | System shall not call any provider refund/reversal API in the MVP. |

### 5.5 Ticket/notification (TKT)

| ID | Requirement |
|---|---|
| TKT-01 | System shall generate unique booking reference on confirmation. |
| TKT-02 | System shall send one confirmation email per confirmed booking. |
| TKT-03 | Email shall include reference, train details, passenger names, and total paid. |
| TKT-04 | Email failure shall not block confirmation. |
| TKT-05 | System shall allow resend from history. |
| TKT-06 | Booking history is the authoritative ticket record. |

### 5.6 History (HIST)

| ID | Requirement |
|---|---|
| HIST-01 | Passenger shall see only own bookings. |
| HIST-02 | History shall show reference, train details, passengers, total paid, and status. |
| HIST-03 | Status values: Pending, Confirmed, Failed, Expired, Paid unfulfilled. |

### 5.7 Operator (OPS)

| ID | Requirement |
|---|---|
| OPS-01 | Operator shall create/edit train code, name, origin, destination, departure, arrival, fare. |
| OPS-02 | Capacity shall remain 100 and non-editable. |
| OPS-03 | Operator shall soft-deactivate trains. |
| OPS-04 | Operator shall view all bookings read-only. |
| OPS-05 | Operator shall not create manual bookings. |

### 5.8 Admin (ADM)

| ID | Requirement |
|---|---|
| ADM-01 | Admin shall manage users and roles. |
| ADM-02 | Admin shall have operator capabilities. |
| ADM-03 | Admin shall view audit log. |
| ADM-04 | Admin shall review manual payment cases (`PAID_UNFULFILLED`), issue the refund through the provider dashboard, and record the refund reference; the system does not move money automatically. |
| ADM-05 | Admin shall not create manual bookings. |

### 5.9 Inspector (INSP)

| ID | Requirement |
|---|---|
| INSP-01 | Inspector shall lookup booking by reference. |
| INSP-02 | Inspector shall view status, train, date/time, passengers, and quantity. |
| INSP-03 | Inspector shall have read-only access. |
| INSP-04 | Lookups shall be auditable. |

### 5.10 Audit (AUD)

| ID | Requirement |
|---|---|
| AUD-01 | System shall record privileged actions (role changes, train/fare changes, manual payment cases, inspector lookups). |
| AUD-02 | Audit records shall be append-only. |
| AUD-03 | Audit records shall include actor, action, entity, timestamp, and metadata. |

## 6. Data requirements

### 6.1 Entities

| Entity | Key fields |
|---|---|
| User | `_id`, `name`, `email`, `password_hash`, `role`, `created_at` |
| Station | `_id`, `code`, `name` |
| Train | `_id`, `code`, `name`, `origin_station_id`, `destination_station_id`, `capacity=100`, `is_active` |
| TrainRun | `_id`, `train_id`, `departure_at`, `arrival_at`, `fare_paisa`, `available`, `reserved`, `confirmed`, `is_active` |
| Reservation | `_id`, `booking_id`, `train_run_id`, `quantity`, `expires_at`, `status` (`ACTIVE`, `CONSUMED`, `RELEASED`, `EXPIRED`) |
| Booking | `_id`, `reference`, `user_id`, `train_run_id`, `quantity`, `total_paisa`, `currency='BDT'`, `status`, `confirmed_at`, `snapshot_*` fields |
| Ticket | `_id`, `booking_id`, `passenger_name` |
| Payment | `_id`, `booking_id`, `provider`, `provider_txn_id`, `amount_paisa`, `status`, `raw_status`, `created_at` |
| EmailLog | `_id`, `booking_id`, `to_email`, `type`, `status`, `attempts`, `last_error` |
| AuditLog | `_id`, `actor_user_id`, `action`, `entity_type`, `entity_id`, `metadata`, `created_at` |
| ResolutionCase | `_id`, `booking_id`, `payment_id`, `provider_txn_id`, `amount_paisa`, `reason` (`NO_CAPACITY`, `DUPLICATE_CHARGE`, `OTHER`), `status` (`OPEN`, `REFUNDED`, `CLOSED`), `opened_at`, `refund_due_at`, `refunded_at`, `refund_reference`, `resolved_by`, `resolved_at` |

### 6.2 Data rules

| ID | Rule |
|---|---|
| DR-01 | Money in integer poisha. |
| DR-02 | Timestamps UTC in DB. |
| DR-03 | Unique indexes: user email, booking reference, provider transaction ID. |
| DR-04 | References validated by the API; MongoDB does not enforce foreign keys. |
| DR-05 | No hard delete for bookings/payments/audit logs. |
| DR-06 | Inventory invariant: `available + reserved + confirmed = capacity` (100). |
| DR-07 | Reservation/confirmation/release moves are idempotent. |

## 7. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Performance | Search p95 < 1.5s; booking create p95 < 2s under normal load. |
| NFR-02 | Availability | 99.9% monthly target. |
| NFR-03 | Scalability | Load test 1,000 concurrent users; document path to 100k. |
| NFR-04 | Security | OWASP ASVS L2 baseline; TLS; CSRF; secure headers; CORS allowlist. |
| NFR-05 | AuthZ | Server-side RBAC on every protected action; roles re-read per request. |
| NFR-06 | Privacy | Minimal PII; encryption at rest; no PII in logs. |
| NFR-07 | Integrity | Zero oversell; atomic conditional reservation; reconciliation. |
| NFR-08 | Reliability | Idempotent callbacks/emails; retry with backoff. |
| NFR-09 | Accessibility | WCAG 2.2 AA. |
| NFR-10 | Usability | Mobile-first; 3-step booking. |
| NFR-11 | Observability | Structured logs, metrics, alerts. |
| NFR-12 | Backup | RPO <= 15 min, RTO <= 1 h targets. |
| NFR-13 | Localisation | Bangla/English; BDT formatting. |
| NFR-14 | Auth | Sessions first-party; no cross-site cookie dependency. |

## 8. State models

### 8.1 Booking

| Transition | Trigger / condition |
|---|---|
| `PENDING_PAYMENT` -> `CONFIRMED` | Verified payment; reservation valid. |
| `PENDING_PAYMENT` -> `FAILED` | Gateway failure, cancellation, or invalid payment. |
| `PENDING_PAYMENT` -> `EXPIRED` | Reservation TTL passed; seats released lazily. |
| `PENDING_PAYMENT` / `EXPIRED` -> `PAID_UNFULFILLED` | Verified payment; atomic re-reserve failed; case opened with a 48-hour refund deadline. |
| `PAID_UNFULFILLED` -> `CONFIRMED` | Manual ops resolution only (future iteration). |

No other transitions. `CONFIRMED` is terminal in the MVP.

### 8.2 Payment

| Transition | Trigger / condition |
|---|---|
| `INITIATED` -> `SUCCEEDED` | Verified gateway success. |
| `INITIATED` -> `FAILED` | Failed/cancelled/invalid/expired payment. |

No `REVERSED` or `REFUNDED` state in the MVP (ADR-0006).

### 8.3 Email

| Transition | Trigger / condition |
|---|---|
| `QUEUED` -> `SENT` | Provider accepts/sends successfully. |
| `QUEUED` -> `FAILED` | Delivery fails (retryable). |

### 8.4 Reservation

| Transition | Trigger / condition |
|---|---|
| `ACTIVE` -> `CONSUMED` | Payment verified; seats moved to confirmed. |
| `ACTIVE` -> `EXPIRED` | `expires_at` passed; seats released lazily. |
| `ACTIVE` -> `RELEASED` | Booking failed/cancelled before payment. |

## 9. Edge cases

| ID | Edge case |
|---|---|
| EC-01 | Last seat race condition. |
| EC-02 | Reservation expires during gateway redirect. |
| EC-03 | Duplicate callback/webhook replay. |
| EC-04 | Callback arrives before redirect. |
| EC-05 | Gateway timeout/unknown status. |
| EC-06 | Email provider outage. |
| EC-07 | Mistyped account email. |
| EC-08 | Train edited after booking. |
| EC-09 | Train deactivated after booking. |
| EC-10 | Departure passes during pending payment. |
| EC-11 | Midnight/date boundary in Asia/Dhaka. |
| EC-12 | Duplicate passenger names in same booking. |
| EC-13 | Quantity exceeds remaining seats. |
| EC-14 | Reference brute-force/enumeration. |
| EC-15 | Role changed mid-session. |
| EC-16 | Inspector lookup for expired booking. |
| EC-17 | Paid but no seat (`PAID_UNFULFILLED`); 48-hour manual refund promise. |
| EC-18 | User double-clicks pay button. |
| EC-19 | Browser closed after payment. |
| EC-20 | Same user opens multiple checkout sessions. |
| EC-21 | Stale `reserved` counter after a crash between updates. |
| EC-22 | MongoDB transient transaction error during confirmation. |

## 10. Acceptance criteria

| ID | Criterion |
|---|---|
| AC-01 | **Search:** Guest searches and sees results with fare and seats remaining. |
| AC-02 | **Auth gate:** Guest selecting book is prompted to login/register. |
| AC-03 | **Reservation:** Logged-in user starting checkout regenerates availability by the requested quantity, with no user-facing hold promise. |
| AC-04 | **Names:** Booking requires one name per ticket. |
| AC-05 | **No oversell:** Concurrent last-seat attempts allow only one confirmed booking. |
| AC-06 | **Verified confirm:** Only verified SSLCommerz success confirms booking. |
| AC-07 | **Idempotency:** Replayed callback does not double-confirm/double-email. |
| AC-08 | **Expiry:** Expired reservation releases availability lazily. |
| AC-09 | **Late payment:** Late success confirms if re-reserve succeeds, else creates a `PAID_UNFULFILLED` case with a 48-hour refund deadline; no automatic refund is issued. |
| AC-10 | **Email:** Confirmed booking sends one email with required fields. |
| AC-11 | **History:** Passenger sees only own bookings with required fields. |
| AC-12 | **Operator:** Operator can edit train but cannot edit capacity or create bookings. |
| AC-13 | **Admin:** Admin can change roles and action is audited. |
| AC-14 | **Inspector:** Inspector can lookup reference read-only; lookup audited. |
| AC-15 | **Snapshot:** Train edit does not change confirmed booking snapshot. |
| AC-16 | **Split auth:** Session issued by the API is accepted by protected API routes from the client origin; revoked session is rejected. |
| AC-17 | **RBAC freshness:** Role change is enforced without requiring re-login. |
| AC-18 | **No automatic refund path:** No code calls a provider refund API. |
| AC-19 | **Refund promise:** `PAID_UNFULFILLED` shows the 48-hour message and the case exposes `refundDueAt` to admins. |
| AC-20 | **Deferred hold:** No countdown or user-facing 10-minute hold exists; the internal reservation still prevents oversell. |

## 11. Traceability (high level)

| PRD | SRS |
|---|---|
| FR-01 | SRCH-01..05 |
| FR-02 | AUTH-01..08 |
| FR-03 | BOOK-01..11 |
| FR-04 | PAY-01..10 |
| FR-05 | TKT-01..06 |
| FR-06 | HIST-01..03 |
| FR-07 | OPS-01..05 |
| FR-08 | ADM-01..05 |
| FR-09 | INSP-01..04 |

## 12. Open questions

| ID | Question | Default (if unanswered) |
|---|---|---|
| Q-01 | Demo or real sales/legal inventory path? (blocking) | Demo/reference only. |
| Q-02 | No seat numbers or auto-assigned? | None. |
| Q-03 | Per-booking cap? | None + rate limit. |
| Q-04 | Booking cutoff exact rule? | At departure. |
| Q-05 | Password reset in MVP? | No. |
| Q-06 | Manual payment-case owner? | Admin queue, no money movement. |
| Q-07 | Passenger service fee? | None. |
| Q-08 | Can admin edit trains? | Yes. |
| Q-09 | Inspector boarded-status action? | No. |
| Q-10 | Keep separate operator role? | Yes. |
| Q-11 | API host? | Vercel, separate project; region close to Atlas (ADR-0007). |
| Q-12 | Reservation TTL? | 15 minutes, configurable. |
| Q-13 | Domains? | `app.` + `api.` on one registrable domain. |
