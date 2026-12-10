# Validation Plan — Railway Express Tickets

## 1. Document control

| Field | Value |
|---|---|
| Date | 2026-12-04 |
| Status | Draft |
| Goal | Validate demand, trust, usability, and operational feasibility before real-sales implementation. |

## 2. Research questions

| ID | Question | Why it matters |
|---|---|---|
| RQ1 | Will passengers trust a non-official demo/brand for booking? | Positioning/go-no-go |
| RQ2 | Can users complete search->book->pay without assistance? | Core UX |
| RQ3 | Is email + booking history sufficient as ticket proof? | Support/load risk |
| RQ4 | Do passengers understand 10-minute holds and expiry? (future scope, FS-01) | Inventory fairness |
| RQ5 | Can one account book for others with one name per ticket without errors? | Data model/UX |
| RQ6 | Do operators need more than fixed-capacity/fixed-fare controls? | MVP scope |
| RQ7 | Can inspectors verify bookings with reference lookup only? | Role design |
| RQ8 | Is SSLCommerz onboarding and reconciliation feasible? | Payment viability |
| RQ9 | What causes "paid but no ticket" anxiety and how to prevent it? | Trust |

## 3. Hypotheses and kill criteria

| ID | Hypothesis | Signal | Kill/pivot |
|---|---|---|---|
| H1 | Users prefer a clear 3-step flow over complex class/seat selection for this MVP. | >=70% task success in usability test | Redesign flow |
| H2 | Users trust the product if status is transparent and branding is non-deceptive. | >=60% say they would try demo; >=40% would consider real use if authorised | Pivot to B2B/info tool |
| H3 | Booking history reduces anxiety when email is delayed. | >=80% find ticket in history during test | Add SMS/download-first |
| H4 | A 10-minute hold is understandable (future scope). | >=80% correctly explain hold/expiry | Adjust timer/copy |
| H5 | One-name-per-ticket is sufficient for MVP. | <10% errors in test | Add fields only if required |
| H6 | Operators can manage trains without engineering support. | Task success >=80% | Simplify admin UI |
| H7 | Inspector lookup is enough for MVP verification. | >=80% verification tasks completed | Add QR/boarding status later |

## 4. Methods

| ID | Method | Status | Details |
|---|---|---|---|
| M-A | Desk research | Complete | Market, rules, competitors, payment constraints, digital access. |
| M-B | Qualitative interviews | Next | 15-18 interviews, 45-60 min each. Segments: 5 Eid/homebound, 4 frequent travellers, 3 family organisers, 3 low-digital-access users, 3 operators/admin/inspectors. Recruitment: Dhaka + one regional city; include women and rural participants; compensate fairly. Output: pain-point map, trust signals, language/copy notes. |
| M-C | Survey | Planned | 200-300 respondents. Mix online and assisted/offline collection to reduce digital bias. Measure: booking frequency, device, payment method, trust blockers, ticket-proof preference, failure experiences. |
| M-D | Usability tests | Planned | 5-8 moderated sessions per core segment. Clickable prototype (Bangla/English). Tasks: search, book for 2 passengers, understand hold, complete mock payment, find ticket after "email delayed", operator creates train, inspector verifies reference. |
| M-E | Technical/legal spikes | Planned | SSLCommerz sandbox: success, fail, cancel, timeout, duplicate callback. Load test: 1,000 concurrent search/hold attempts. Email deliverability test to major providers. Legal memo: branding, data, payment onboarding, demo disclaimer. |

## 5. Interview guide (summary)

### 5.1 Passenger

| # | Prompt |
|---|---|
| 1 | Tell me about the last time you booked a train ticket. |
| 2 | What went wrong? What did you do next? |
| 3 | How do you know a ticket/payment is real? |
| 4 | Show prototype: would you trust this? Why/why not? |
| 5 | Is email enough? Would you need SMS/print? |

### 5.2 Operator/inspector

| # | Prompt |
|---|---|
| 1 | How are trains/fares updated today? |
| 2 | What causes booking/support incidents? |
| 3 | What do you need to verify a passenger at boarding? |
| 4 | What must never be editable? |

## 6. Survey instrument (core items)

| ID | Item |
|---|---|
| Q-01 | Last 12 months: how many intercity rail trips? |
| Q-02 | Device used for booking (personal smartphone/shared smartphone/computer/counter/other). |
| Q-03 | Preferred payment method (bKash/Nagad/card/cash/counter). |
| Q-04 | Have you experienced: sold out, site/app failure, deducted but no ticket, wrong passenger detail, fake seller? |
| Q-05 | What makes you trust a ticket is valid? |
| Q-06 | Preferred confirmation: email, SMS, app history, PDF, paper. |
| Q-07 | Would you use a non-official demo app to practice/check flow? Yes/No/Maybe. |

## 7. Metrics

| Metric | Target |
|---|---|
| Search task success | >=90% |
| Booking task success | >=80% |
| Time to complete booking (test) | <=3 min median |
| Hold comprehension | >=80% |
| Ticket retrieval after delayed email | >=80% |
| Critical usability issues | 0 unresolved before build |
| Payment sandbox pass cases | 100% required scenarios |
| Oversell in concurrency test | 0 |

## 8. Timeline (5-6 weeks)

| Week | Activity |
|---|---|
| 1 | Finalise prototype + recruit + legal/payment spike |
| 2 | Passenger interviews (Dhaka) |
| 3 | Regional/low-digital interviews + operator/inspector interviews |
| 4 | Survey launch + usability tests round 1 |
| 5 | Usability round 2 + technical spikes |
| 6 | Synthesis, decision log, go/pivot/demo recommendation |

## 9. Ethics and safety

| ID | Rule |
|---|---|
| ETH-01 | Informed consent; no recording without permission. |
| ETH-02 | No collection of NID, payment credentials, or unnecessary PII. |
| ETH-03 | Anonymise notes and store securely. |
| ETH-04 | Do not promise real tickets or real-money outcomes. |
| ETH-05 | Clearly label prototype/demo as non-official. |

## 10. Decision gates

| Gate | Criteria |
|---|---|
| Go (demo build) | Core tasks succeed, trust blockers understood, payment sandbox viable. |
| Go (real pilot) | Lawful inventory path + gateway onboarding + legal review + support plan. |
| Pivot | Users do not trust consumer brand; shift to B2B/operator tool. |
| Stop/pause | No lawful inventory path and no B2B demand. |
