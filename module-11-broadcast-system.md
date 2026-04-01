# Module 11: Broadcast System

## Purpose
Deliver timely, personalised appointment reminders, post-treatment messages, and campaign broadcasts via SMS and email through GHL automations.

---

## Broadcast Types Overview

| Type | Channel | Trigger | Timing |
|------|---------|---------|--------|
| Appointment confirmation | SMS + Email | Booking confirmed | Immediate |
| Appointment reminder (1st) | SMS + Email | Booking confirmed | 48h before appointment |
| Appointment reminder (2nd) | SMS | Booking confirmed | 2h before appointment |
| Post-treatment follow-up | SMS | Attended status | 24h after appointment |
| Welfare check reminder | SMS | Pre-welfare call day | Day before welfare call |
| Rebooking nudge | SMS + Email | Rebooking interval elapsed | Module 8 trigger |
| Re-engagement campaign | SMS + Email | 90+ days lapsed | Module 8 trigger |
| Post-treatment educational | Email | Attended status | 3 days after appointment |
| Special offer / campaign | SMS + Email | Manual or scheduled | Campaign-defined |

---

## Broadcast 1: Appointment Confirmation

**Trigger:** `POST /appointments` success in Cliniko (Module 3)

**SMS:**
```
Hi [First Name], your appointment is confirmed!

📅 [Day], [Date] at [Time]
📍 [Clinic Name & Address]
👨‍⚕️ With [Practitioner Name]

To reschedule or cancel: [link]
See you soon! — [Clinic Name]
```

**Email:**
- Subject: `Your appointment at [Clinic Name] is confirmed`
- Body: Full appointment details, location map, pre-treatment advice, parking info, cancellation policy

---

## Broadcast 2: 48-Hour Reminder

**Trigger:** GHL automation — 48h before `next_appointment_date`

**SMS:**
```
Hi [First Name], just a reminder that your appointment
is tomorrow, [Day] at [Time] with [Practitioner].

📍 [Clinic Address]

Reply STOP to unsubscribe or [link] to reschedule.
— [Clinic Name]
```

**Email:**
- Subject: `Reminder: Your appointment is tomorrow`
- Body: Appointment summary, what to bring, pre-appointment tips

---

## Broadcast 3: 2-Hour Reminder

**Trigger:** GHL automation — 2h before `next_appointment_date`

**SMS:**
```
Hi [First Name], see you in 2 hours!

[Time] today at [Clinic Name]
📍 [Address]

— [Clinic Name]
```

---

## Broadcast 4: Post-Treatment Follow-up (24h)

**Trigger:** Cliniko webhook — appointment status → "Attended"

**SMS:**
```
Hi [First Name], hope your session with [Practitioner]
went well! 😊

How are you feeling? Any soreness is normal for 24-48h.

If you have any concerns: [number]
To book your next appointment: [link]

— [Clinic Name]
```

---

## Broadcast 5: Welfare Check Reminder (Day Before)

**Trigger:** Day before scheduled welfare call (Module 7)

**SMS:**
```
Hi [First Name], we'll be giving you a quick call
tomorrow to check in on your recovery. Look out for
our call! If you have questions in the meantime,
reply here. — [Clinic Name]
```

---

## Broadcast 6: Rebooking Nudge

**Trigger:** Module 8 rebooking campaign enrolled

**SMS (Day 0):**
```
Hi [First Name], it's been a little while since
your last visit. Time for another session?

Book in with [Practitioner] here: [link]
Or reply and we'll call you. — [Clinic Name]
```

**Email (Day 2):**
- Subject: `Your body will thank you — time to book in`
- Body: Benefits of regular treatment, easy booking CTA, social proof

---

## Broadcast 7: Re-engagement Campaign

**Trigger:** Module 8 lapsed client flow

**SMS (Day 0):**
```
Hi [First Name], we've been thinking of you!
It's been a while and we'd love to catch up.

What we've been up to: [link to new services/offers]
Book a session: [link]

— [Clinic Name]
```

**Email (Day 3):**
- Subject: `We miss you, [First Name]`
- Body: Personalised message, new services highlight, limited offer (optional), easy booking CTA

---

## Broadcast 8: Post-Treatment Educational Content

**Trigger:** 3 days after attended appointment

**Email:**
- Subject: `Tips to maximise your [treatment] results`
- Body: Post-treatment advice, exercises, lifestyle tips, next steps
- Include: Soft rebooking CTA

---

## GHL Automation Configuration

### Workflow Structure (per broadcast)

```
Trigger: [event or tag]
  │
  ▼
Suppression check action:
  - If DND → end workflow
  - If tag `active_call` → delay 60 min, re-check
  │
  ▼
Wait / delay step (if applicable)
  │
  ▼
Send SMS action (GHL native)
  │
  ▼
Send Email action (GHL native)
  │
  ▼
Log send event → contact activity
  │
  ▼
Add tag: `{broadcast_type}_sent`
```

---

## Personalisation Tokens

| Token | Value |
|-------|-------|
| `{{contact.first_name}}` | Patient first name |
| `{{appointment.start_time}}` | Appointment time |
| `{{appointment.date}}` | Appointment date |
| `{{appointment.practitioner}}` | Practitioner name |
| `{{appointment.type}}` | Service / treatment name |
| `{{clinic.address}}` | Clinic address |
| `{{booking.link}}` | Online booking URL |
| `{{clinic.phone}}` | Clinic phone number |

---

## Compliance & Opt-Out

- Every SMS includes STOP opt-out instruction
- STOP response: GHL auto-adds DND, logs unsubscribe, suppresses all future messages
- Email: unsubscribe link in footer (GHL managed)
- Unsubscribe honoured within 10 minutes (GHL native)
- Suppression Engine (Module 13) checks DND before every send

---

## Reporting

| Metric | Tracked In |
|--------|-----------|
| SMS delivery rate | GHL native reporting |
| SMS open / click rate | GHL tracked links |
| Email open rate | GHL email analytics |
| Email click rate | GHL email analytics |
| Unsubscribe rate | GHL contact DND log |
| Conversion per broadcast | GHL pipeline + booking tracking |
