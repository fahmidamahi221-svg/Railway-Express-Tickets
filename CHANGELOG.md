# Changelog

All notable user-visible changes to this project are recorded here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This project does not yet have released versions; entries describe planned MVP scope and documentation decisions.

## [Unreleased]

### Added

- Planning set: product discovery, PRD, SRS, user flows, and research notes for a Bangladesh-inspired railway booking system.
- Architecture Decision Records ADR-0001 through ADR-0007 covering split deployments, MongoDB, Better Auth, shadcn/ui, the pay-before-confirm purchase model, the no-automatic-refund policy, and Vercel hosting.
- Domain glossary covering actors, inventory, booking lifecycle, payments, identity, and architecture terms.
- Operations runbook for deployment, rollback, incidents, inventory reconciliation, and the manual refund procedure.
- Deferred-scope register with an explicit future definition of the 10-minute hold.
- Repository README documenting the planned stack, layout, environment variables, and commands.
- `.env.example` listing required environment variables with placeholders only.

### Changed

- **Purchase model:** booking is now pay-before-confirm. Checkout creates an internal reservation, and a booking is confirmed only after a verified server-side SSLCommerz result.
- **Capacity model:** MongoDB train-run documents own availability with the invariant `available + reserved + confirmed = 100`; oversell is prevented by a single-document conditional atomic update.
- **Stack:** replaced the earlier monolith/PostgreSQL/Prisma/Auth.js design with a Next.js + shadcn client, a separately deployed TypeScript API, Better Auth, and MongoDB Atlas.
- **Hosting:** both client and API deploy as two separate Vercel projects on custom subdomains of one registrable domain.
- **Refunds:** paid-but-unfulfilled bookings now show "Ticket is not available anymore. Your payment will be refunded within 48 hours." The refund is manual and tracked with `refundDueAt`.

### Deferred

- 10-minute user-facing seat hold with countdown and sweep (internal reservation remains).
- Automated refunds and reversals.
- Cancellation, waitlist, seat classes/maps/selection, manual bookings, per-person limits.
- Email/OTP/NID verification gate and password reset.
- Native mobile apps, loyalty, dynamic pricing.

### Removed

- Automatic payment reversal requirements and the `REVERSED`/`REFUNDED` payment states from the MVP design.
- Row-level-locking design assumptions tied to the previous relational database.

### Security

- Documented server-side RBAC, first-party cookie requirements, CORS/CSRF rules, webhook verification, rate limits, and PII redaction as MVP requirements.
- No secrets are committed; `.env*` is gitignored except `.env.example`.
