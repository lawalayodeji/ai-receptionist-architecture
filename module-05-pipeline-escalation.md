# Module 05: GHL Task & Pipeline Escalation System

## Purpose
Define and manage the full GHL pipeline lifecycle for contacts, and automate task creation for escalation, follow-up, and accountability tracking.

---

## Pipeline Stages

```
New Lead
  │
  ▼
Consultation Scheduled
  │
  ▼
Appointment Booked
  │
  ▼
Attended
  │
  ▼
Post-Treatment Follow-up
  │
  ├──► Rebooking Campaign
  │         │
  │         ▼
  │    Re-engaged (loops back to Appointment Booked)
  │
  └──► Closed Lost (no response after re-engagement)
```

Additional stages:
- **Escalated** — sensitive/urgent cases requiring human review
- **Consultation Pending** — lead showed interest but hasn't booked
- **No Show** — appointment missed, re-engagement required
- **Cancelled** — appointment cancelled, re-engagement required

---

## Pipeline Transition Rules

| From Stage | Trigger | To Stage |
|------------|---------|----------|
| New Lead | Consultation flow started | Consultation Scheduled |
| Consultation Scheduled | Booking confirmed in Cliniko | Appointment Booked |
| Appointment Booked | Attended status in Cliniko | Attended |
| Appointment Booked | No-show detected (Cliniko webhook) | No Show |
| Appointment Booked | Cancellation received | Cancelled |
| Attended | Welfare call / follow-up sent | Post-Treatment Follow-up |
| Post-Treatment Follow-up | Rebooked | Appointment Booked |
| Post-Treatment Follow-up | No rebooking in X days | Rebooking Campaign |
| Rebooking Campaign | No response in Y days | Closed Lost |
| Any stage | Sensitive keyword / escalation | Escalated |

---

## Task Automation Rules

### Task Type 1: Urgent Escalation

| Field | Value |
|-------|-------|
| Trigger | Sensitive case detected (Module 10) |
| Title | `URGENT: Sensitive case — {{contact.first_name}} {{contact.last_name}}` |
| Body | Call transcript excerpt + escalation reason |
| Assigned To | Senior staff / on-call number |
| Due Date | Now + 15 minutes |
| Priority | High |
| Tag | `urgent`, `sensitive_case` |

---

### Task Type 2: Manual Follow-up Required

| Field | Value |
|-------|-------|
| Trigger | 3+ objections detected, no booking made |
| Title | `Manual follow-up: {{contact.first_name}} — unresolved objection` |
| Body | Objection type + AI summary of call |
| Assigned To | Sales / reception team |
| Due Date | Same business day |
| Priority | Medium |
| Tag | `manual_follow_up`, `objection_{{type}}` |

---

### Task Type 3: No-Show Re-engagement

| Field | Value |
|-------|-------|
| Trigger | Cliniko appointment marked "Did Not Attend" |
| Title | `Re-engagement: {{contact.first_name}} — missed appointment` |
| Body | Original appointment details, reason if known |
| Assigned To | AI agent (outbound call) or staff |
| Due Date | Next business day |
| Priority | Medium |
| Tag | `no_show`, `re_engagement` |

---

### Task Type 4: Welfare Call Due

| Field | Value |
|-------|-------|
| Trigger | Scheduled welfare call date reached (Module 7) |
| Title | `Welfare call: {{contact.first_name}} — Day {{welfare_day}} check` |
| Body | Treatment type, appointment date, welfare call script reference |
| Assigned To | AI agent (outbound) |
| Due Date | Scheduled date, 9:00 AM |
| Priority | Standard |
| Tag | `welfare_call`, `day_{{n}}_check` |

---

### Task Type 5: Voicemail Callback

| Field | Value |
|-------|-------|
| Trigger | Inbound call to voicemail (Module 9) |
| Title | `Callback: {{contact.first_name}} — left voicemail` |
| Body | Voicemail transcript |
| Assigned To | Reception / AI agent |
| Due Date | Within 2 hours |
| Priority | Medium |
| Tag | `voicemail`, `callback_needed` |

---

### Task Type 6: Unacknowledged Escalation Alert

| Field | Value |
|-------|-------|
| Trigger | Escalation task not acknowledged within 15 minutes |
| Title | `SECOND ALERT: Escalation unacknowledged — {{contact.first_name}}` |
| Body | Original escalation details + timestamp |
| Assigned To | Clinic manager |
| Due Date | Immediate |
| Priority | Urgent |
| Tag | `second_alert`, `escalation_overdue` |

---

## GHL Task API

### Create Task

```http
POST /tasks

Body:
{
  "title": "URGENT: Sensitive case — Jane Smith",
  "body": "Call escalated at 09:22 UTC. Keyword: 'severe pain'. Transcript attached.",
  "assignedTo": "{user_id}",
  "dueDate": "2026-04-01T09:37:00Z",
  "contactId": "{contact_id}",
  "status": "Open"
}
```

### Update Task Status

```http
PUT /tasks/{task_id}

Body:
{
  "status": "Completed",
  "completedAt": "2026-04-01T09:45:00Z"
}
```

---

## Escalation SLA Monitoring

| Level | SLA | Escalation Path |
|-------|-----|-----------------|
| Standard task | 24 hours | Staff → Manager |
| Medium priority | 4 hours | Staff → Manager |
| High priority | 1 hour | Staff → Manager → Director |
| Urgent (sensitive) | 15 minutes | On-call → Manager → Director |

**SLA breach handling:**
- GHL automation checks task age every 5 minutes
- Breach detected → second alert task created
- Breach logged for weekly SLA review report

---

## Pipeline Reporting

| KPI | Definition |
|-----|-----------|
| Lead-to-book conversion rate | New Lead → Appointment Booked |
| No-show rate | No Show / Appointment Booked |
| Re-engagement rate | Re-engaged / Rebooking Campaign |
| Escalation rate | Escalated / Total contacts |
| Average time in stage | Days between stage transitions |
| Task completion rate | Completed tasks / Created tasks |
