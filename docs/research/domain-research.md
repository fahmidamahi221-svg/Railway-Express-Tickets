# Bangladesh Railway Passenger Ticketing — Domain Research

## 1. Document control

| Field | Value |
|---|---|
| Date | 2026-12-04 |
| Purpose | Public-source research to inform Railway Express Tickets MVP. |
| Rule | No official policy or API was invented. Unverified items are labelled. |

## 2. Evidence labels

| Label | Meaning |
|---|---|
| **[F] Fact** | Directly supported by a cited source. |
| **[R] Reported** | Reported by reputable media/source but not independently verified here. |
| **[A] Assumption** | Planning assumption, not confirmed. |
| **[U] Unverified** | Claim/rule heard in public discourse but not confirmed by official source. |

## 3. Sources

| ID | Source | URL | Type | Notes |
|---|---|---|---|---|
| S1 | Bangladesh Railway e-ticketing home | https://eticket.railway.gov.bd/ | Official | Channel, payment methods, instructions, disclaimer |
| S2 | BR e-ticketing terms & conditions | https://eticket.railway.gov.bd/terms-and-conditions | Official | Limits, refunds, NID/rules |
| S3 | BR e-ticketing train information | https://eticket.railway.gov.bd/train-information | Official | Train info lookup (JS-rendered; limited extract) |
| S4 | BR e-ticketing login/registration pages | https://eticket.railway.gov.bd/login/en, https://eticket.railway.gov.bd/register/en | Official | Account flow exists (JS-rendered) |
| S5 | Bangladesh Railway Information Book 2024 | https://railway.portal.gov.bd/ (official PDF hosted on portal object storage) | Official | Passenger volumes, intercity counts, trains |
| S6 | Bangladesh Railway Information Book 2023 | https://railway.portal.gov.bd/ (official PDF hosted on portal object storage) | Official | Historical comparison |
| S7 | Rail Sheba (Google Play) | https://play.google.com/store/apps/details?id=com.shohoz.dtrainpwa | Official app listing | App channel, features; reviews are self-selected [U] |
| S8 | Rail Sheba (App Store) | https://apps.apple.com/us/app/rail-sheba/id6499584782 | Official app listing | iOS channel; reviews are self-selected [U] |
| S9 | Prothom Alo (2023-04-08) | https://en.prothomalo.com/bangladesh/city/l9inz745lu | Media | Eid server/payment complaints [R/U] |
| S10 | The Business Standard (2022-04-23) | https://www.tbsnews.net/bangladesh/transport/many-return-empty-handed-eid-train-tickets-sold-out-hours-408418 | Media | Sell-out/counter pressure [R] |
| S11 | Dhaka Tribune (2022-04-24) | https://www.dhakatribune.com/bangladesh/dhaka/268848/ | Media | Sell-out/AC quota [R] |
| S12 | TBS (2026-03-17) | https://www.tbsnews.net/bangladesh/train-ticket-woes-passengers-battle-online-system-and-unauthorised-sales-1389656 | Media | Complaints/scalping allegations [R/U] |
| S13 | Daily Star (2026-10-24) | https://www.thedailystar.net/news/bangladesh/news/shohoz-under-railway-scrutiny-over-ticket-scams-4306071 | Media | Audit/bot allegations; contract/tender context [R/U] |
| S14 | TBS (2026-10-26) | https://www.tbsnews.net/bangladesh/transport/railway-invite-fresh-online-ticketing-tender-feb-1583811 | Media | New tender planned [R] |
| S15 | bdnews24 (2025-03-20) | https://bdnews24.com/bangladesh/cdee20f486c6 | Media | Online sales volume, Shohoz share claim [R] |

## 4. Findings

### 4.1 Official ticketing channels

