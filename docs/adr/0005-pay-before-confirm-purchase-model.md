# ADR-0005: Pay-before-confirm purchase model, no user-facing hold

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** the 10-minute hold and hold-expiry sweep in `AGENTS.md` v0.1 and `SYSTEM_ARCHITECTURE.md` v0.3
- **Related:** ADR-0002 (inventory), ADR-0006 (refunds)

## Context

The MVP previously created a 10-minute hold at booking time, counted active holds against availability, and expired them with a sweep. The product owner deferred the 10-minute hold to a later iteration and specified: buy based on availability, complete payment, then confirm.

Two requirements collide if "no hold" is taken literally:

- `AGENTS.md` G2/TC-01 requires **zero oversell**.
- Payment confirmation is asynchronous and can arrive seconds or minutes after checkout starts.

If availability is checked only when checkout starts, two passengers can both pay for the last seat. With no refunds (ADR-0006), the second payment would have no seat and no money-back path. That is a correctness and fairness defect, not a UX nicety.

## Decision

1. **No user-facing timed hold.** The UI does not promise a 10-minute reservation and shows no countdown.
2. At checkout creation, the API **atomically reserves** the requested seats (ADR-0002) and creates the booking as `PENDING_PAYMENT`. This is an internal correctness mechanism.
3. The reservation has an internal TTL (`CHECKOUT_RESERVATION_TTL`, default 15 minutes, configurable). Expiry is **lazy**: an expired reservation is treated as released when inventory is read or mutated. No cron sweep is required in this iteration.
4. Verified payment confirmation moves seats from `reserved` to `confirmed` and the booking to `CONFIRMED`, in one transaction.
5. If a verified payment arrives after the reservation expired:
   - Attempt an atomic re-reserve of the same quantity.
   - If it succeeds, confirm the booking.
   - If it fails, set the booking to `PAID_UNFULFILLED` and open a manual resolution case with a 48-hour refund deadline. Show the passenger: "Ticket is not available anymore. Your payment will be refunded within 48 hours." No automatic refund (ADR-0006).
6. Idempotency: a repeated callback for the same provider transaction must not reserve, confirm, or email twice (`AGENTS.md` AR-11).

### Booking states (exhaustive)

| From | To | Condition |
|---|---|---|
| `PENDING_PAYMENT` | `CONFIRMED` | Verified payment; reservation still valid |
| `PENDING_PAYMENT` | `FAILED` | Gateway failure, cancellation, or invalid payment |
| `PENDING_PAYMENT` | `EXPIRED` | Reservation TTL passed with no verified payment; seats released lazily |
| `PENDING_PAYMENT` or `EXPIRED` | `PAID_UNFULFILLED` | Verified payment, re-reserve failed |
| `PAID_UNFULFILLED` | `CONFIRMED` | Manual ops resolution only (future iteration) |

No other transitions are allowed. `CONFIRMED` is terminal in the MVP.

### Payment states (exhaustive)

| From | To | Condition |
|---|---|---|
| `INITIATED` | `SUCCEEDED` | Verified gateway success |
| `INITIATED` | `FAILED` | Failed, cancelled, invalid, or expired checkout |

No `REVERSED` or `REFUNDED` transition exists in the MVP (ADR-0006).

## Consequences

### Positive

- Zero oversell is preserved without the full hold feature.
- No cron dependency for correctness; lazy expiry works on serverless plans with coarse cron.
- The deferred work is only the user-facing hold UX and the sweeper, not the integrity guarantee.

### Negative / costs

- The internal reservation is still a hold in behaviour; the difference is that it is not promised to the user. Documentation must be precise to avoid confusion.
- Lazy expiry means stale `reserved` counts can persist until the next read/mutation; availability reads must apply the expiry predicate.
- Late payment can still produce `PAID_UNFULFILLED`, which requires manual handling and a 48-hour refund commitment (ADR-0006).

### Mitigations

- A single `releaseExpiredReservations(trainRunId, now)` helper used by inventory reads and mutations.
- A reconciliation report flags `available + reserved + confirmed != 100`.
- Tests: last-seat race, late payment with and without capacity, duplicate callback, stale reservation.

## Alternatives considered

| Alternative | Why not chosen |
|---|---|
| No reservation; confirm on payment and queue `PAID_UNFULFILLED` if sold out | Simpler, but creates paid-without-seat cases that the MVP cannot refund automatically. Rejected as the default. |
| Full 10-minute hold with sweep and countdown | Deferred by the product owner; more UI and scheduling than the MVP needs. |
| Payment-first with no availability check | Guarantees oversell; unacceptable. |

## Follow-ups

- Confirm the reservation TTL value and whether it is exposed anywhere in the UI.
- Add the reservation/expiry test matrix to the concurrency spike.
- Ensure the `PAID_UNFULFILLED` booking screen, email, and history show the 48-hour manual refund message.
- Revisit the user-facing hold in the next iteration.
