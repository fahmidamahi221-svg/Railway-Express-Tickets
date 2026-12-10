# Deferred Scope Register

## 1. Purpose

This register records scope that has been **explicitly deferred** from the MVP to a future iteration. Deferring means the item is out of the current build, but it remains a known product need and must be re-evaluated before the next iteration starts.

A deferred item is not an accepted defect. If the MVP cannot operate safely without it, it must stay in scope.

## 2. Status key

| Status | Meaning |
|---|---|
| `DEFERRED` | Out of the current iteration; not designed or built. |
| `DEFERRED-WITH-GUARD` | Out of scope, but a minimal safety mechanism remains in the MVP. |
| `FUTURE` | Planned for a later iteration with no date. |

## 3. Register

| ID | Item | Status | Why deferred | MVP guard / replacement | Source |
|---|---|---|---|---|---|
| FS-01 | **10-minute user-facing seat hold** (countdown UI, timed hold record, expiry sweep) | `DEFERRED-WITH-GUARD` | Added UI and scheduling complexity; the product owner moved it to a future iteration. | The API still creates an internal checkout reservation with a configurable TTL (default 15 minutes) and lazy expiry, so no-oversell is preserved. No countdown is shown. | ADR-0005, PRD NG-08 |
| FS-02 | **Automated refunds / reversals** | `DEFERRED` | Provider integration, accounting, and idempotency risk; product owner chose manual handling first. | `PAID_UNFULFILLED` cases are recorded, shown to the passenger with a 48-hour promise, tracked to `refundDueAt`, and refunded manually by an admin through the provider dashboard. | ADR-0006 |
| FS-03 | **Cancellation** | `DEFERRED` | Depends on a refund and inventory-release policy. | None; no cancellation action exists. | PRD NG-02 |
| FS-04 | **Waitlist** | `DEFERRED` | Needs notification and fairness rules not yet defined. | Sold-out state only. | PRD NG-02 |
| FS-05 | **Seat classes, seat maps, seat selection** | `DEFERRED` | Out of MVP; capacity is a fixed 100-seat count. | No seat numbers. | PRD NG-03 |
| FS-06 | **Manual booking creation** | `DEFERRED` | Not needed for the passenger flow; adds admin risk. | No manual booking action. | PRD NG-04 |
| FS-07 | **Email/OTP/NID verification gate** | `DEFERRED` | No ownership-verification flow in MVP. | Rate limits, history-as-ticket, checkout email display. | PRD NG-05 |
| FS-08 | **Password reset** | `DEFERRED` | Depends on a verification channel. | None in MVP; support path is manual. | PRD NG-06 |
| FS-09 | **Per-person ticket limits** | `DEFERRED` | Not required for the MVP; rate limits cover basic abuse. | Booking quantity cap by availability; rate limiting. | PRD Q-03 |
| FS-10 | **Native mobile apps, loyalty, dynamic pricing** | `DEFERRED` | Out of MVP. | Responsive web only. | PRD NG-07 |

## 4. FS-01: 10-minute hold — future iteration definition

To avoid ambiguity, "the 10-minute hold" means all of the following. None of it is in the MVP.

| Element | Future behaviour |
|---|---|
| Hold record | A user-visible hold with an explicit `expiresAt = createdAt + 10 minutes`. |
| Countdown | The checkout UI shows remaining time. |
| Sweep | A scheduled job expires overdue holds; lazy expiry may remain as a backstop. |
| Release | Expired holds return capacity and the booking becomes `EXPIRED`. |
| Notifications | Optional "your hold is about to expire" message. |
| Fairness | One active hold per user per train run, enforced. |

What the MVP keeps instead:

- an internal reservation created atomically at checkout;
- a configurable TTL (default 15 minutes) with lazy expiry;
- no countdown and no user-facing promise.

### Acceptance criteria for the future hold

1. A hold is visible to the passenger with an accurate countdown.
2. Two holds cannot oversell a train run.
3. Expiry releases capacity exactly once.
4. A sweep and lazy expiry cannot both release the same hold.
5. Existing reservation tests continue to pass.

## 5. Change control

- Adding a deferred item requires a product-owner decision and an update to this register.
- Pulling an item into scope requires its own ADR if it changes architecture, security, or money handling.
- Automated refunds (FS-02) require an ADR before any code is written.
- The 10-minute hold (FS-01) must not be reintroduced piecemeal; the future iteration should implement the full definition above and keep the existing no-oversell guarantees.
