# Module 10: Real-Time Sensitive Case Escalation

## Purpose
Detect and immediately escalate sensitive, urgent, or distressing situations during AI-handled calls to ensure patient safety and duty-of-care compliance.

---

## Detection Triggers

### Keyword Detection (real-time NLP)

**Clinical / Safety Emergency:**
```
"can't breathe", "chest pain", "heart attack", "allergic reaction",
"anaphylaxis", "severe bleeding", "can't feel", "numbness in face",
"stroke", "unconscious", "fitting", "ambulance"
```

**Mental Health / Welfare:**
```
"suicidal", "want to die", "self harm", "harming myself",
"can't go on", "no point", "end it all", "crisis"
```

**Distress / Urgent Concern:**
```
"I'm scared", "something's very wrong", "worse than before",
"severe pain", "unbearable", "I need help now"
```

**Human Request:**
```
"speak to a real person", "I need to talk to someone",
"transfer me", "can I speak to a human", "this is urgent"
```

### Sentiment-Based Detection
- Sentiment score drops below 0.2 (highly negative)
- Rapid speech pattern change detected (distress signal)
- Extended silence (> 8 seconds) mid-conversation

---

## Real-Time Escalation Flow

```
Trigger detected mid-call
        │
        ▼
AI agent: immediate empathetic response
  "I want to make sure you get the right support.
   Let me connect you with a team member right now."
        │
        ▼  (parallel actions)
┌──────────────────────────────────────────────────────┐
│                  PARALLEL ACTIONS                     │
│                                                      │
│  ① Live call transfer → on-call staff number        │
│  ② GHL task: "URGENT: Sensitive case — [Name]"       │
│     Due: Now + 15 min | Priority: Urgent             │
│  ③ SMS alert → designated staff mobile               │
│     "URGENT: [Name] on call — sensitive case.        │
│      Check GHL task now."                            │
│  ④ Email alert → clinic manager                     │
│     Full call context + trigger reason               │
│  ⑤ Contact tagged: `sensitive_case`, `escalated`    │
│  ⑥ Pipeline → "Escalated" stage                     │
└──────────────────────────────────────────────────────┘
        │
        ▼
If mental health / welfare emergency:
  AI agent also says:
  "While you wait, if this is a life-threatening emergency
   please call 999 [or local emergency number] immediately."
```

---

## Emergency Response Scripts by Type

### Clinical Emergency
```
"That sounds serious and I want to make sure you get
immediate help. I'm connecting you to a team member
right now. If this is a medical emergency, please also
call 999."
[Transfer + parallel alerts]
```

### Mental Health / Welfare
```
"Thank you for trusting us with that. You don't have to
face this alone. I'm going to connect you with someone
on our team who can help right now.

If you're in immediate danger, please call 116 123
(Samaritans) or 999."
[Transfer + parallel alerts]
```

### Distress / Urgent Concern
```
"I can hear this is really difficult and I want to make
sure you get the right support. Let me bring in one of
our team members for you now."
[Transfer + parallel alerts]
```

### Human Request
```
"Of course — I'll connect you right away."
[Immediate transfer, no delay]
```

---

## Staff Notification Details

### SMS Alert Template
```
🚨 URGENT ESCALATION
Patient: [First Name] [Last Name]
Phone: [number]
Trigger: [keyword / sentiment]
Time: [HH:MM]
Action: Answer GHL task & call patient NOW
GHL: [direct link to contact]
```

### Email Alert Template
```
Subject: URGENT — Sensitive Case Escalation: [Patient Name]

A call has been escalated due to a sensitive situation.

Patient: [Name]
Phone: [Number]
GHL Contact: [link]
Time of detection: [timestamp]
Trigger: [keyword detected / sentiment score]

Transcript excerpt:
"[last 5 lines of conversation]"

ACTION REQUIRED within 15 minutes.
If unacknowledged, a second alert will be sent to the Clinic Manager.
```

---

## SLA & Escalation Ladder

| Stage | Timeframe | Responsible |
|-------|-----------|-------------|
| First alert sent | Immediate | On-call staff |
| Task acknowledgement due | 15 minutes | On-call staff |
| Second alert (if unacknowledged) | 15 min mark | Clinic Manager |
| Third alert (if still unacknowledged) | 30 min mark | Director / Owner |
| Case review | Within 24 hours | Clinical Lead |

---

## Post-Call Protocol

1. Full transcript stored in GHL contact note
2. Tag added: `sensitive_case`, `escalation_reviewed` (once reviewed)
3. GHL task updated: outcome noted by staff
4. Contact moved to appropriate pipeline stage:
   - Resolved by staff → "Post-Treatment Follow-up" or relevant stage
   - Ongoing concern → remains in "Escalated" until clinical review
5. Incident log created (separate clinical record if required)
6. Weekly escalation review report generated

---

## Suppression of AI Contact Post-Escalation

Once `sensitive_case` tag is applied:
- All AI outbound calls suppressed (Module 13)
- All automated SMS suppressed (Module 13)
- Only human staff may initiate further contact
- Tag must be manually removed by authorised staff to re-enable AI contact

---

## Compliance Notes

- All sensitive calls flagged and stored for audit
- Staff response times logged for duty-of-care evidence
- Mental health escalations reviewed by clinical lead within 48h
- Incident reporting aligned with local regulatory requirements
- GDPR: escalation data retained for minimum 7 years
