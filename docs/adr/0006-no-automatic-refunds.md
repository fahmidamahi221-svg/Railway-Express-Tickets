# ADR-0006: No automatic refunds; manual refund within 48 hours

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** the automatic reversal requirements in `AGENTS.md` v0.1 (DR-05, DR-06, TC-03) and `SRS.md` v0.1 (PAY-07, state `REVERSED`)

## Context

The original design required automatic reversal when a paid booking could not be honoured (late payment, duplicate charge, or no capacity). The product owner confirmed there will be **no automatic refunds** in this iteration.

The product owner also specified the passenger-facing behaviour for a paid-but-unconfirmed booking:

> "Ticket is not available anymore. Your money will be refunded in 48 hours."

This is a **manual refund commitment**, not an automated feature. The MVP must not call a refund API, but it must record the case, show the message, track the 48-hour deadline, and give an admin the information needed to issue the refund manually through the provider dashboard.

## Decision

1. The MVP **does not call any refund or reversal API** on the payment provider.
2. The payment state machine has no `REVERSED` or `REFUNDED` state (ADR-0005).
3. Unfulfillable paid bookings are recorded as `PAID_UNFULFILLED` and create a **manual resolution case** visible to admins.
4. The passenger sees this message on the booking/confirmation screen and in booking history:

   > **Ticket is not available anymore.** Your payment will be refunded within 48 hours.

5. A resolution case stores:
   - `bookingId`, `paymentId`, `providerTxnId`, `amountPaisa`;
   - `reason` (`NO_CAPACITY`, `DUPLICATE_CHARGE`, `OTHER`);
   - `status` (`OPEN`, `REFUNDED`, `CLOSED`);
   - `openedAt`, `refundDueAt = openedAt + 48h`, `refundedAt`, `refundReference`.
6. `refundDueAt` drives an admin alert. Any case past due is surfaced; the MVP does **not** move money automatically.
7. The admin records the manual refund reference after issuing it in the provider dashboard. That action is audited.
8. Do **not** describe the refund as automatic in UI copy, emails, or docs. "Within 48 hours" is an operational commitment, not a background job.
9. A real automated refund implementation requires a new ADR covering provider API, idempotency, accounting, notifications, and reconciliation.

## Consequences

### Positive

- The passenger is told what happens instead of being left in limbo.
- The 48-hour commitment is measurable: every case has a deadline and an owner.
- No refund-provider integration or automatic money movement in the MVP.
- No risk of an incorrect automated reversal caused by a bug.

### Negative / costs

- The 48-hour promise depends on a human running the refund in the provider dashboard. If nobody does it, the promise is broken.
- A passenger can pay without receiving a ticket and must wait.
- Chargebacks and support burden are possible if real payments are enabled.
- `PAID_UNFULFILLED` is still a customer-impacting state; it must be rare, not routine.

### Mitigations

- Keep the deployment in SSLCommerz **sandbox** for the MVP demo unless real sales are explicitly approved.
- Alert on every `PAID_UNFULFILLED` case and on any case approaching or past `refundDueAt`.
- Show the message immediately on the booking screen and history, not only in email.
- Prefer the reservation model (ADR-0005) so this state is exceptional.
- Record the manual refund reference and audit it.

## Alternatives considered

| Alternative | Why not chosen |
|---|---|
| Automatic reversal as originally designed | Deferred by product owner; adds provider integration and accounting risk. |
| Refuse to confirm and silently drop the payment | Financially incorrect and user-hostile. |
| Say nothing until an admin acts | Breaks trust and contradicts the required passenger message. |
| Promise a refund with no tracking | The 48-hour commitment would be unenforceable and unauditable. |

## Follow-ups

- Add `PAID_UNFULFILLED` and `refundDueAt` to monitoring and the admin UI.
- Write the future automated-refund ADR before enabling live payments.
- Confirm with the product owner that sandbox-only is acceptable for the demo.
- Define the operational runbook step for issuing the manual refund and recording its reference.
