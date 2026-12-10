# User Flows — Railway Express Tickets

## 1. Document control

| Field | Value |
|---|---|
| Date | 2026-12-05 |
| Version | 0.3 (Draft) |
| Status | Draft (derived from approved planning docs) |
| Sources | `AGENTS.md`, `docs/requirements/PRD.md`, `docs/requirements/SRS.md`, `docs/adr/` |
| Rule | No new requirements or business rules added. Flows reflect approved MVP documentation. |

## 2. Scope notes

| ID | Note |
|---|---|
| UF-N01 | MVP is demo/reference only (no real BR inventory integration). |
| UF-N02 | Public search is available without login; booking requires login. |
| UF-N03 | Capacity is fixed at 100 seats per train run; no seat classes/numbers. |
| UF-N04 | There is **no user-facing timed hold** in this iteration. Checkout creates an internal reservation with a configurable TTL (default 15 minutes). The 10-minute hold is formally deferred (`deferred-scope.md` FS-01). |
| UF-N05 | Payment is SSLCommerz hosted checkout (BDT). Booking is confirmed only after a verified server-side payment result. |
| UF-N06 | There are **no automatic refunds or reversals**. Paid-but-unfulfilled bookings become manual cases and the passenger sees: "Ticket is not available anymore. Your payment will be refunded within 48 hours." |
| UF-N07 | Booking history is the authoritative ticket record; email is a courtesy copy. |
| UF-N08 | The client and API are deployed separately; the API owns sessions, RBAC, and all writes. |

## 3. Roles

| Role | Primary flow |
|---|---|
| Guest | Search trains |
| Passenger | Register/login, book, pay, view history |
| Operator | Manage trains/fares, view bookings (read-only) |
| Admin | Manage users/roles, audit, manual payment cases |
| Inspector | Lookup booking by reference (read-only) |

## 4. Passenger flow (search -> book -> pay)

```mermaid
flowchart TD
    A([Guest: search trains]) --> B["View trains, fare, seats remaining"]
    B --> C{Logged in?}
    C -- No --> D[Login / register]
    C -- Yes --> E["Select train and quantity"]
    D --> E
    E --> F["Enter one passenger name per ticket"]
    F --> G["Review total in BDT"]
    G --> H["Start checkout: booking + internal reservation"]
    H --> I["SSLCommerz hosted checkout"]
    I --> J{"Server-verified payment?"}
    J -- No --> K["Booking FAILED or EXPIRED; seats released"]
    J -- Yes --> L{"Reservation valid or re-reserve succeeds?"}
    L -- Yes --> M["Booking CONFIRMED: reference + snapshot"]
    L -- No --> N["PAID_UNFULFILLED: show 48-hour refund message; manual case"]
    M --> O["One confirmation email"]
    M --> P["Booking history is authoritative"]

    classDef person fill:#eef6ff,stroke:#4a7dbd,stroke-width:1px;
    classDef system fill:#f6f8fa,stroke:#6e7781,stroke-width:1px;
    classDef bad fill:#fff1f0,stroke:#cf222e,stroke-width:1px;
    class A,D person;
    class B,E,F,G,H,I,J,L,M,O,P system;
    class K,N bad;
```

### 4.1 Passenger steps (text)

| Step | Actor | Action | System outcome |
|---|---|---|---|
| P-01 | Guest | Searches by origin, destination, date | Shows matching trains with fare and seats remaining |
| P-02 | Guest | Selects train and quantity | Proceeds to booking |
| P-03 | Guest/Passenger | Logs in or registers | API session established (first-party cookie) |
| P-04 | Passenger | Enters one passenger name per ticket | Names validated |
| P-05 | Passenger | Reviews total (BDT) and starts checkout | Booking `PENDING_PAYMENT` + internal reservation created atomically |
| P-06 | Passenger | Pays via SSLCommerz | Gateway processes payment |
| P-07 | System | Verifies gateway result server-side | Only verified success confirms booking |
| P-08 | System | Confirms booking | Seats move reserved -> confirmed; reference and snapshot stored |
| P-09 | System | Sends confirmation email | One email with required fields; failure logged/retried |
| P-10 | Passenger | Opens booking history | Sees own booking (reference, train, passengers, total paid, status) |
| P-11 | System | Paid but no seat | Booking `PAID_UNFULFILLED`; passenger sees the 48-hour refund message; manual case opened with `refundDueAt`; no automatic refund |

## 5. Booking/payment state flow

### 5.1 Booking states

```mermaid
stateDiagram-v2
    state "PENDING_PAYMENT" as BPending
    state "CONFIRMED" as BConfirmed
    state "FAILED" as BFailed
    state "EXPIRED" as BExpired
    state "PAID_UNFULFILLED" as BPaidUnfulfilled

    [*] --> BPending: checkout + reservation
    BPending --> BConfirmed: verified payment
    BPending --> BFailed: gateway failure / cancel
    BPending --> BExpired: reservation TTL
    BPending --> BPaidUnfulfilled: paid, re-reserve failed
    BExpired --> BPaidUnfulfilled: late paid, re-reserve failed
    BExpired --> BConfirmed: late paid, re-reserve succeeds
    BPaidUnfulfilled --> BConfirmed: manual resolution (future)
    BConfirmed --> [*]
    BFailed --> [*]
    BExpired --> [*]
```

