# Module 03: Cliniko Direct Booking Integration

## Purpose
Enable the AI agent to query real-time availability from Cliniko and confirm bookings directly, without human intervention.

---

## Booking Flow

```
Lead agrees to book
        │
        ▼
Query Cliniko: available slots (next 7 days)
        │
        ▼
AI presents 3 slot options to caller
        │
        ▼
Caller selects slot
        │
        ▼
Check: existing Cliniko patient?
   ├── YES → use existing patient_id
   └── NO  → POST /patients (create new patient)
        │
        ▼
POST /appointments (confirm booking)
        │
        ▼
Cliniko sends confirmation email to patient
        │
        ▼
GHL contact updated (fields, tags, pipeline)
        │
        ▼
Trigger: appointment reminder broadcast (Module 11)
```

---

## Cliniko API Reference

### 1. Check Availability

```http
GET https://api.cliniko.com/v1/available_times
  ?appointment_type_id={id}
  &practitioner_id={id}       # optional
  &from={YYYY-MM-DD}
  &to={YYYY-MM-DD}

Headers:
  Authorization: Bearer {CLINIKO_API_KEY}
  Accept: application/json
  User-Agent: YourApp/1.0 (contact@yourapp.com)
```

**Response used by AI agent:**
- Extract `starts_at` timestamps
- Present in human-readable format: "Tuesday 8th at 10:00am"
- Offer 3 options covering morning / afternoon / different days

---

### 2. Create New Patient (if required)

```http
POST https://api.cliniko.com/v1/patients

Body:
{
  "first_name": "Jane",
  "last_name": "Smith",
  "email": "jane@example.com",
  "phone_numbers": [
    { "number": "+44XXXXXXXXXX", "phone_type": "Mobile" }
  ],
  "date_of_birth": "1990-01-01",
  "referral_source": "AI inbound call"
}
```

**Returns:** `patient_id` — store in GHL custom field `cliniko_patient_id`

---

### 3. Create Appointment

```http
POST https://api.cliniko.com/v1/appointments

Body:
{
  "appointment_start": "2026-04-10T10:00:00+00:00",
  "appointment_type_id": "{id}",
  "practitioner_id": "{id}",
  "patient_id": "{id}",
  "notes": "Booked via AI receptionist. Concern: [concern summary]"
}
```

**Returns:** `appointment_id`, `appointment_start`, `practitioner`, `appointment_type`

---

### 4. Fetch Existing Patient

```http
GET https://api.cliniko.com/v1/patients?q={email or phone}

Headers:
  Authorization: Bearer {CLINIKO_API_KEY}
```

**Used to:** match GHL contact to Cliniko patient before booking.

---

## GHL Updates Post-Booking

### Contact Fields Updated:
| GHL Field | Value |
|-----------|-------|
| `cliniko_patient_id` | From Cliniko response |
| `next_appointment_date` | Appointment start datetime |
| `next_appointment_type` | Service / treatment type |
| `appointment_id` | Cliniko appointment ID |
| `booking_source` | `ai_agent` |

### Tags Added:
- `booked`
- `ai_booked`
- `[service_type]` (e.g., `physio`, `massage`)

### Pipeline Stage:
- Move to: **"Appointment Scheduled"**

### Automation Triggered:
- GHL workflow: "Appointment Confirmation Sequence"
  - Immediate: booking confirmation SMS
  - 48h before: reminder SMS
  - 2h before: reminder SMS

---

## Cancellation & Rescheduling (Inbound)

```
Caller: "I need to cancel / change my appointment"
        │
        ▼
AI queries Cliniko for upcoming appointments (by patient_id)
        │
        ▼
AI reads appointment details aloud
        │
        ├── Cancel:
        │     ├── DELETE /appointments/{id}
        │     ├── GHL tag: `cancelled`
        │     ├── Pipeline: "Cancelled"
        │     └── Trigger: re-engagement SMS (Module 8)
        │
        └── Reschedule:
              ├── Query new availability
              ├── DELETE old appointment
              ├── POST new appointment
              ├── Update GHL fields
              └── Send new confirmation SMS
```

---

## Error Handling

| Error | Handling |
|-------|----------|
| No slots available | "We're quite busy — let me check the following week" |
| Cliniko API timeout | Retry x2; fallback to "I'll have a team member confirm your slot within 1 hour" + GHL task |
| Patient creation fails | Log error, create GHL task for manual Cliniko entry |
| Duplicate patient detected | Use existing record, alert admin via GHL note |

---

## Appointment Type Mapping

Configure a lookup table in middleware:

```json
{
  "physio_initial": { "appointment_type_id": "12345", "duration_mins": 60 },
  "massage_60": { "appointment_type_id": "12346", "duration_mins": 60 },
  "massage_30": { "appointment_type_id": "12347", "duration_mins": 30 },
  "free_consult": { "appointment_type_id": "12348", "duration_mins": 15 }
}
```

AI agent uses `enquiry_type` from Module 1/2 to select the correct appointment type ID.

---

## Security Notes
- Cliniko API key stored in environment variable, never in code
- All requests made server-side via middleware (AI agent never calls Cliniko directly)
- Patient data transmitted over HTTPS only
- PII not logged in plain text in GHL notes; use field references
