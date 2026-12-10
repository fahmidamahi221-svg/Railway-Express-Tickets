# User Personas — Railway Express Tickets

## 1. Document control

| Field | Value |
|---|---|
| Date | 2026-12-04 |
| Status | Draft |
| Basis | Desk research + confirmed MVP decisions. Personas are planning tools; they must be validated with real interviews. |

## 2. Persona summary

| ID | Persona | Role | Primary context |
|---|---|---|---|
| P-01 | Rahima Akter | Primary passenger | Eid/homebound migrant; books for self/family |
| P-02 | Tanvir Hasan | Secondary passenger | Frequent intercity traveller |
| P-03 | Nusrat Jahan | Passenger | Family/group organiser booking for others |
| P-04 | Farhan Rahman | Operator | Railway operations/commercial staff |
| P-05 | Shirin Sultana | Ticket inspector | Boarding/platform verification |
| P-06 | Adnan Kabir | Admin | Platform administrator/support lead |

## 3. Personas

### 3.1 P-01 — Rahima Akter (Primary passenger: Eid/homebound migrant)

| Field | Detail |
|---|---|
| Age / context | 24, garment worker in Dhaka, travels home to Rangpur for Eid/family visits |
| Device/access | Shared mid-range Android, mobile data, bKash user |
| Language | Bangla-first |
| Digital confidence | Moderate; uses social apps and mobile money |

**Goals**
- Get a confirmed seat for a specific date before tickets sell out.
- Book for herself and family members in one transaction.
- Know immediately whether payment succeeded.

**Pain points**
- Tickets disappear quickly at release time. [F]
- Confusing errors and fear of money deducted without ticket. [U]
- Cannot navigate complex class/seat choices under pressure.
- Long queues/counter travel if online fails. [F]

**Jobs to be done**
- "When I find a train, help me secure seats quickly and prove I paid."
- "When I book for family, let me enter each person's name clearly."

**MVP implications**
- Public search, minimal steps, clear availability; a 10-minute hold countdown is a future enhancement.
- One name per ticket; quantity-based booking.
- Clear pending/confirmed/expired states.
- Bangla-first UI, low-bandwidth pages.

### 3.2 P-02 — Tanvir Hasan (Secondary passenger: frequent intercity traveller)

| Field | Detail |
|---|---|
| Age / context | 31, private-sector employee, Dhaka-Chattogram 1-2 times/month |
| Device/access | Personal Android/iPhone, reliable internet, card and bKash |
| Language | Bangla/English |
| Digital confidence | High |

**Goals**
- Book fast with predictable total price.
- Receive a reliable confirmation and receipt.
- Reuse booking history.

**Pain points**
- Slow checkout during peak times. [F/U]
- Unclear ticket status after payment. [U]
- Hard to retrieve past booking details.

**Jobs to be done**
- "When I travel for work, let me book and confirm in under 3 minutes."

**MVP implications**
- Fast search and checkout.
- Booking history as authoritative record.
- Download/resend confirmation.

### 3.3 P-03 — Nusrat Jahan (Passenger: family/group organiser)

| Field | Detail |
|---|---|
| Age / context | 36, books travel for parents/children |
| Device/access | Smartphone + laptop |
| Language | Bangla/English |
| Digital confidence | Moderate-high |

**Goals**
- Buy multiple tickets together.
- Enter correct names for each traveller.
- Avoid mistakes that block boarding.

**Pain points**
- Name/ticket mismatch anxiety.
- No clear group booking summary before payment.
- Partial cancellation unavailable in existing channels. [U] (out of MVP)

**Jobs to be done**
- "When I book for others, show me exactly who is on each ticket before I pay."

**MVP implications**
- Passenger name list review step.
- Confirmation email includes all passenger names.
- No manual booking; account holder owns booking.

### 3.4 P-04 — Farhan Rahman (Operator)

| Field | Detail |
|---|---|
| Age / context | 40, railway operations/commercial staff |
| Device/access | Desktop/laptop, office internet |
| Language | Bangla/English |
| Digital confidence | Moderate |

**Goals**
- Publish and update train schedules/fares accurately.
- Avoid overselling and fare disputes.
- See booking status without risky manual edits.

**Pain points**
- Manual processes create errors.
- Pressure during peak demand.
- Lack of auditability for changes.

**Jobs to be done**
- "When schedule/fare changes, let me update it safely without breaking sold tickets."

**MVP implications**
- Operator console for train CRUD (except capacity).
- Read-only booking view.
- Snapshotting protects confirmed bookings.
- Audit log for changes.

### 3.5 P-05 — Shirin Sultana (Ticket inspector / verifier)

| Field | Detail |
|---|---|
| Age / context | 29, checks tickets at boarding/platform |
| Device/access | Phone/tablet, variable connectivity |
| Language | Bangla |
| Digital confidence | Moderate |

**Goals**
- Verify a passenger quickly.
- Confirm booking is real, confirmed, and matches train/date.

**Pain points**
- Fake screenshots/PDFs and disputed tickets.
- Slow lookup or unclear status.

**Jobs to be done**
- "When a passenger shows a reference, tell me instantly if it's valid for this train."

**MVP implications**
- Read-only lookup by booking reference.
- Show status, train, date/time, quantity, passenger names.
- No state-changing actions in MVP.
- Audit inspector lookups.

### 3.6 P-06 — Adnan Kabir (Admin)

| Field | Detail |
|---|---|
| Age / context | 34, platform administrator/support lead |
| Device/access | Desktop |
| Language | English/Bangla |
| Digital confidence | High |

**Goals**
- Control access safely.
- Resolve payment/booking incidents.
- Maintain auditability.

**Pain points**
- Payment mismatch cases.
- Role misuse risk.
- No clear reversal workflow.

**Jobs to be done**
- "When something goes wrong, give me evidence and a safe recovery path."

**MVP implications**
- User/role management.
- Audit log.
- Manual payment case oversight (48-hour refund promise).
- No manual booking creation.

## 4. Validation priorities

| ID | Validation priority | Label |
|---|---|---|
| VP-01 | Confirm whether passengers trust a non-official demo/brand. | H |
| VP-02 | Confirm email-as-ticket is sufficient vs SMS need. | H |
| VP-03 | Confirm inspector lookup fields are enough for real verification. | H |
| VP-04 | Confirm operator workflow for fixed-fare, fixed-capacity trains. | H |
| VP-05 | Recruit participants outside Dhaka and outside high-digital-literacy groups. | A |
