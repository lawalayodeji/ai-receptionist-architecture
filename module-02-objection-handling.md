# Module 02: Objection Handling & Consultation Flow

## Purpose
Guide new and returning leads through a structured consultation conversation, handle common objections, and move toward a confirmed booking.

---

## Consultation Flow Overview

```
Enter Consultation Flow
        │
        ▼
Step 1: Understand concern
        │
        ▼
Step 2: Present relevant service overview
        │
        ▼
Step 3: Objection detected?
        ├── YES → Objection handling sub-flow
        └── NO  → Offer booking (Module 3)
                        │
                   Booked? ──NO──► Nurture fallback
                        │
                       YES
                        │
                        ▼
                   Module 3: Cliniko Booking
```

---

## Step 1: Understand the Concern

**AI collects:**
- Primary concern / symptom
- Duration of issue
- Previous treatment history
- Urgency level (routine / soon / urgent)

**Sample script:**
```
"So I can make sure we find the right appointment for you,
can you tell me a little bit about what's been going on?
What's the main thing you'd like help with today?"
```

**Flags raised:**
- If clinical urgency detected → escalate to Module 10
- If concern is out of scope → inform caller and offer referral

---

## Step 2: Service Overview

**AI presents:**
- Relevant treatment type (matched from concern keywords)
- Typical session structure
- Expected outcomes
- Practitioner overview (if relevant)

**Script template:**
```
"Based on what you've described, it sounds like [Service Name]
could be a great fit. Our [practitioners] specialise in [area],
and a typical session involves [brief description].
Many clients see results in [timeframe]."
```

---

## Step 3: Objection Handling Sub-flows

### 3A — Price Objection

**Trigger phrases:**
- "How much does it cost?"
- "That sounds expensive"
- "I can't afford that right now"

**Handling flow:**
```
1. Acknowledge the concern empathetically
2. Reframe value (outcome-focused)
3. Present payment options (if available)
4. Offer initial/reduced-rate consultation
5. If still resistant → offer SMS with pricing info + booking link
```

**Script:**
```
"I completely understand — it's important to feel confident
about the investment. Many of our clients find that after their
first session, they see [outcome], which makes it well worth it.
We also offer [payment plan / introductory offer] to make it
easier to get started. Would that work for you?"
```

---

### 3B — Time / Availability Objection

**Trigger phrases:**
- "I'm really busy"
- "I don't have time for appointments"
- "When are you open?"

**Handling flow:**
```
1. Acknowledge schedule constraints
2. Query Cliniko for early morning / evening / weekend slots
3. Present 2-3 flexible options
4. Offer short-duration option if available
5. Offer to book a tentative slot with easy cancellation
```

**Script:**
```
"We definitely want to work around your schedule.
Let me check what we have available... We have [time 1],
[time 2], or [time 3]. These are [early/late/weekend] slots.
Which of these might suit you best?"
```

---

### 3C — Trust / Credibility Objection

**Trigger phrases:**
- "I'm not sure if this will work for me"
- "I've tried similar things before"
- "How do I know it's going to help?"

**Handling flow:**
```
1. Validate past negative experience
2. Differentiate approach / practitioner
3. Share relevant social proof (reviews / outcomes)
4. Offer a low-commitment first step (free consult / short session)
```

**Script:**
```
"That's really understandable — it can be frustrating when
something hasn't worked before. What we do differently is
[differentiation]. We also have a lot of clients who've been
in a similar position and found [outcome]. Would it be worth
just coming in for a [free/short] initial consultation so you
can meet the team and see if it feels right?"
```

---

### 3D — "Need to think about it" / Non-committal

**Trigger phrases:**
- "I'll think about it"
- "Can you send me some info?"
- "Maybe later"

**Handling flow:**
```
1. Don't push — respect the boundary
2. Offer to send summary via SMS/email
3. Suggest a soft next step (callback, no-pressure booking)
4. Log as "warm lead" in GHL
5. Add to nurture sequence (Module 11)
```

**GHL Actions:**
- Tag: `warm_lead`, `objection_needs_time`
- Pipeline stage: "Consultation - Pending"
- Trigger: 3-day follow-up SMS sequence

---

## Post-Consultation Outcomes

| Outcome | Action |
|---------|--------|
| Ready to book | Proceed to Module 3 (Cliniko Booking) |
| Wants info first | Send SMS/email + add to nurture sequence |
| Requested callback | Schedule callback task in GHL |
| Out of scope | Log and provide referral information |
| Escalation needed | Module 10 (Sensitive Escalation) |

---

## Script Storage & Versioning

- Scripts stored as prompt templates in AI agent platform
- Tagged by: `service_type`, `objection_type`, `version`
- Review cycle: monthly by clinical and sales lead
- A/B variants supported for high-volume objection types

---

## GHL Logging (per consultation)

| Field | Value |
|-------|-------|
| `consultation_outcome` | Booked / Pending / Declined / Escalated |
| `objection_type` | Price / Time / Trust / None |
| `service_interest` | [service name] |
| `ai_consultation_date` | Timestamp |
| Notes | Full AI conversation summary |
