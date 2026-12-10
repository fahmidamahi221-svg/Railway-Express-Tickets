# Architecture Decision Records

This folder holds one ADR per significant architectural decision (AGENTS.md DOC-03).

| ID | Decision | Status |
|---|---|---|
| [0001](0001-split-client-server-deployments.md) | Split client and server deployments | Accepted (two Vercel projects) |
| [0002](0002-mongodb-system-of-record.md) | MongoDB (Atlas) as the system of record | Accepted (inventory model provisional) |
| [0003](0003-better-auth-server-side-rbac.md) | Better Auth with server-side RBAC | Accepted (pilot) |
| [0004](0004-shadcn-ui.md) | shadcn/ui for the client | Accepted |
| [0005](0005-pay-before-confirm-purchase-model.md) | Pay-before-confirm; no user-facing hold | Accepted |
| [0006](0006-no-automatic-refunds.md) | No automatic refunds; manual refund within 48 hours | Accepted |
| [0007](0007-vercel-hosting.md) | Both client and API on Vercel | Accepted |

## Format

Each ADR uses the same headings: Title, Status, Date, Context, Decision, Consequences, Alternatives considered, Follow-ups. Decisions are reversible only by a later ADR that supersedes the earlier one.

## Rules

- An ADR records a decision that was actually made; it is not a wish list.
- A provisional decision names the assumption and the review that will settle it.
- A superseded ADR stays in the repository with `Superseded by ADR-XXXX`.
