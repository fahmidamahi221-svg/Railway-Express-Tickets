# ADR-0002: MongoDB as the system of record

- **Status:** Accepted
- **Date:** 2026-12-05
- **Supersedes:** PostgreSQL + Prisma in `AGENTS.md` v0.1 and `SYSTEM_ARCHITECTURE.md` v0.3
- **Inventory model:** provisional; must pass the concurrency spike before release

## Context

The product owner selected MongoDB on the basis of prior experience. The original design used PostgreSQL with row-level locking (`SELECT ... FOR UPDATE`) to guarantee that 100 seats are never oversold.

MongoDB can enforce the same invariant, but it requires a different model: a single-document atomic update for inventory, and multi-document transactions only where they are genuinely needed. Prisma Migrate does not manage MongoDB schemas, so the migration workflow in `AGENTS.md` DB-01/DB-02 must change.

## Decision

1. Use **MongoDB Atlas** (replica set) so multi-document transactions are available.
2. Use the **official `mongodb` Node.js driver** with typed collection wrappers. Prisma is not used for MongoDB.
3. Model inventory as **one document per train run** (a train on a specific service date/time), holding `capacity`, `reserved`, and `confirmed` counters plus a derived `available` counter.
4. Enforce no-oversell with a **single conditional atomic update**, not read-then-write:

   ```js
   // Reserve seats
   const result = await trainRuns.findOneAndUpdate(
     { _id: trainRunId, available: { $gte: quantity }, isActive: true },
     { $inc: { available: -quantity, reserved: quantity } },
     { returnDocument: "after" }
   );
   if (!result) throw new AppError("SOLD_OUT");
   ```

5. Confirm a paid booking by moving the reservation into confirmed seats in the same transaction as the booking status change:

   ```js
   await session.withTransaction(async () => {
     await trainRuns.updateOne(
       { _id: trainRunId },
       { $inc: { reserved: -quantity, confirmed: quantity } },
       { session }
     );
     await bookings.updateOne(
       { _id: bookingId, status: "PENDING_PAYMENT" },
       { $set: { status: "CONFIRMED", confirmedAt: now } },
       { session }
     );
     await payments.updateOne(
       { _id: paymentId, status: "INITIATED" },
       { $set: { status: "SUCCEEDED", verifiedAt: now } },
       { session }
     );
   });
   ```

6. Release a reservation by `$inc: { reserved: -q, available: +q }`, guarded so the same reservation cannot be released twice.
7. Keep the invariant `available + reserved + confirmed = capacity` (capacity is always 100). A reconciliation job/report verifies it; it must not silently "fix" mismatches.
8. Manage schema with versioned **index and validator scripts** committed in the API repository, applied through an approval-gated command. There is no Prisma migration history.
9. Validate documents with MongoDB JSON Schema validators where practical and with Zod at every API boundary. Zod remains the source of truth for request/response shapes.

## Consequences

### Positive

- Atomic inventory updates are a natural fit for single-document counters.
- Flexible documents suit booking snapshots and provider payloads.
- Familiar to the product owner; Atlas provides backups and monitoring.

### Negative / costs

- The inventory counters are denormalized; a bug or a partial multi-document transaction can drift. Requires reconciliation checks and tests.
- Multi-document transactions add retry handling (`TransientTransactionError`, `UnknownTransactionCommitResult`).
- No Prisma Migrate: index/validator changes need their own review and rollback discipline.
- MongoDB's default read concern can return stale data; availability reads must use a read concern that is safe for the UI, or accept a clearly bounded staleness.
- Managed Atlas cost and connection limits must be planned for serverless API instances.

### Mitigations

- Concurrency test: 200 parallel reservations against 100 seats must yield exactly 100 successes.
- Idempotency keys on reservation, confirmation, and release operations.
- Reconciliation report run in CI against a seeded database and on a schedule in non-production.
- Single writer path: only the API's domain services mutate inventory.

## Alternatives considered

| Alternative | Why not chosen |
|---|---|
| PostgreSQL + Prisma with row locks | Original approved design; simpler integrity story, but conflicts with the product owner's MongoDB direction. |
| MongoDB + Prisma | Prisma Migrate does not support MongoDB, and transaction ergonomics are weaker than the native driver. |
| Redis counter with periodic flush | Adds another stateful system; durability and reconciliation are worse. |
| Per-seat documents | 100 documents per train run, more write amplification, no benefit without seat selection. |

## Follow-ups

- Write the concurrency spike before any UI work: reserve, confirm, release, duplicate callback, expired reservation.
- Define TTL/lazy-expiry behaviour for reservations (see ADR-0005).
- Document index list: `bookings.reference` (unique), `bookings.userId`, `bookings.trainRunId`, `payments.providerTxnId` (unique), `reservations.expiresAt`, `auditLogs.actorId`.
