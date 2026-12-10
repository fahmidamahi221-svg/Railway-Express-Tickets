# Runbook — Railway Express Tickets

## 1. Status and scope

| Field | Value |
|---|---|
| Status | Draft — written before application scaffolding |
| Applies to | Planned production topology: two Vercel projects + MongoDB Atlas |
| Audience | On-call engineer, admin operator, maintainer |
| Rule | This runbook never authorises moving money automatically. Refunds are manual and audited. |

> The application is not scaffolded yet. Commands marked **(after scaffold)** do not exist until `apps/web` and `apps/api` are created and approved. Do not claim a deployment or migration succeeded unless it actually ran.

## 2. Topology and ownership

| Component | Where | Owner | Notes |
|---|---|---|---|
| Client (`apps/web`) | Vercel project 1 | Web maintainer | Next.js + shadcn/ui; holds no database credentials |
| API (`apps/api`) | Vercel project 2 | API maintainer | Only database writer; runs Better Auth |
| Database | MongoDB Atlas replica set | Data maintainer | System of record; index/validator scripts in `apps/api/db` |
| Payments | SSLCommerz | Payments maintainer | Hosted checkout + IPN; sandbox by default |
| Email | Resend | API maintainer | Adapter; failure never blocks confirmation |
| DNS / domains | Registrar + Vercel | Infra maintainer | `app.<domain>` and `api.<domain>` |

Both Vercel projects build from the same repository but have separate roots, environment variables, and deployments. They must share one registrable domain so cookies stay first-party (ADR-0001, ADR-0007).

## 3. Environments

| Environment | Client | API | Database | Payment mode |
|---|---|---|---|---|
| Local | `pnpm dev:web` (after scaffold) | `pnpm dev:api` (after scaffold) | Local MongoDB or Atlas dev cluster | Sandbox |
| Preview | Vercel preview, project 1 | Vercel preview, project 2 | Separate preview database | Sandbox |
| Production | Vercel production, project 1 | Vercel production, project 2 | Atlas production cluster | Sandbox unless live sales are explicitly approved |

Rules:

- Preview deployments must never point at the production database.
- Secrets are per project. The client never receives `MONGODB_URI` or gateway credentials.
- `API_ORIGIN` is set on the client; `WEB_ORIGIN` is set on the API for CORS.

## 4. Routine deployment

### 4.1 Before deploying

1. Confirm CI is green: lint, typecheck, unit, integration, contract, E2E.
2. Confirm no index/validator change is bundled without approval (AGENTS §8, §12).
3. Confirm the change is backward-compatible with the currently deployed other app.
4. Check the changelog entry exists for user-visible changes.

### 4.2 Deploy order

Deploy in an order that keeps the contract compatible:

| Change type | Order |
|---|---|
| Additive API field or endpoint | API first, then client |
| Client-only UI change | Client only |
| Breaking contract change | Add `/v2` or a compatibility window; never break the live client |
| Database index/validator | Approval → apply additive change → deploy code that uses it |

Steps:

1. Deploy the API project. Watch build logs and function errors.
2. Verify `GET /health` returns OK and reports database connectivity without leaking details.
3. Deploy the client project.
4. Run the smoke test in §5.

### 4.3 Smoke test (after scaffold)

1. Public search returns a synthetic run.
2. Register or log in; confirm the session cookie is set on the API origin.
3. Create a booking in sandbox and complete hosted checkout.
4. Confirm the booking shows `CONFIRMED` and the snapshot is correct.
5. Confirm exactly one confirmation email is queued/sent.
6. Open booking history and verify the booking is visible.
7. As inspector, look up the reference; confirm the audit entry.
8. As operator, edit a train; confirm the issued booking snapshot did not change.

## 5. Rollback

| Situation | Action |
|---|---|
| Bad client deploy | Promote the previous Vercel deployment for project 1 |
| Bad API deploy | Promote the previous Vercel deployment for project 2 |
| Bad database index/validator | Stop writes if integrity is at risk; apply the documented rollback script; do not drop data without approval |
| Bad contract change | Roll back API, then client; or ship the compatibility fix |
| Payment handler broken | Disable checkout (feature flag) and keep search/history read-only functional |

Rollback rules:

- Never force-push or rewrite history to "roll back"; redeploy a known-good build.
- Database changes must be additive and reversible, or gated by explicit approval with a backup plan (AGENTS DB-04).
- After rollback, re-run the smoke test and note the incident.

## 6. Incident playbooks

### 6.1 A booking is `PAID_UNFULFILLED`

Trigger: alert on any `PAID_UNFULFILLED` booking, or a passenger reports payment without a ticket.

1. Confirm the payment is verified (signature, amount, currency, provider transaction id).
2. Confirm the resolution case exists with `refundDueAt = openedAt + 48h`.
3. Confirm the passenger sees: "Ticket is not available anymore. Your payment will be refunded within 48 hours."
4. Do **not** issue an automated refund.
5. Issue the refund manually in the SSLCommerz dashboard.
6. Record `refundReference`, `refundedAt`, and the acting admin on the case.
7. Confirm the audit entry.
8. Close the case only after the refund reference is recorded.

If the case cannot be refunded within 48 hours, escalate to the payments owner immediately. A missed deadline is an operational incident.

