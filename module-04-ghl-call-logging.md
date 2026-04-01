# Module 04: GHL Call Logging

## Purpose
Capture full structured data for every AI-handled call into GoHighLevel for audit, follow-up, and reporting purposes.

---

## Data Captured Per Call

| Field | Source | GHL Destination |
|-------|--------|-----------------|
| Call direction | AI agent metadata | Contact activity / note |
| Call duration (seconds) | AI agent metadata | Custom field: `last_call_duration` |
| Call outcome | AI decision | Custom field: `call_outcome` |
| Full transcript | AI STT output | Contact note (body) |
| Sentiment score | NLP analysis | Custom field: `last_call_sentiment` |
| Caller phone number | Caller ID | Contact phone field |
| GHL contact ID | Lookup result | Log reference |
| Flow triggered | Module ID | Tag: `flow_{module}` |
| Escalated? | Boolean | Tag: `escalated` (if true) |
| Booking made? | Boolean | Tag: `booked` (if true) |
| Timestamp (UTC) | System clock | Activity log |

---

## Logging Flow

```
Call ends (AI agent emits end-of-call webhook)
        │
        ▼
Middleware receives webhook payload
        │
        ▼
Map fields to GHL data model
        │
        ▼
POST /conversations/messages       ← call log entry
POST /contacts/{id}/notes          ← transcript + outcome summary
PUT  /contacts/{id}                ← update custom fields
POST /contacts/{id}/tags           ← apply outcome tags
        │
        ▼
If escalation triggered → Module 5 (task creation)
```

---

## Webhook Payload (AI Agent → Middleware)

```json
{
  "call_id": "call_abc123",
  "contact_phone": "+44XXXXXXXXXX",
  "ghl_contact_id": "abc123xyz",
  "direction": "inbound",
  "duration_seconds": 214,
  "started_at": "2026-04-01T09:15:00Z",
  "ended_at": "2026-04-01T09:18:34Z",
  "outcome": "booked",
  "flow_triggered": "module_02_consultation",
  "booking_confirmed": true,
  "appointment_id": "cliniko_appt_999",
  "escalated": false,
  "sentiment": "positive",
  "sentiment_score": 0.82,
  "transcript": "Agent: Thanks for calling... Caller: Hi I'd like to...",
  "summary": "Caller booked a 60-min physio session for 10 April at 10am."
}
```

---

## GHL API Calls Made

### 1. Log call in conversation

```http
POST /conversations/messages

Body:
{
  "type": "Call",
  "contactId": "{ghl_contact_id}",
  "direction": "inbound",
  "status": "completed",
  "duration": 214,
  "startedAt": "2026-04-01T09:15:00Z"
}
```

### 2. Add transcript as note

```http
POST /contacts/{id}/notes

Body:
{
  "body": "=== AI CALL SUMMARY ===\nOutcome: Booked\nSentiment: Positive (0.82)\nDuration: 3m 34s\n\n=== TRANSCRIPT ===\n{full_transcript}\n\n=== SUMMARY ===\n{ai_summary}"
}
```

### 3. Update custom fields

```http
PUT /contacts/{id}

Body:
{
  "customFields": [
    { "id": "last_call_date", "value": "2026-04-01" },
    { "id": "call_outcome", "value": "booked" },
    { "id": "last_call_duration", "value": "214" },
    { "id": "last_call_sentiment", "value": "positive" },
    { "id": "ai_handled", "value": "true" }
  ]
}
```

### 4. Apply tags

```http
POST /contacts/{id}/tags

Body:
{
  "tags": ["ai_handled", "booked", "inbound_call", "flow_consultation"]
}
```

---

## Call Outcome Values

| Outcome | Description | Pipeline Action |
|---------|-------------|-----------------|
| `booked` | Appointment confirmed | Move to "Appointment Scheduled" |
| `objection_pending` | Soft objection, follow-up needed | Stay / move to "Consultation Pending" |
| `declined` | Lead declined all offers | Move to "Closed Lost" (after sequence) |
| `voicemail` | Call went to voicemail | Module 9 fallback triggered |
| `escalated` | Sensitive / human-required | Move to "Escalated", Module 10 |
| `callback_requested` | Asked for callback | GHL task created |
| `wrong_number` | Not a valid lead | Tag: `invalid`, remove from pipeline |

---

## Sentiment Scoring

| Score Range | Label | GHL Value |
|-------------|-------|-----------|
| 0.7 — 1.0 | Positive | `positive` |
| 0.4 — 0.69 | Neutral | `neutral` |
| 0.0 — 0.39 | Negative | `negative` |

Negative sentiment during a call triggers:
- Real-time flag to Module 10 (sensitive check)
- Post-call: task created for staff review

---

## Reporting & Dashboards

GHL custom reports recommended:

| Report | Metric |
|--------|--------|
| Daily AI call volume | Count by date |
| Outcome breakdown | % booked / objection / escalated |
| Avg call duration | By flow type |
| Conversion rate | Calls → bookings |
| Sentiment trend | Weekly average score |
| Escalation rate | % of calls escalated |

---

## Retention & Compliance

- Transcripts stored in GHL notes (searchable, exportable)
- Raw audio: stored in AI agent platform per data retention policy
- PII handled per GDPR / local healthcare data regulations
- Audit log maintained: who accessed transcript, when