| ID | Finding | Label | Source |
|---|---|---|---|
| F-CH-01 | Official online ticketing is at `eticket.railway.gov.bd`. | F | S1 |
| F-CH-02 | Mobile app is "Rail Sheba" (official BR app listing). | F | S7, S8 |
| F-CH-03 | Tickets can also be bought at authorised railway ticket counters. | F | S1, S2 |
| F-CH-04 | BR warns against unauthorised websites/apps/pages/persons; BR disclaims liability for fraud/loss from unauthorised channels. | F | S1 |
| F-CH-05 | The site states tickets are issued by BR's CCSRTS and operated/maintained by Shohoz-Synesis-Vincen JV. | F | S1 |
| F-CH-06 | Current contract/tender replacement is reported around Jan-Feb 2027 window. | R | S13, S14 |

### 4.2 Trains and service types

| ID | Finding | Label | Source |
|---|---|---|---|
| F-TR-01 | BR carried 74.114M passengers in FY 2023-24 (73.592M FY 2022-23). | F | S5 |
| F-TR-02 | BR has 102 intercity trains (Information Book 2024). Intercity carries ~62.16% of passengers and ~61.92% of passenger-traffic earnings. | F | S5 |
| F-TR-03 | Intercity, mail/express and local/commuter services exist in BR statistics. | F | S5, S6 |
| F-TR-04 | Exact current active train list per day is not fully extractable from static public pages reviewed; train-information page is dynamic. | U | S3 |

### 4.3 Stations and routes

| ID | Finding | Label | Source |
|---|---|---|---|
| F-SR-01 | The ticketing site provides origin/destination station selection (search UI). | F | S1 |
| F-SR-02 | A complete official machine-readable station list/API was not found in public sources reviewed. | U | S1, S3 |
| F-SR-03 | Routes/schedules are published through BR portal timetables and e-ticket search; full current route graph not extracted. | A/U | S3, S5 |

### 4.4 Schedules

| ID | Finding | Label | Source |
|---|---|---|---|
| F-SC-01 | Train schedules/timetables are published by BR (portal) and exposed through e-ticket search. | F | S3, S5 |
| F-SC-02 | Real-time seat availability appears only in the booking flow (login/search required for live state). | A | S1 |
| F-SC-03 | No public schedule API was identified. | U | S1-S4 |

### 4.5 Classes / seat types

| ID | Finding | Label | Source |
|---|---|---|---|
| F-CL-01 | Site lists classes including: AC_B, AC_S, SNIGDHA, F_BERTH, F_SEAT, F_CHAIR, S_CHAIR, SHOVAN, SHULOV, AC_CHAIR. | F | S1 |
| F-CL-02 | Class availability depends on train/route. | A | S1, S3 |
| F-CL-03 | Fare differs by class; official fare table per route/class not extracted as a complete dataset. | U | S1, S2 |

### 4.6 Seat allocation

| ID | Finding | Label | Source |
|---|---|---|---|
| F-SA-01 | Online flow is search -> select train/seat -> pay (site/app description). | F | S1, S7 |
| F-SA-02 | Seat selection is offered in the online flow ("choose your seats"). | F | S1 |
| F-SA-03 | Exact hold/seat-lock duration before payment is not stated in the public terms reviewed. | U | S1, S2 |
| F-SA-04 | No public rule found for waitlist/auto-upgrade/RAC-equivalent. | U | S2 |

### 4.7 Booking rules

| ID | Finding | Label | Source |
|---|---|---|---|
| F-BK-01 | Tickets can be bought online 10 days in advance. | F | S1 |
| F-BK-02 | Max 4 tickets (seats) in a single transaction. | F | S2 |
| F-BK-03 | Max 2 transactions per day; max 8 tickets/day; different train/origin/destination for the two transactions as stated. | F | S2 |
| F-BK-04 | Eid journey: 1 transaction, max 4 seats for specified periods; Eid tickets non-refundable (as stated for those periods). | F | S2 |
| F-BK-05 | NID/identity verification is used in the modern system (also widely reported; exact current field rules are in flow). | R/U | S1, S12 |
| F-BK-06 | Booking requires account/login; registration exists. | F | S1, S4 |

