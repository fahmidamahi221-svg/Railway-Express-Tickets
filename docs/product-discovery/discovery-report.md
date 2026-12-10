# Product Discovery Report — Railway Express Tickets

## 1. Document control

| Field | Value |
|---|---|
| Date | 2026-12-04 |
| Status | Draft (planning phase) |
| Scope | Bangladesh-inspired railway ticket booking MVP (demo/reference position unless a lawful inventory partnership exists) |

## 2. Evidence standard

| Label | Meaning |
|---|---|
| **[F] Fact (sourced)** | Supported by cited public source. |
| **[A] Assumption** | Working assumption for planning; not validated. |
| **[H] Hypothesis** | Proposed explanation/value to test. |
| **[U] Unverified report** | Complaint, allegation, or self-selected review; not treated as fact. |

No schedules, fares, payment confirmations, or operational availability were invented for this report.

## 3. Executive summary

- Bangladesh has proven, recurring demand for intercity rail booking, but access is constrained by limited seat supply, peak-load stress, and trust problems around the official digital channel. [F]
- The market is not an open consumer marketplace: Bangladesh Railway's online ticketing is operated through an exclusive contracted channel, and a new tender is being prepared as the current contract nears expiry. [F]
- **Strategic conclusion:** Railway Express Tickets should be positioned as a **demo/reference implementation** (or B2B operator platform) until a written inventory/partnership path exists. The product must not imply BR affiliation, must not resell tickets, and must not present synthetic data as real. [A]
- **MVP value:** a simple, fair, transparent booking flow — public search, login to book, availability-based checkout with an internal reservation, verified SSLCommerz payment, one confirmation email, and booking history — with operator/admin controls and zero oversell. The user-facing 10-minute hold is deferred to a future iteration. [A/H]

## 4. Method

- Desk research using public sources (official BR pages, BR information book, major Bangladesh news outlets, app store listings, BBS-reported digital access stats, payment-provider docs). [F]
- No passenger interviews or surveys were conducted in this phase; validation items are listed in `validation-plan.md`. [F]

## 5. Market context

| ID | Finding | Evidence | Label |
|---|---|---|---|
| M1 | BR carried 74.1M passengers in FY2023-24; 102 intercity trains; intercity carried ~62% of passengers. | BR Information Book 2024 (official PDF) | F |
| M2 | ~350 trains/day and ~80-90M passengers/year reported. | UNB, 2025-07-04 | F (reported) |
| M3 | Online channel sells >170,000 intercity tickets/day; Shohoz reported to handle ~70% of BR ticket sales. | bdnews24, 2025-03-20 | F (reported) |
| M4 | Official booking opens 10 days ahead at 08:00; max 4 seats/transaction, 2 transactions/day, 8/day; Eid special limits and non-refundable Eid tickets. | eticket.railway.gov.bd terms | F |
| M5 | Refund is time-tiered; no refund under 6 hours; online service charge non-refundable; refund disbursement can take up to 8 business days. | BR terms | F |
| M6 | Eid travel creates capacity shock; tickets sell out within minutes/hours and counters/online both saturate. | TBS/Prothom Alo/Dhaka Tribune 2022-2026 | F |
| M7 | BR is preparing a new ticketing tender as Shohoz-Synesis-Vincen contract nears expiry (Jan-Feb 2027 window reported). | Daily Star/TBS, Oct 2026 | F (reported) |
| M8 | Stripe does not list Bangladesh as a supported merchant country; local aggregators (SSLCommerz, aamarPay, ShurjoPay) support bKash/Nagad/cards. | Stripe global page; provider docs | F |
| M9 | Internet use 48.9% (individual, 5+), household internet 56.2%, smartphone household ownership 72.4%; urban/rural and gender gaps persist. | BBS ICT survey reported by FE/TBS, Dec 2025 | F |

## 6. User needs and pain points

### 6.1 Confirmed/strongly evidenced pain points

| ID | Pain point | Label |
|---|---|---|
| PP-01 | Sell-outs in minutes during peak demand. | F |
| PP-02 | Server/app strain around 08:00 release. | F/U |
| PP-03 | Rigid purchase windows and transaction limits. | F |
| PP-04 | Online-only sales exclude low-digital-access users. | F/H |
| PP-05 | Confusing refund rules across third-party sources. | F |

### 6.2 Reported but unverified pain points

| ID | Pain point | Label |
|---|---|---|
| PP-U01 | Payment deducted but ticket not confirmed. | U |
| PP-U02 | Black-market resale and bot/insider collusion (audit allegations under review). | U |
| PP-U03 | OTP/login/forced-update/app instability issues. | U |
| PP-U04 | No partial cancellation for multi-ticket bookings. | U |
| PP-U05 | Fake apps/sites impersonating official channels. | F/U |