| Entity | Allowed states / transitions |
|---|---|
| Booking | `PENDING_PAYMENT -> CONFIRMED / FAILED / EXPIRED / PAID_UNFULFILLED`; `EXPIRED -> CONFIRMED` only via successful re-reserve; `PAID_UNFULFILLED -> CONFIRMED` only by manual resolution. `CONFIRMED` is terminal. |

### 5.2 Payment and reservation states

```mermaid
stateDiagram-v2
    state "Payment INITIATED" as PInit
    state "Payment SUCCEEDED" as POk
    state "Payment FAILED" as PFail
    state "Reservation ACTIVE" as RActive
    state "Reservation CONSUMED" as RConsumed
    state "Reservation EXPIRED" as RExpired
    state "Reservation RELEASED" as RReleased

    [*] --> PInit: checkout
    PInit --> POk: verified
    PInit --> PFail: failed / cancelled
    POk --> [*]
    PFail --> [*]

    [*] --> RActive: booking created
    RActive --> RConsumed: payment confirmed
    RActive --> RExpired: TTL lapsed
    RActive --> RReleased: booking failed
    RConsumed --> [*]
    RExpired --> [*]
    RReleased --> [*]
```

| Entity | Allowed states / transitions |
|---|---|
| Payment | `INITIATED -> SUCCEEDED / FAILED`. No `REVERSED` or `REFUNDED` in MVP. |
| Reservation | `ACTIVE -> CONSUMED / EXPIRED / RELEASED`. |

## 6. Operator flow

```mermaid
flowchart LR
    O1([Operator logs in]) --> O2["Create / edit train"]
    O2 --> O3["Capacity fixed at 100; soft deactivate"]
    O1 --> O4["View bookings (read-only)"]
    O3 --> O5["API enforces operator role"]
    O4 --> O5

    classDef person fill:#eef6ff,stroke:#4a7dbd,stroke-width:1px;
    classDef system fill:#f6f8fa,stroke:#6e7781,stroke-width:1px;
    class O1 person;
    class O2,O3,O4,O5 system;
```

| Step | Actor | Action | System outcome |
|---|---|---|---|
| O-01 | Operator | Logs in | Operator access granted (server-side RBAC) |
| O-02 | Operator | Creates/edits train | Train saved; fare/fields editable, capacity fixed at 100 |
| O-03 | Operator | Soft-deactivates train | Train hidden/disabled for new booking |
| O-04 | Operator | Views bookings | Read-only access; no manual booking creation |

## 7. Admin flow

```mermaid
flowchart LR
    A1([Admin logs in]) --> A2["Manage users and roles"]
    A1 --> A3["View audit log"]
    A1 --> A4["Review manual payment cases"]
    A1 --> A5["Perform operator tasks"]
    A2 --> A6["Role change audited; enforced server-side"]
    A4 --> A7["No money movement in MVP"]

    classDef person fill:#eef6ff,stroke:#4a7dbd,stroke-width:1px;
    classDef system fill:#f6f8fa,stroke:#6e7781,stroke-width:1px;
    classDef warn fill:#fff8e6,stroke:#bf8700,stroke-width:1px;
    class A1 person;
    class A2,A3,A5,A6 system;
    class A4,A7 warn;
```

| Step | Actor | Action | System outcome |
|---|---|---|---|
| A-01 | Admin | Logs in | Full admin access granted (server-side RBAC) |
| A-02 | Admin | Manages users/roles | Role changes applied and audited |
| A-03 | Admin | Views audit log | Privileged actions visible |
| A-04 | Admin | Reviews manual payment cases | `PAID_UNFULFILLED` cases visible; no automatic refund |
| A-05 | Admin | Performs operator tasks | Allowed (admin has operator capabilities) |

## 8. Inspector flow

```mermaid
flowchart LR
    I1([Inspector logs in]) --> I2["Enter booking reference"]
    I2 --> I3["View status, train, date/time, passengers, quantity"]
    I3 --> I4["Read-only; lookup audited"]

    classDef person fill:#eef6ff,stroke:#4a7dbd,stroke-width:1px;
    classDef system fill:#f6f8fa,stroke:#6e7781,stroke-width:1px;
    class I1 person;
    class I2,I3,I4 system;
```

| Step | Actor | Action | System outcome |
|---|---|---|---|
| I-01 | Inspector | Logs in | Inspector access granted (server-side RBAC) |
| I-02 | Inspector | Enters booking reference | System looks up booking |
| I-03 | Inspector | Views booking details | Sees status/train/date-time/quantity/passenger names (read-only) |
| I-04 | System | Records lookup | Audit log entry created |

## 9. Out-of-scope / deferred (MVP)

| ID | Deferred item |
|---|---|
| UF-D01 | Cancellation, waitlist. Refunds are manual, promised within 48 hours for paid-unfulfilled bookings, and automated in a future iteration. |
| UF-D02 | User-facing 10-minute hold with countdown and sweep (internal reservation is in scope; FS-01). |
| UF-D03 | Seat selection/classes/seat numbers. |
| UF-D04 | Manual booking creation. |
| UF-D05 | Password reset / verification gate. |
| UF-D06 | Real BR inventory/scraping/resale integration. |
| UF-D07 | Automated money movement for paid-but-unfulfilled bookings. |
