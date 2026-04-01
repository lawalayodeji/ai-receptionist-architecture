# Module 01: AI Receptionist — Inbound Routing

## Purpose
Intelligently route every inbound call based on whether the caller is a new lead or existing client, and direct them to the appropriate AI-handled flow.

---

## Caller Identification Logic

```
Inbound Call Received
        │
        ▼
Extract Caller ID (CLI)
        │
        ▼
Query GHL API → /contacts/search?phone={callerNumber}
        │
   ┌────┴────┐
  MATCH    NO MATCH
   │           │
   ▼           ▼
Existing    New Lead
 Client      Flow
  Flow
```

### GHL Contact Lookup
- **Endpoint:** `GET /contacts/search?phone={e164_number}`
- **Match fields:** primary phone, mobile phone
- **If match found:** retrieve contact ID, pipeline stage, tags, last appointment date
- **If no match:** create new contact shell, assign "New Lead" pipeline stage

---

## Existing Client Flow

### Step 1 — Pull context from GHL and Cliniko
- GHL: current pipeline stage, open tasks, tags, last contact date
- Cliniko: upcoming appointments, last attended appointment, patient notes

### Step 2 — Determine routing intent
| Context | Routing |
|---------|---------|
| Has upcoming appointment | "How can I help with your upcoming appointment?" |
| No upcoming appointment | Offer rebooking (Module 8) |
| Open task / escalation | Transfer to staff or AI escalation handler |
| Sensitive case tag | Human transfer only (Module 10) |

### Step 3 — Confirm identity
- AI agent: "Can I confirm your date of birth / postcode for security?"
- On confirmation: proceed
- On failure: offer to speak with a team member

---

## New Lead Flow

### Step 1 — Warm greeting & data collection
```
AI: "Thanks for calling [Clinic Name]. I'm [AI Name], your virtual receptionist.
     Can I take your name?"

Collect:
  - First and last name
  - Concern / reason for calling
  - How they heard about us (referral source)
  - Preferred contact number (if different from caller ID)
```

### Step 2 — GHL contact creation
- `POST /contacts`
- Fields populated: name, phone, source, enquiry_type, created_at
- Pipeline stage: "New Lead"
- Tag: `ai_inbound_call`, `new_lead`

### Step 3 — Route to consultation flow
- Proceed to Module 2 (Objection Handling & Consultation)

---

## Edge Cases

| Scenario | Handling |
|----------|----------|
| Withheld / unknown number | Treat as new lead, skip ID lookup |
| Multiple GHL contacts matched | Take most recently active, log ambiguity |
| Contact flagged DND | Suppress outbound; if inbound AI can still assist |
| Call volume overflow | Queue with estimated wait time + SMS fallback option |

---

## GHL Configuration

### Custom Fields Required
| Field | Type | Purpose |
|-------|------|---------|
| `cliniko_patient_id` | Text | Link to Cliniko record |
| `last_call_date` | Date | Track recency of AI interaction |
| `call_outcome` | Dropdown | Booked / Objection / Escalated / Voicemail |
| `caller_id_verified` | Checkbox | Identity confirmation passed |
| `ai_handled` | Checkbox | Flag for AI-managed contacts |

### Pipeline Stage: "New Lead"
- Auto-assigned on new contact creation from inbound call
- Triggers: welcome SMS (Module 11), consultation flow

---

## AI Agent Prompt Guidance

```
System context:
You are a friendly, professional virtual receptionist for [Clinic Name].
Your role is to warmly welcome callers, identify whether they are a new
or existing patient, collect necessary information, and route them to
the appropriate service.

Always:
- Use the caller's name once confirmed
- Be empathetic and unhurried
- Avoid medical advice; escalate clinical questions to staff

Never:
- Reveal internal system details
- Guess at clinical information
- Continue if a sensitive keyword is detected (trigger Module 10)
```
