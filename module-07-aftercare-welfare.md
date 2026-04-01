# Module 07: Aftercare & Welfare Calls

## Purpose
Schedule and execute outbound AI welfare calls on specified days post-treatment to check patient wellbeing, detect concerns early, and strengthen client relationships.

---

## Trigger

```
Cliniko: appointment status → "Attended"
        │
        ▼
Cliniko webhook → Middleware
        │
        ▼
Middleware reads: treatment type, appointment date, patient_id
        │
        ▼
Look up welfare call schedule (by treatment type)
        │
        ▼
Create GHL scheduled tasks for each welfare day
        │
        ▼
On each due date: AI agent outbound welfare call
```

---

## Welfare Call Schedule (Configurable by Treatment Type)

| Treatment Type | Day 1 Call | Day 3 Call | Day 7 Call | Day 14 Call |
|----------------|-----------|-----------|-----------|------------|
| Physio (initial) | Yes | Yes | Yes | No |
| Sports massage | Yes | No | Yes | No |
| Deep tissue massage | Yes | No | No | No |
| Acupuncture | Yes | Yes | No | No |
| Post-surgical rehab | Yes | Yes | Yes | Yes |
| Free consult | No | No | No | No |

Configuration stored as JSON in middleware:

```json
{
  "physio_initial": {
    "welfare_days": [1, 3, 7],
    "script_template": "welfare_physio_standard"
  },
  "post_surgical_rehab": {
    "welfare_days": [1, 3, 7, 14],
    "script_template": "welfare_surgical_intensive"
  }
}
```

---

## Welfare Call Flow

```
Welfare call scheduled date reached
        │
        ▼
Suppression check (Module 13)
  ├── Active call in progress? → delay 30 min, retry
  ├── DND flag? → suppress, log suppression
  ├── Outside calling hours? → reschedule to next window
  └── CLEAR → proceed
        │
        ▼
AI agent initiates outbound call
        │
        ▼
Call answered?
  ├── YES → Welfare script (treatment-specific)
  └── NO  → Voicemail drop (Module 9) + SMS fallback
```

---

## Welfare Call Scripts

### Standard Welfare Script

```
"Hi [First Name], this is [AI Name] from [Clinic Name].
I'm just calling to check in after your [treatment type] on [date].
How are you feeling — any soreness or discomfort that's carried over?"

[Patient responds]

→ Follow-up questions (from script template):
  - "On a scale of 1–10, how would you rate your recovery?"
  - "Have you been able to do the exercises we recommended?"
  - "Is there anything you're concerned about?"
```

---

## Outcome Routing

| Outcome | Action |
|---------|--------|
| All good / positive | Log positive outcome, offer rebooking (Module 8) |
| Mild soreness (expected) | Reassure, log, no escalation |
| Unexpected pain / concern | Escalate to staff (Module 10), task created |
| Emergency / serious symptom | Immediate escalation (Module 10), advise 999/A&E if needed |
| No answer | SMS welfare check sent (Module 9), log attempt |
| Request rebooking | Module 3 booking flow triggered |

---

## Concern Detection Keywords

Trigger escalation (Module 10) if detected:

```
"severe pain", "can't move", "worse than before", "swelling",
"infection", "bleeding", "allergic reaction", "numbness",
"I'm worried", "something's wrong", "should I go to hospital"
```

---

## GHL Logging Per Welfare Call

| Field | Value |
|-------|-------|
| `welfare_call_day` | Day number (1, 3, 7, 14) |
| `welfare_call_outcome` | `positive` / `concern_raised` / `escalated` / `no_answer` |
| `welfare_call_date` | Timestamp |
| `recovery_score` | 1–10 (patient self-reported) |
| Notes | AI summary of welfare conversation |
| Tag | `welfare_day_{n}_complete` |

---

## Scheduling in GHL

Each welfare call is scheduled as a GHL workflow with delayed trigger:

```
Workflow: "Welfare Call Scheduler"
  Trigger: Contact tag added → "attended"
  Delay: [n] days (per treatment config)
  Action: Webhook → Middleware → AI agent outbound call
```

Alternative: Middleware creates GHL tasks with future due dates — staff or automation reviews daily.

---

## Rebooking Prompt (Post-Welfare)

If patient outcome is positive and no upcoming appointment:

```
"Glad to hear you're feeling better! [Practitioner] recommends
a follow-up in [X weeks] to keep the progress going.
Shall I check availability for you now?"

→ If yes: Module 3 booking flow
→ If not now: SMS follow-up with booking link (Module 11)
```