### 6.2 Refund case is past `refundDueAt`

1. Query open resolution cases where `refund_due_at <= now`.
2. Escalate to the payments owner and admin on duty.
3. Prioritise the oldest case.
4. Record the reason for any delay on the case.
5. Never mark a case refunded without a real provider reference.

### 6.3 Gateway is down or callbacks are failing

1. Check the SSLCommerz status page and the API's payment error rate.
2. If checkout cannot be created, disable new checkout; keep search and history working.
3. If callbacks fail verification, do not "fix" by trusting the redirect. Investigate signature/amount mismatches.
4. If callbacks are delayed, bookings remain `PENDING_PAYMENT` and expire lazily; no manual confirmation.
5. Reconcile provider transactions against payment records before retrying anything.
6. Record the incident and notify affected passengers through support channels.

### 6.4 Atlas is unavailable or latency is high

1. Check the Atlas cluster status and connection limits.
2. Check function instance count against the Atlas connection limit; recycle functions if leaking connections.
3. If writes fail, return a safe error; never confirm a booking without a committed transaction.
4. After recovery, run the inventory reconciliation report before resuming sales.
5. Do not manually edit counters without approval and an audit entry.

### 6.5 Inventory drift detected

Symptom: `available + reserved + confirmed != 100`, or a counter is negative.

1. Freeze new bookings for the affected run.
2. Run the read-only reconciliation report; capture the output.
3. Compare against reservations and bookings for that run.
4. Do not silently repair. Propose a correction script, get approval, record an audit entry, then apply.
5. Re-run reconciliation and re-enable bookings.

### 6.6 Login fails or sessions drop

1. Confirm the client and API are on the same registrable domain with valid TLS.
2. Confirm cookies are `Secure`, `HttpOnly`, and not blocked as third-party.
3. Confirm `WEB_ORIGIN` and `API_ORIGIN` match the deployed domains exactly.
4. Confirm the session collection is reachable and the auth secret is set on the API project.
5. If a role changed recently, confirm authorization is re-checked server-side; a stale UI must not grant access.

### 6.7 Email delivery is failing

1. Check the email log for `FAILED` entries and the provider status.
2. Retry queued/failed sends.
3. Do not roll back a confirmed booking because email failed.
4. Tell affected passengers that booking history is authoritative.

### 6.8 Secret or credential exposure

1. Rotate the exposed secret (gateway, email, auth secret, database user).
2. Update the Vercel environment variable for the affected project and redeploy.
3. Review logs and audit entries for misuse.
4. Never paste the secret into an issue, chat, or commit.

## 7. Manual refund procedure (admin)

This is the only sanctioned money movement in the MVP.

1. Open the resolution case.
2. Verify booking, payment, amount, and provider transaction id.
3. In the SSLCommerz dashboard, refund the verified amount to the original payment method.
4. Copy the provider refund reference.
5. Record `refundReference`, `refundedAt`, and a note on the case.
6. Confirm the audit entry exists.
7. Mark the case `REFUNDED`, then `CLOSED`.
8. If the provider refund fails, keep the case `OPEN`, record the failure, and escalate.

There is no code path that calls a refund API. Adding one requires a new ADR (ADR-0006).

## 8. Database change procedure

1. Write the index/validator change as a reviewed script committed with the PR.
2. Get explicit approval before applying it to any shared, staging, or production database (AGENTS DB-03, AP-02).
3. Back up or snapshot if the change is not purely additive.
4. Apply to dev, then staging, then production.
5. Verify with the reconciliation report and a smoke test.
6. Document the change and its rollback in the PR.

## 9. Monitoring and alerts

| Alert | Threshold | Action |
|---|---|---|
| `PAID_UNFULFILLED` created | Any | §6.1 |
| Resolution case past `refundDueAt` | Any | §6.2 |
| Inventory invariant violation | Any | §6.5 |
| Payment callback error rate | Sustained elevation | §6.3 |
| API 5xx rate | Sustained elevation | Inspect logs, roll back if deploy-related |
| Database connection saturation | Near Atlas limit | §6.4 |
| Auth failure spike | Sustained elevation | §6.6 |
| Email failure backlog | Growing | §6.7 |

## 10. Access and audit

- Production access is least-privilege and individually attributable; no shared accounts.
- Every admin action on a case, role, or train is audited with actor, timestamp, and before/after values where applicable.
- Inspector lookups are audited.
- Audit records are append-only; corrections are new entries, not edits.
- Review audit logs after any incident involving money, roles, or refunds.

## 11. Contacts and escalation

Record real names and channels in the private operational wiki, not in this repository. At minimum define:

| Role | Responsibility |
|---|---|
| Incident commander | Coordinates the response and communication |
| API owner | Service, auth, transactions |
| Payments owner | Gateway, refunds, reconciliation |
| Data owner | Atlas, indexes, backups |
| Product owner | Customer communication and scope decisions |

## 12. Post-incident

1. Write a short timeline: detection, impact, mitigation, resolution.
2. Identify whether a test, alert, or guard was missing.
3. Add the missing test or alert; do not skip flakes.
4. Update this runbook and any affected ADR.
5. Record user-visible changes in `CHANGELOG.md`.