### 4.8 Payments

| ID | Finding | Label | Source |
|---|---|---|---|
| F-PY-01 | Payment methods shown: bKash, Nagad, Rocket, Upay, Visa, Mastercard, AMEX, DBBL Nexus (and "Tap" appears in current site text). | F | S1 |
| F-PY-02 | Payment is online for e-ticket purchase. | F | S1 |
| F-PY-03 | On failed payment/transaction, deducted amount is refunded by bank/MFS provider within 8 business days (per site instructions). | F | S1 |
| F-PY-04 | If money deducted but no ticket confirmation, refund by bank/MFS within 8 business days (per site). | F | S1 |

### 4.9 Ticket delivery / confirmation

| ID | Finding | Label | Source |
|---|---|---|---|
| F-TK-01 | Ticket copy is sent by email; users should check spam/junk. | F | S1 |
| F-TK-02 | Ticket can be downloaded from purchase history after login. | F | S1 |
| F-TK-03 | Rail Sheba also stores tickets/history. | F | S7 |

### 4.10 Cancellations and refunds

| ID | Finding | Label | Source |
|---|---|---|---|
| F-RF-01 | Refund rules are time-based relative to departure. | F | S2 |
| F-RF-02 | >48 hours before departure: deduct BDT 40 or 10% of fare, whichever higher. | F | S2 |
| F-RF-03 | <48h and >24h: BDT 40 or 25%, whichever higher. | F | S2 |
| F-RF-04 | <24h and >12h: BDT 40 or 50%, whichever higher. | F | S2 |
| F-RF-05 | <12h and >6h: BDT 40 or 75%, whichever higher. | F | S2 |
| F-RF-06 | <6 hours: no refund. | F | S2 |
| F-RF-07 | Service charge for online purchase is non-refundable. | F | S2 |
| F-RF-08 | Certain promotional/discounted/special-case tickets may be non-refundable per terms. | F | S2 |
| F-RF-09 | Refund processing time/method details beyond "as per gateway/bank process" not fully specified in extracted terms. | U | S2 |

### 4.11 Operational pain points (reported)

| ID | Finding | Label | Source |
|---|---|---|---|
| F-OP-01 | Server overload/payment failures during Eid demand are repeatedly reported. | R/U | S9, S10, S11, S12 |
| F-OP-02 | Tickets selling out within minutes is repeatedly reported. | R | S10, S11, S12 |
| F-OP-03 | Scalping/bot/insider-collusion allegations exist; audit/investigation reported, not a final adjudication in sources reviewed. | R/U | S12, S13 |
| F-OP-04 | Rail Sheba reviews report login/OTP/payment/update issues; reviews are self-selected. | U | S7, S8 |

## 5. Assumptions (explicit)

| ID | Assumption | Label |
|---|---|---|
| A1 | "Choose your seats" means seat selection is available for supported trains/classes, but exact rules vary by service. | A |
| A2 | Live availability is authoritative only inside BR systems; public pages do not expose full inventory. | A |
| A3 | Fare calculation is owned by BR and depends on route/class/quota; no public API should be assumed. | A |
| A4 | For MVP demo, we must not mimic BR branding or claim real inventory. | A |

## 6. Unverified / unknown

| ID | Unknown |
|---|---|
| U1 | Public API endpoints for search/booking/payment/status. |
| U2 | Seat-hold timeout duration. |
| U3 | Full current station list and route graph in machine-readable form. |
| U4 | Complete fare table by route/class. |
| U5 | Rules for children, concessions, quota, luggage, name changes, partial cancellation. |
| U6 | Exact identity fields currently mandatory in all flows (NID/birth cert/passport cases). |
| U7 | Refund settlement SLA by method (bKash/Nagad/card) in practice. |
| U8 | Whether "Tap" and all listed methods are active for every flow. |
| U9 | Official definition of "transaction/day" enforcement edge cases. |
