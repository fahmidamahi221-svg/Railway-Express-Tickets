# Competitor Analysis — Railway Express Tickets

## 1. Document control

| Field | Value |
|---|---|
| Date | 2026-12-04 |
| Status | Draft (desk research) |
| Rule | This is not a plan to copy or scrape competitors. No BR branding, no unofficial resale. |

## 2. Market structure

- The rail-ticket market is **not an open consumer marketplace**. Real inventory is controlled by Bangladesh Railway and sold through official counters and the official online channel/app operated under contract. [F]
- Implication: a new entrant can be (a) demo/reference, (b) B2B operator software, or (c) authorised partner. It cannot lawfully be an unauthorised BR ticket seller. [A]

## 3. Landscape

| Category | Examples | Role in market |
|---|---|---|
| Official rail web | eticket.railway.gov.bd | Authoritative booking channel |
| Official rail app | Rail Sheba | Mobile booking channel |
| Official offline | Station counters | Assisted/cash access |
| Unauthorised resellers/scalpers | Social pages, unofficial sellers | Grey/illegal supply; trust risk |
| Info-only rail sites | rail.bd, bdtraininfo, bangladeshrailways.com (unofficial info) | Schedules/guides; no real inventory |
| Substitute modes | Shohoz (bus/launch/air), Jatri, BusBD, BDTickets, bdtickets | Alternative travel booking |
| Payment infrastructure | SSLCommerz, aamarPay, ShurjoPay, bKash | Enable checkout; not competitors |

## 4. Comparison

| Dimension | Official BR web/app | Counters | Unauthorised sellers | Info sites | Bus platforms | Railway Express (proposed MVP) |
|---|---|---|---|---|---|---|
| Real rail inventory | Yes | Yes | No legitimate inventory | No | No | No (demo) / only if partnered |
| Public search | Yes | Limited | No | Yes | N/A | Yes |
| Online payment | Yes | No | Unsafe | No | Yes | Yes (SSLCommerz) |
| Trust | Official but strained | Official | Very low | Mixed | Medium-high | Must be earned; transparent demo |
| Peak reliability | Weak reports | Queue-limited | N/A | N/A | Better for bus | Must design for holds/idempotency |
| Accessibility | Needs smartphone/internet | Physical access | Risky | Info only | Good | Simple mobile web; Bangla/English |
| Admin/audit | Internal | Manual | None | None | Internal | Built-in audit/roles |
| Fairness controls | Limits/NID rules | Queue | Abuse vector | N/A | Varies | Hold TTL, rate limits, audit |

## 5. Competitor notes

| ID | Competitor | Strengths | Weaknesses (reported/observed) | Opportunity / response |
|---|---|---|---|---|
| C-01 | Official BR eTicket / Rail Sheba (primary benchmark) | Sole authorised rail inventory; nationwide recognition; integrated payments; official rules/refunds. [F] | Peak-time sell-outs/server stress; OTP/login/update/payment complaints; no partial cancellation; trust damage from scalping allegations. [F/U] | Clearer status, hold countdown, authoritative history, simpler flow, transparent error handling. [H] |
| C-02 | Station counters | No smartphone needed; human assistance; cash. [F] | Queues, travel/time cost, limited quota, exposure to unfair practices. [F/U] | Digital channel that reduces uncertainty; future assisted booking. |
| C-03 | Unauthorised resellers / "black market" | Exploit urgency (bad-actor advantage). [U] | Fraud, overpricing, PII theft, no recourse; BR disclaims liability. [F] | Never integrate; warn users; strong anti-abuse and clear non-affiliation. |
| C-04 | Info-only rail sites | SEO, schedule/fare explanations, user demand. [F] | Stale/conflicting rules (e.g., refund tables vary), no transaction capability, some look semi-official. [F] | Trustworthy, clearly non-official info with safe UX patterns. |
| C-05 | Substitute travel platforms (bus/launch/air) | Mature booking UX, route coverage, local payments, notifications. [F] | Not rail; cannot solve rail seat scarcity. [F] | Borrow checkout clarity, e-ticket patterns, and support flows. |

## 6. Differentiation strategy

| ID | Strategy | Detail |
|---|---|---|
| D-01 | Trust by transparency | Real-time availability and reservation state, no fake availability, clear confirmed/expired status. |
| D-02 | Fairness controls | Internal checkout reservation now; 10-minute hold in a future iteration; one active reservation/user/train; rate limits; audit logs. |
| D-03 | Simplicity | No classes, fixed capacity, one name per ticket. |
| D-04 | Authoritative history | Booking history page is the ticket source of truth. |
| D-05 | B2B readiness | Operator/admin/inspector roles and audit trail. |
| D-06 | Local payments done safely | SSLCommerz server-side verification and idempotency. |

## 7. Risks from landscape

| ID | Risk | Mitigation | Label |
|---|---|---|---|
| CR-01 | Legal/reputational risk if perceived as unofficial BR seller. | Disclaimers and demo data. | A |
| CR-02 | Users may compare against official channel's real inventory. | Set expectations clearly. | A |
| CR-03 | Payment trust is fragile. | Never confirm without verified gateway status. | F/A |

## 8. Sources

- See `discovery-report.md` source list (BR official pages, Daily Star, TBS, Prothom Alo, Dhaka Tribune, bdnews24, Stripe/SSLCommerz/aamarPay docs). [F]
- Store listing observations from Google Play/App Store (2026-12-04). [F/U]
