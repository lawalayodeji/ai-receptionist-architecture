# Module 12: Cliniko Data Sync via Middleware

## Purpose
Maintain accurate, real-time synchronisation between Cliniko (source of clinical/appointment truth) and GHL (CRM and marketing platform) via a middleware service.

---

## Sync Architecture Overview

```
┌─────────────┐        ┌──────────────────┐        ┌─────────────┐
│   Cliniko   │◄──────►│   Middleware     │◄──────►│     GHL     │
│             │        │  Sync Service    │        │             │
│ Patients    │  API   │                  │  API   │  Contacts   │
│ Appointments│◄──────►│  - Webhook relay │◄──────►│  Custom     │
│ Attendances │        │  - Field mapping │        │  Fields     │
│ Cancels     │        │  - Nightly sync  │        │  Tags       │
└─────────────┘        │  - Error retry   │        │  Pipeline   │
                       └──────────────────┘        └─────────────┘
```

---

## Sync Method 1: Real-Time Webhooks

### Cliniko Webhook Events

| Event | Cliniko Webhook | Action in GHL |
|-------|-----------------|---------------|
| `appointment.created` | Patient books appointment | Update `next_appointment_date`, tag `booked`, pipeline stage |
| `appointment.cancelled` | Appointment cancelled | Update fields, tag `cancelled`, create task |
| `appointment.did_not_attend` | No-show recorded | Tag `no_show`, pipeline → "No Show", create re-engagement task |
| `appointment.attended` | Attendance confirmed | Tag `attended`, trigger welfare flow (Module 7) |
| `patient.created` | New patient in Cliniko | Create / match GHL contact, populate `cliniko_patient_id` |
| `patient.updated` | Patient details changed | Sync email, phone, name to GHL contact |

### Webhook Relay Flow

```
Cliniko emits webhook
        │
        ▼
Middleware webhook listener
  POST /webhooks/cliniko/{event_type}
        │
        ▼
Validate signature / authenticate
        │
        ▼
Map Cliniko payload → GHL field structure
        │
        ▼
GHL API call(s): update contact, tags, pipeline
        │
        ▼
Log result (success / error)
        │
  Error? → Retry (exponential backoff, max 3 attempts)
        │
  Still failing? → Alert via monitoring + create manual review task
```

---

## Sync Method 2: Nightly Full Sync

**Schedule:** Daily at 01:00 AM (clinic timezone)

**Steps:**

```
1. Fetch all patients from Cliniko
   GET /patients?page=1&per_page=100 (paginate)

2. For each patient:
   a. Match to GHL contact (by email or phone)
   b. If no match: create GHL contact
   c. Fetch appointments: GET /appointments?patient_id={id}
   d. Calculate:
      - last_appointment_date
      - next_appointment_date
      - days_since_last_appointment
      - rebooking_due (boolean)
   e. Update GHL custom fields
   f. Apply/remove tags based on state

3. Flag contacts for rebooking campaigns (Module 8)
4. Log sync summary: X patients processed, Y updated, Z errors
```

---

## Field Mapping: Cliniko → GHL

| Cliniko Field | GHL Custom Field | Notes |
|---------------|------------------|-------|
| `patient.id` | `cliniko_patient_id` | Primary link key |
| `patient.first_name` | `first_name` | |
| `patient.last_name` | `last_name` | |
| `patient.email` | `email` | |
| `patient.phone_numbers[0].number` | `phone` | Primary phone |
| `patient.date_of_birth` | `date_of_birth` | |
| `appointment.starts_at` (last) | `last_appointment_date` | |
| `appointment.starts_at` (next) | `next_appointment_date` | |
| `appointment.appointment_type.name` | `last_treatment_type` | |
| `appointment.practitioner.last_name` | `last_practitioner` | |
| `appointment.id` (last) | `last_appointment_id` | |
| `appointment.id` (next) | `next_appointment_id` | |

---

## GHL Tags Applied by Sync

| Tag | Condition |
|-----|-----------|
| `has_upcoming_appointment` | Next appointment exists |
| `no_upcoming_appointment` | No future appointment in Cliniko |
| `attended` | Last appointment marked attended |
| `no_show` | Last appointment marked did not attend |
| `cancelled` | Last appointment was cancelled |
| `rebooking_due` | Interval elapsed, no upcoming appointment |
| `lapsed_client` | 90+ days since last appointment |
| `new_cliniko_patient` | Created in Cliniko < 7 days ago |

---

## Middleware Service Specification

### Tech Stack

| Component | Choice |
|-----------|--------|
| Language | Node.js (TypeScript) or Python |
| Framework | Express / FastAPI |
| Hosting | Railway / Render / AWS Lambda |
| Database (state) | Redis (for dedup / rate limiting) |
| Queue | Bull (Node) / Celery (Python) for retry logic |
| Logging | Winston / Loguru → Logtail / Datadog |
| Secrets | Environment variables via Doppler / Railway |

### API Authentication

```env
CLINIKO_API_KEY=xxxxxxxxxxxx
CLINIKO_BASE_URL=https://api.cliniko.com/v1
CLINIKO_WEBHOOK_SECRET=xxxxxxxxxxxx

GHL_API_KEY=xxxxxxxxxxxx
GHL_BASE_URL=https://rest.gohighlevel.com/v1
GHL_LOCATION_ID=xxxxxxxxxxxx
```

### Rate Limiting Handling

- Cliniko: 200 requests/min — implement request queue with 300ms spacing
- GHL: 100 requests/min (per location) — queue with 600ms spacing
- Both: implement exponential backoff on 429 responses

---

## Error Handling & Alerting

| Error Type | Handling |
|------------|----------|
| Cliniko API timeout | Retry x3, then alert |
| GHL API timeout | Retry x3, then alert |
| Contact not found in GHL | Create new contact, log warning |
| Duplicate patient detected | Log ambiguity, use most recently active, alert admin |
| Sync job failure | Alert via email/Slack, log full error stack |
| Webhook signature mismatch | Reject, log, alert |

---

## Monitoring Dashboard

Recommended metrics to track:

| Metric | Alert Threshold |
|--------|----------------|
| Webhook processing lag | > 30 seconds |
| Nightly sync duration | > 30 minutes |
| Sync error rate | > 2% |
| GHL API error rate | > 1% |
| Cliniko API error rate | > 1% |
| Unmatched patient records | > 10 per sync |

---

## Data Integrity Rules

1. Cliniko is **source of truth** for appointment data — never overwrite with GHL data
2. GHL is **source of truth** for marketing/contact preferences — never overwrite DND with Cliniko data
3. On conflict: log both values, alert admin, do not auto-resolve
4. Patient PII synced over HTTPS only — never logged in plain text
5. Sync logs retained for 90 days minimum
