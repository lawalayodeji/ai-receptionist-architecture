# AI Receptionist System — Architecture Overview

## Table of Contents

1. [System Overview](#system-overview)
2. [Core Components](#core-components)
3. [Architecture Modules](#architecture-modules)
   - [Module 1: AI Receptionist — Inbound Routing](#module-1-ai-receptionist--inbound-routing)
   - [Module 2: Objection Handling & Consultation Flow](#module-2-objection-handling--consultation-flow)
   - [Module 3: Cliniko Direct Booking Integration](#module-3-cliniko-direct-booking-integration)
   - [Module 4: GHL Call Logging](#module-4-ghl-call-logging)
   - [Module 5: GHL Task & Pipeline Escalation System](#module-5-ghl-task--pipeline-escalation-system)
   - [Module 6: Lead Conversion Call Agent](#module-6-lead-conversion-call-agent)
   - [Module 7: Aftercare & Welfare Calls](#module-7-aftercare--welfare-calls)
   - [Module 8: Rebooking & Re-engagement Flows](#module-8-rebooking--re-engagement-flows)
   - [Module 9: Voicemail & SMS Fallback](#module-9-voicemail--sms-fallback)
   - [Module 10: Real-Time Sensitive Case Escalation](#module-10-real-time-sensitive-case-escalation)
   - [Module 11: Broadcast System](#module-11-broadcast-system)
   - [Module 12: Cliniko Data Sync via Middleware](#module-12-cliniko-data-sync-via-middleware)
   - [Module 13: Automatic Suppression Engine](#module-13-automatic-suppression-engine)
4. [Data Flow Diagram](#data-flow-diagram)
5. [Tech Stack](#tech-stack)
6. [Integration Map](#integration-map)

---

## System Overview

This architecture defines a fully automated, AI-powered receptionist and patient engagement system for a healthcare/wellness clinic. It integrates:

- **GoHighLevel (GHL)** — CRM, pipeline, SMS/email automation, call routing
- **Cliniko** — Practice management and appointment scheduling
- **AI Voice Agent** — Inbound/outbound call handling, objection handling, booking
- **Middleware Layer** — Data sync, suppression logic, webhook orchestration

---

## Core Components

| Component | Role |
|-----------|------|
| AI Voice Agent | Handles inbound/outbound calls, routing, booking, escalation |
| GoHighLevel (GHL) | CRM, pipeline management, SMS/email broadcasts, task creation |
| Cliniko | Source of truth for appointments, patient records |
| Middleware API | Syncs Cliniko ↔ GHL, manages suppression, triggers workflows |
| Webhook Orchestrator | Routes events between all systems in real time |

---

## Architecture Modules

### Module 1: AI Receptionist — Inbound Routing

**Purpose:** Route inbound calls intelligently between new leads and existing clients.

**Flow:**
```
Inbound Call
    │
    ├── Caller ID lookup → GHL Contact DB
    │       │
    │       ├── MATCH (existing client) → Existing Client Flow
    │       │       ├── Check active appointments (Cliniko API)
    │       │       ├── Check open GHL pipeline stage
    │       │       └── Route to: rebooking / general enquiry / escalation
    │       │
    │       └── NO MATCH (new lead) → New Lead Flow
    │               ├── Collect: name, concern, referral source
    │               ├── Create GHL contact
    │               ├── Add to "New Lead" pipeline stage
    │               └── Proceed to consultation flow
```

**Triggers:**
- Inbound phone call received on GHL number
- AI agent lookup via GHL API `/contacts/search`

**Outputs:**
- GHL contact created/updated
- Pipeline stage set
- Call routed to correct flow

---

### Module 2: Objection Handling & Consultation Flow

**Purpose:** Guide new leads through a structured consultation conversation, handle objections, and move toward booking.

**Flow:**
```
Consultation Flow Start
    │
    ├── Gather: concern, symptoms, previous treatment
    ├── AI presents relevant service overview
    ├── Objection detected? (price / time / trust)
    │       ├── Price objection → present value + payment options
    │       ├── Time objection → offer flexible slots from Cliniko
    │       └── Trust objection → social proof script + offer free consult
    │
    ├── Lead agrees to book?
    │       ├── YES → Module 3 (Cliniko Booking)
    │       └── NO  → Offer callback / SMS follow-up → GHL nurture sequence
    │
    └── Log full conversation transcript → GHL contact notes
```

**Scripts:**
- Stored as AI agent prompt templates (versioned)
- Configurable per service type / practitioner

---

### Module 3: Cliniko Direct Booking Integration

**Purpose:** Enable AI agent to query availability and confirm bookings directly in Cliniko.

**Flow:**
```
Booking Requested
    │
    ├── Query Cliniko API → available slots (next 7 days)
    ├── AI presents 3 options to caller
    ├── Caller selects slot
    ├── Cliniko API: POST /appointments (create booking)
    ├── Cliniko sends confirmation email to patient
    ├── GHL contact updated:
    │       ├── Tag: "booked"
    │       ├── Pipeline stage → "Appointment Scheduled"
    │       └── Custom field: appointment_id, datetime, practitioner
    └── Trigger: Module 11 broadcast (appointment reminder sequence)
```

**Cliniko API Endpoints Used:**
- `GET /appointments` — check availability
- `POST /appointments` — create booking
- `GET /patients` — fetch patient record
- `POST /patients` — create new patient

**GHL Actions:**
- Update contact fields
- Move pipeline stage
- Trigger automation workflow

---

### Module 4: GHL Call Logging

**Purpose:** Full call logging into GHL for every AI-handled call.

**Data Captured Per Call:**

| Field | Source |
|-------|--------|
| Call duration | AI agent metadata |
| Call direction | Inbound / Outbound |
| Call outcome | Booked / Objection / Voicemail / Escalated |
| Transcript | AI agent STT output |
| Sentiment score | AI NLP analysis |
| Caller phone | Caller ID |
| GHL contact ID | Lookup result |
| Timestamp | UTC |

**Logging Method:**
```
Call Ends
    │
    ├── AI agent webhook → Middleware
    ├── Middleware maps fields → GHL API
    ├── POST /conversations/messages (call log)
    ├── POST /contacts/{id}/notes (transcript + outcome)
    └── Update contact custom fields (last_call_date, call_outcome)
```

---

### Module 5: GHL Task & Pipeline Escalation System

**Purpose:** Create structured follow-up tasks and manage pipeline stages for escalated or high-priority contacts.

**Pipeline Stages:**

```
New Lead
  → Consultation Scheduled
    → Appointment Booked
      → Attended
        → Post-Treatment Follow-up
          → Rebooking Campaign
            → Re-engaged / Closed Lost
```

**Escalation Task Rules:**

| Trigger | Task Created | Assigned To | Due |
|---------|-------------|-------------|-----|
| Sensitive case flagged | "Urgent: Review call" | Senior staff | 1 hour |
| 3x objection without booking | "Manual follow-up needed" | Sales team | Same day |
| No-show appointment | "Re-engagement call" | AI agent / staff | Next day |
| Post-treatment welfare check | "Welfare call due" | AI agent | Specified day |

**GHL API Actions:**
- `POST /tasks` — create task
- `PUT /contacts/{id}/pipeline` — update pipeline stage
- `POST /notes` — attach escalation reason

---

### Module 6: Lead Conversion Call Agent

**Purpose:** Outbound AI call agent triggered post-enquiry to convert warm leads.

**Trigger:**
- New lead form submitted (website, social, referral)
- GHL workflow triggers outbound call within defined time window (e.g., 5 minutes)

**Flow:**
```
Lead Enquiry Received (GHL webhook)
    │
    ├── Wait X minutes (configurable delay)
    ├── Suppression check → Module 13
    │       ├── Active call? → skip
    │       ├── Recent SMS sent? → delay
    │       └── DND flag? → suppress
    │
    ├── AI agent initiates outbound call
    ├── Follows consultation flow → Module 2
    ├── Books appointment → Module 3
    └── Logs call → Module 4
```

**Retry Logic:**
- Attempt 1: Immediate (within 5 min)
- Attempt 2: 1 hour later (if no answer)
- Attempt 3: Next business day
- After 3 attempts: Switch to SMS/email nurture

---

### Module 7: Aftercare & Welfare Calls

**Purpose:** Scheduled outbound AI calls for post-treatment welfare checks.

**Configuration:**
- Days after treatment: configurable per treatment type (e.g., Day 1, Day 3, Day 7)
- Call script: treatment-specific welfare questions
- Outcome routing:
  - All good → log positive outcome, offer rebooking
  - Concern raised → escalate to human staff (Module 10)
  - No answer → SMS fallback (Module 9)

**Scheduling:**
```
Appointment Marked "Attended" in Cliniko
    │
    ├── Cliniko webhook → Middleware
    ├── Middleware calculates welfare call date(s)
    ├── GHL workflow scheduled (delayed trigger)
    └── On trigger date:
            ├── Suppression check
            ├── AI agent outbound welfare call
            ├── Log outcome → GHL
            └── Escalate if concern detected
```

---

### Module 8: Rebooking & Re-engagement Flows

**Purpose:** Automate rebooking prompts for clients due for follow-up, and re-engage lapsed clients.

**Rebooking Flow (active clients):**
```
Cliniko data sync → identify patients with no upcoming appointment
    │
    ├── Filter: last appointment > X days ago (configurable per service)
    ├── Suppression check → Module 13
    ├── Outbound AI call OR SMS (based on preference)
    ├── Offer to rebook → Cliniko slot query
    └── Book → Module 3 OR escalate to staff
```

**Re-engagement Flow (lapsed clients):**
```
No contact > 90 days (configurable)
    │
    ├── Enter "Re-engagement" pipeline stage in GHL
    ├── Broadcast sequence (Module 11): SMS + email
    ├── If no response in 7 days → outbound AI call
    └── If no response → mark "Closed Lost" in GHL
```

---

### Module 9: Voicemail & SMS Fallback

**Purpose:** Ensure no inbound call or outbound attempt is lost.

**Voicemail Handling:**
```
Inbound call not answered (AI agent unavailable / overflow)
    │
    ├── GHL voicemail drop
    ├── Caller leaves voicemail
    ├── GHL transcribes voicemail (Whisper / native)
    ├── Transcript → GHL contact note
    ├── Task created: "Voicemail received - review & callback"
    └── SMS auto-sent to caller:
        "Hi [Name], sorry we missed you! We'll call you back shortly.
         Or book online: [link]"
```

**SMS Fallback (outbound):**
- Triggered when: call unanswered after N rings
- Message template: configurable per flow (welfare / rebooking / conversion)
- Includes: personalised name, reason for contact, CTA link

---

### Module 10: Real-Time Sensitive Case Escalation

**Purpose:** Detect and immediately escalate sensitive or urgent cases during AI calls.

**Detection Triggers:**
- Keywords: "suicidal", "emergency", "severe pain", "allergic reaction", "can't breathe"
- Sentiment: highly negative / distressed tone
- Explicit request: "I need to speak to a human"

**Escalation Flow:**
```
Sensitive keyword / sentiment detected mid-call
    │
    ├── AI agent: "I'm connecting you with a team member right now"
    ├── GHL: live call transfer to on-call staff number
    ├── Parallel actions (real-time):
    │       ├── GHL task created: "URGENT: Sensitive case — [name]"
    │       ├── SMS alert → designated staff mobile
    │       ├── Email alert → clinic manager
    │       └── Contact tagged: "sensitive_case"
    └── Post-call: full transcript logged, pipeline moved to "Escalated"
```

**Escalation SLA:**
- Human must acknowledge GHL task within 15 minutes
- If unacknowledged → second alert sent

---

### Module 11: Broadcast System

**Purpose:** Appointment reminders, post-treatment messaging, and campaign broadcasts.

**Broadcast Types:**

| Type | Channel | Timing | Trigger |
|------|---------|--------|---------|
| Appointment reminder | SMS + Email | 48h & 2h before | Booking confirmed |
| Post-treatment follow-up | SMS | 24h after appointment | Attended status |
| Rebooking prompt | SMS + Email | Per service interval | Middleware sync |
| Re-engagement campaign | SMS + Email | 90+ days lapsed | GHL automation |
| Welfare check reminder | SMS | Pre-call day | Scheduled trigger |

**GHL Automation Setup:**
- Each broadcast type = dedicated GHL workflow
- Personalisation tokens: `{{contact.first_name}}`, `{{appointment.date}}`, `{{service.name}}`
- A/B testing on message variants (configurable)
- Unsubscribe handling: GHL native DND management

---

### Module 12: Cliniko Data Sync via Middleware

**Purpose:** Keep GHL and Cliniko in sync for accurate campaign targeting and booking data.

**Sync Architecture:**
```
Middleware Sync Service (scheduled + webhook-driven)
    │
    ├── Webhook listeners:
    │       ├── Cliniko: appointment.created → GHL update
    │       ├── Cliniko: appointment.cancelled → GHL update + task
    │       ├── Cliniko: appointment.attended → trigger welfare flow
    │       └── Cliniko: patient.created → create/match GHL contact
    │
    ├── Scheduled full sync (nightly):
    │       ├── Pull all upcoming appointments
    │       ├── Identify patients with no future bookings
    │       ├── Calculate rebooking eligibility
    │       └── Update GHL custom fields + tags
    │
    └── Data mapped fields:
            ├── Cliniko patient_id → GHL custom field
            ├── Last appointment date → GHL custom field
            ├── Next appointment date → GHL custom field
            ├── Treatment type → GHL tag
            └── Practitioner → GHL custom field
```

**Middleware Tech:**
- Node.js / Python microservice
- Hosted: Railway / Render / AWS Lambda
- Auth: Cliniko API key, GHL API key (stored in env secrets)
- Retry logic: exponential backoff on API failures
- Logging: structured JSON logs → monitoring dashboard

---

### Module 13: Automatic Suppression Engine

**Purpose:** Prevent message/call overlap and respect communication preferences.

**Suppression Rules:**

| Condition | Action |
|-----------|--------|
| Active call in progress | Block all outbound SMS/calls |
| SMS sent in last 60 minutes | Delay next outbound call by 30 min |
| Email sent in last 24 hours | Skip email, allow SMS only |
| DND flag set in GHL | Suppress all outbound |
| Appointment within 2 hours | Suppress non-urgent outbound |
| Sensitive case tag active | Human-only contact, suppress AI |
| Unsubscribed in GHL | Full suppression |

**Suppression Check Flow:**
```
Any outbound action requested
    │
    ├── Query suppression engine (Middleware)
    ├── Check all rules against contact record
    ├── Decision:
    │       ├── ALLOW → proceed with action
    │       ├── DELAY → queue with timestamp
    │       └── SUPPRESS → log suppression reason, skip action
    └── All suppression events logged to GHL contact activity
```

---

## Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        INBOUND CALL                              │
│                     (New Lead / Existing)                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────▼───────┐
                    │  AI Voice     │
                    │  Agent        │◄────────────────────┐
                    └───────┬───────┘                     │
                            │                             │
              ┌─────────────┼─────────────┐               │
              │             │             │               │
     ┌────────▼──┐  ┌───────▼────┐  ┌────▼──────┐        │
     │ GHL CRM   │  │  Cliniko   │  │Middleware │        │
     │ Contact   │  │  Booking   │  │  Sync     │────────┘
     │ Pipeline  │  │  API       │  │  Engine   │
     │ Tasks     │  └────────────┘  └─────┬─────┘
     │ Logs      │                        │
     └─────┬─────┘                        │
           │                    ┌─────────▼──────────┐
           │                    │  Suppression Engine │
           │                    └─────────────────────┘
           │
    ┌──────▼──────────────────────────────┐
    │         GHL Automations             │
    │  SMS │ Email │ Tasks │ Broadcasts   │
    └─────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| AI Voice Agent | Bland AI / Vapi / Retell AI |
| CRM & Automation | GoHighLevel (GHL) |
| Practice Management | Cliniko |
| Middleware / Sync | Node.js or Python (REST API service) |
| Hosting | Railway / Render / AWS Lambda |
| Webhooks | GHL native + Cliniko webhooks |
| STT / Transcription | Deepgram / Whisper (via AI agent) |
| Monitoring | Datadog / Logtail / Sentry |
| Secrets Management | Environment variables (Railway / Doppler) |

---

## Integration Map

```
GHL ◄──────────────────────────────────► Cliniko
 │              (Middleware)                │
 │                                         │
 ├── Contacts / Pipeline                   ├── Patients
 ├── Tasks / Notes                         ├── Appointments
 ├── Workflows / Triggers                  ├── Practitioners
 ├── SMS / Email                           └── Attendance status
 └── Call Logs
        │
        ▼
   AI Voice Agent
        │
        ├── Inbound routing
        ├── Outbound campaigns
        ├── Objection handling
        ├── Live booking
        ├── Welfare calls
        └── Escalation alerts
```

---

## Files in This Folder

| File | Description |
|------|-------------|
| `README.md` | This overview document |
| `module-01-inbound-routing.md` | Detailed spec: AI inbound call routing |
| `module-02-objection-handling.md` | Consultation flow & objection scripts |
| `module-03-cliniko-booking.md` | Cliniko API integration & booking flow |
| `module-04-ghl-call-logging.md` | Call log schema & GHL field mapping |
| `module-05-pipeline-escalation.md` | Pipeline stages & task automation rules |
| `module-06-lead-conversion.md` | Outbound lead conversion agent config |
| `module-07-aftercare-welfare.md` | Welfare call scheduling & scripts |
| `module-08-rebooking-reengagement.md` | Rebooking logic & lapsed client flows |
| `module-09-voicemail-sms-fallback.md` | Voicemail & SMS fallback config |
| `module-10-sensitive-escalation.md` | Real-time escalation triggers & SLAs |
| `module-11-broadcast-system.md` | Broadcast types, templates & scheduling |
| `module-12-cliniko-sync.md` | Middleware sync architecture & field map |
| `module-13-suppression-engine.md` | Suppression rules & conflict prevention |
