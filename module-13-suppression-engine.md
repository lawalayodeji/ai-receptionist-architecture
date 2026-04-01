# Module 13: Automatic Suppression Engine

## Purpose
Prevent unwanted message/call overlap, respect communication preferences, and ensure no patient receives duplicate or conflicting outreach across all AI and automated channels.

---

## Core Principle

Before **any** outbound action (call, SMS, email) is executed by any module, the Suppression Engine must be queried. If a suppression rule is matched, the action is either:
- **Blocked** — action does not occur, reason logged
- **Delayed** — action is queued for a future time
- **Redirected** — switched to a different channel

---

## Suppression Rules

### Rule 1: Active Call in Progress
| Condition | `active_call` tag present on contact |
|-----------|---------------------------------------|
| Action | **Block** all outbound SMS and calls |
| Reason | Prevent duplicate contact while call is live |
| Clear | Tag removed on call end webhook |

### Rule 2: Recent SMS Sent
| Condition | SMS sent to contact within last 60 minutes |
|-----------|---------------------------------------------|
| Action | **Delay** outbound call by 30 minutes |
| Reason | Allow time to read and respond to SMS |
| Clear | Automatic after delay window |

### Rule 3: Recent Email Sent
| Condition | Email sent to contact within last 24 hours |
|-----------|---------------------------------------------|
| Action | **Skip email**, allow SMS only |
| Reason | Prevent inbox fatigue |
| Clear | Automatic after 24-hour window |

### Rule 4: GHL DND Flag Active
| Condition | Contact has DND enabled in GHL |
|-----------|--------------------------------|
| Action | **Block** all outbound (call, SMS, email) |
| Reason | Respect opt-out request |
| Clear | Only by manual staff action or patient re-opt-in |

### Rule 5: Appointment Within 2 Hours
| Condition | `next_appointment_date` is within 2 hours |
|-----------|-------------------------------------------|
| Action | **Block** all non-urgent outbound |
| Reason | Patient is preparing for appointment — do not distract |
| Exceptions | 2-hour appointment reminder (Module 11) still allowed |
| Clear | Automatic after appointment time passes |

### Rule 6: Sensitive Case Tag Active
| Condition | Contact has `sensitive_case` tag |
|-----------|----------------------------------|
| Action | **Block** all AI outbound — human contact only |
| Reason | Duty of care — sensitive patients must not receive automated calls |
| Clear | Manual removal by authorised clinical staff only |

### Rule 7: Unsubscribed / Opted Out
| Condition | GHL unsubscribe status = true (email or SMS) |
|-----------|-----------------------------------------------|
| Action | **Block** corresponding channel permanently |
| Reason | Legal compliance (GDPR, PECR) |
| Clear | Never auto-clear; patient must explicitly re-subscribe |

### Rule 8: Max Daily Contact Limit Reached
| Condition | Contact has received ≥ 2 outbound contacts today (any channel) |
|-----------|--------------------------------------------------------------|
| Action | **Block** all further outbound until next calendar day |
| Reason | Prevent harassment / contact fatigue |
| Clear | Resets at midnight (clinic timezone) |

### Rule 9: Active GHL Conversation
| Condition | Open conversation in GHL < 2 hours ago (human or AI chat reply) |
|-----------|------------------------------------------------------------------|
| Action | **Delay** outbound call by 1 hour |
| Reason | Patient may be mid-conversation; avoid channel collision |
| Clear | Automatic after delay window |

### Rule 10: Welfare Call Due Within 24 Hours
| Condition | Scheduled welfare call in next 24 hours |
|-----------|----------------------------------------|
| Action | **Block** rebooking/re-engagement outreach |
| Reason | Avoid contact overload before welfare call |
| Clear | Automatic after welfare call is completed |

---

## Suppression Check API (Middleware)

All modules call this endpoint before executing outbound actions:

### Request

```http
POST /suppression/check

Body:
{
  "contact_id": "ghl_abc123",
  "action_type": "outbound_call",   // outbound_call | sms | email
  "module": "module_06",
  "priority": "standard"            // standard | urgent
}
```

### Response

```json
{
  "allowed": false,
  "decision": "delayed",
  "reason": "recent_sms_sent",
  "delay_until": "2026-04-01T10:45:00Z",
  "rules_evaluated": ["rule_2", "rule_5"],
  "rules_matched": ["rule_2"]
}
```

### Decision Values

| Decision | Meaning |
|----------|---------|
| `allowed` | Proceed with action |
| `delayed` | Queue action until `delay_until` timestamp |
| `blocked` | Do not execute, reason logged |
| `redirect` | Switch to alternative channel (see `redirect_to` field) |

---

## Suppression State Storage

Suppression state is maintained in Redis (fast, ephemeral):

```
Key: suppression:{contact_id}
Value: {
  "active_call": false,
  "last_sms_sent": "2026-04-01T09:15:00Z",
  "last_email_sent": "2026-03-31T14:00:00Z",
  "contacts_today": 1,
  "sensitive_case": false,
  "dnd": false,
  "appointment_in_2h": false,
  "welfare_call_tomorrow": false,
  "open_conversation": false
}
TTL: 24 hours (refreshed on updates)
```

State is updated by:
- AI agent call webhooks (Module 4)
- GHL automation webhooks (on SMS/email send)
- Cliniko sync (appointment data — Module 12)
- Manual staff actions in GHL

---

## Suppression Logging

Every suppression event is logged for audit:

```json
{
  "timestamp": "2026-04-01T09:30:00Z",
  "contact_id": "ghl_abc123",
  "contact_name": "Jane Smith",
  "requesting_module": "module_08",
  "action_requested": "sms",
  "decision": "blocked",
  "rules_matched": ["rule_4"],
  "reason_label": "GHL DND flag active"
}
```

Logs stored in:
- GHL contact activity (human-readable note)
- Middleware structured log (for reporting)

---

## Priority Overrides

**Urgent** actions bypass most suppression rules:

| Rule | Urgent Override? |
|------|-----------------|
| Rule 1: Active call | No — never interrupt live call |
| Rule 2: Recent SMS | Yes — urgent can proceed |
| Rule 3: Recent email | Yes — urgent can proceed |
| Rule 4: DND | No — DND always respected |
| Rule 5: Appointment within 2h | Yes — urgent escalations allowed |
| Rule 6: Sensitive case | No — human-only |
| Rule 7: Unsubscribed | No — always respected |
| Rule 8: Daily limit | Yes — urgent overrides daily cap |
| Rule 9: Active conversation | Yes — urgent overrides |
| Rule 10: Welfare call soon | Yes — urgent overrides |

Urgent flag is set by Module 10 (Sensitive Escalation) only.

---

## Daily Suppression Report

Automated daily report (generated by middleware, sent to manager):

| Metric | Value |
|--------|-------|
| Total suppression checks | N |
| Actions allowed | N (%) |
| Actions delayed | N (%) |
| Actions blocked | N (%) |
| Top suppression rule triggered | Rule X |
| DND contacts contacted (should be 0) | N |
| Contacts at daily limit | N |