## 7. Competitive landscape (summary)

| Alternative | Strength | Weakness/opportunity |
|---|---|---|
| eticket.railway.gov.bd (official web) | Authoritative inventory | Peak-load friction, dated UX |
| Rail Sheba (official app) | Mobile reach, 5M+ installs | Rating gap iOS/Android; reliability complaints |
| Station counters | Accessible without smartphone | Queues, quota limits, travel burden |
| Unauthorised resellers | Perceived availability | Fraud/PII risk; no recourse; illegal/unsafe |
| Info-only sites | Useful guides | No booking; accuracy/impersonation risk |
| Bus/launch/air platforms | Mature digital checkout | Different mode, not rail inventory |

**Implication:** do not compete on BR inventory without authorisation. Compete on trust, clarity, operator tooling, or B2B infrastructure. [H]

## 8. Value proposition

> Book an intercity seat in three steps: see clear availability, hold it while you pay, and get a confirmed ticket by email. No fake availability, no unclear status.

For demo mode: the same flow, with clearly labelled fictional data and no real payments outside sandbox. [A]

## 9. MVP opportunities

| ID | Opportunity |
|---|---|
| O1 | Public search with clear remaining capacity. |
| O2 | Internal checkout reservation with lazy expiry; a 10-minute hold with countdown is deferred. |
| O3 | SSLCommerz sandbox/live adapter (BDT). |
| O4 | One-name-per-ticket booking for self/others. |
| O5 | Confirmation email + booking history as authoritative ticket. |
| O6 | Operator console (trains/fares/bookings read-only). |
| O7 | Admin users/roles/audit/manual payment cases (48-hour manual refund promise). |
| O8 | Bangla/English UI. |

## 10. Risks and assumptions

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| R1 | No lawful real-inventory path | Critical | Demo/B2B positioning; adapter boundary |
| R2 | Payment deducted but unconfirmed | High | Server-side verification, idempotency, reconciliation, manual payment cases with a 48-hour refund deadline |
| R3 | Gateway onboarding blocked | High | SSLCommerz sandbox now; aamarPay fallback interface |
| R4 | Scalping/bot abuse | High | Rate limits, account controls, hold TTL, audit; do not overclaim |
| R5 | Email not seen (spam/typo) | Medium | History is authoritative; resend; show email before pay |
| R6 | Digital exclusion | Medium | Public search; simple flow; future assisted channel |
| R7 | Synthetic data mistaken as real | High | Clear labels/disclaimers; no BR branding |
| R8 | PII exposure | High | Minimal data, encryption, access control, no logs |

## 11. Recommendations

| ID | Recommendation |
|---|---|
| REC-01 | Lock position as **demo/reference** until legal/inventory path is confirmed. |
| REC-02 | Use **SSLCommerz** behind `PaymentProvider`; do not use Stripe for BD. |
| REC-03 | Keep booking simple: fixed 100 seats, no classes, one name per ticket. |
| REC-04 | Treat booking history as authoritative ticket; email as copy. |
| REC-05 | Instrument funnel and reliability before adding features. |
| REC-06 | Validate with real passengers/operators before any real-sales launch. |

## 12. Sources

| ID | Source | URL |
|---|---|---|
| S-01 | Bangladesh Railway eTicket | https://eticket.railway.gov.bd/ |
| S-02 | BR Terms | https://eticket.railway.gov.bd/terms-and-conditions |
| S-03 | BR Information Book 2024 | https://railway.portal.gov.bd/ (official PDF) |
| S-04 | Prothom Alo (2023-04-08) | https://en.prothomalo.com/bangladesh/city/l9inz745lu |
| S-05 | The Business Standard (2022-04-23) | https://www.tbsnews.net/bangladesh/transport/many-return-empty-handed-eid-train-tickets-sold-out-hours-408418 |
| S-06 | Dhaka Tribune (2022-04-24) | https://www.dhakatribune.com/bangladesh/dhaka/268848/ |
| S-07 | The Business Standard (2026-03-17) | https://www.tbsnews.net/bangladesh/train-ticket-woes-passengers-battle-online-system-and-unauthorised-sales-1389656 |
| S-08 | Daily Star (2026-10-24) | https://www.thedailystar.net/news/bangladesh/news/shohoz-under-railway-scrutiny-over-ticket-scams-4306071 |
| S-09 | bdnews24 (2025-03-20) | https://bdnews24.com/bangladesh/cdee20f486c6 |
| S-10 | BBS ICT survey coverage (FE, 2025-12-21) | https://today.thefinancialexpress.com.bd/ |
| S-11 | Stripe global availability | https://stripe.com/global |
| S-12 | SSLCommerz | https://sslcommerz.com/ |
| S-13 | aamarPay | https://aamarpay.com/ |
