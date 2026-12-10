# Open Questions — Bangladesh Railway Ticketing Research

## 1. Document control

| Field | Value |
|---|---|
| Date | 2026-12-04 |
| Status | Open (research gaps) |

## 2. Open questions

### 2.1 Blocking for real-world integration (not MVP demo)

| ID | Question | Why it matters | Evidence | Next step |
|---|---|---|---|---|
| OQ-01 | Is there any lawful/public API or partner feed for stations, schedules, availability, fares, and booking? | No public API found. | U | Formal partner/tender channel only. |
| OQ-02 | What is the authoritative source for train schedules and fares? | Portal/e-ticket display exists, but extractable official dataset not confirmed. | U | Request official data through authorised channel. |
| OQ-03 | Can a third party legally sell BR tickets? | Current channel appears exclusive/contracted. | R | Legal/procurement review. |

### 2.2 Booking-flow unknowns

| ID | Question | Evidence |
|---|---|---|
| OQ-04 | What is the seat-hold timeout? (BR site shows selection+pay, but timeout not found.) | U |
| OQ-05 | Is seat selection available for all classes/trains or only some? | U |
| OQ-06 | How are quotas handled (if any) for ladies/disabled/official/other? | U |
| OQ-07 | Can one passenger name be changed after booking? | U |
| OQ-08 | Are partial cancellations (some seats in one PNR) supported? Public reviews complain it is missing; official rule not confirmed. | U |
| OQ-09 | What are rules for children/infants, concessions, and ID requirements at travel? | U |
| OQ-10 | What happens when payment succeeds after seat lock expires? | U |

### 2.3 Payments/refunds unknowns

| ID | Question | Evidence |
|---|---|---|
| OQ-11 | Which payment methods are currently active by channel (web vs app) and by issuer? | U |
| OQ-12 | What is the actual refund settlement SLA by bKash/Nagad/card/bank? Terms mention 8 business days for gateway-refund cases; full matrix unclear. | F/U |
| OQ-13 | Are service charges always non-refundable in every case? Terms indicate non-refundable. | F |
| OQ-14 | How are failed-but-deducted transactions reconciled and communicated? | U |

### 2.4 Data/privacy unknowns

| ID | Question | Evidence |
|---|---|---|
| OQ-15 | What personal data is mandatory (NID, DOB, mobile, email)? Registration exists; full mandatory-field matrix not confirmed. | U |
| OQ-16 | What is the retention and disclosure policy for passenger PII? | U |
| OQ-17 | What audit/access controls exist for operator/admin roles? Internal; not public. | U |

### 2.5 Reliability/abuse unknowns

| ID | Question | Evidence |
|---|---|---|
| OQ-18 | What anti-bot/rate-limit controls are officially in place? Allegations exist; controls not publicly detailed. | U |
| OQ-19 | How are scalping/fraud incidents handled operationally? | U |
| OQ-20 | What peak-load SLO/SLA does the official platform target? | U |

## 3. MVP decisions (safe defaults for demo)

| ID | Decision | Label |
|---|---|---|
| D1 | Demo only, no real BR inventory. | A |
| D2 | Synthetic labelled data. | A |
| D3 | No seat numbers/classes in MVP. | Confirmed |
| D4 | Fixed 100 capacity. | Confirmed |
| D5 | 10-minute hold. | Deferred (future scope, FS-01) |
| D6 | SSLCommerz, BDT. | Confirmed |
| D7 | No verification gate, no password reset. | Confirmed |
| D8 | No cancellation/waitlist; refunds are manual within 48 hours for paid-unfulfilled bookings; automation deferred. | Confirmed |

## 4. Suggested next validation steps

| ID | Step | Reference |
|---|---|---|
| NVS-01 | Interview passengers/operators/inspectors. | `docs/product-discovery/validation-plan.md` |
| NVS-02 | If real product is considered, pursue authorised BR partnership/tender and legal review. | - |
| NVS-03 | Run SSLCommerz sandbox and reconciliation tests. | - |
| NVS-04 | Usability-test hold, email/history, and multi-passenger name entry. | - |
