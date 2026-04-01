# Module 09: Voicemail & SMS Fallback

## Purpose
Ensure no inbound call or failed outbound attempt is lost. Capture voicemails, transcribe them, notify staff, and send an automatic SMS acknowledgement to the caller.

---

## Inbound Voicemail Handling

### Trigger
- Inbound call not answered by AI agent within [N] rings
- AI agent queue full / overflow condition
- Outside calling hours

### Flow

```
Inbound call not answered
        │
        ▼
GHL voicemail greeting plays:
  "Hi, you've reached [Clinic Name]. We're unable to take
   your call right now. Please leave your name and reason
   for calling after the tone, and we'll get back to you
   shortly. Alternatively, book online at [URL]."
        │
        ▼
Caller leaves voicemail
        │
        ▼
GHL records voicemail audio
        │
        ▼
Transcription engine processes audio
  (GHL native / Whisper API / Deepgram)
        │
        ▼
Transcript stored in GHL contact note
        │
        ▼
GHL task created: "Voicemail received — review & callback"
  - Due: within 2 hours
  - Priority: Medium
  - Assigned: Reception / AI agent
        │
        ▼
Auto-SMS sent to caller (within 60 seconds):
  "Hi [First Name / there], sorry we missed your call!
   We'll be in touch shortly. To book online: [link]
   — [Clinic Name]"
        │
        ▼
Middleware: attempt caller ID lookup in GHL
  ├── Match found → attach note + task to existing contact
  └── No match → create new contact, tag `voicemail_new_lead`
```

---

## SMS Fallback (Outbound — Unanswered Call)

### Trigger
- Outbound call not answered after [N] rings
- Call goes to voicemail (AI agent detects beep or timeout)

### SMS Template by Flow Type

**Lead Conversion (Module 6):**
```
"Hi [First Name], we tried to reach you after your enquiry
about [service]. We'd love to help — book a time that suits
you here: [link], or reply to this message. — [Clinic Name]"
```

**Welfare Check (Module 7):**
```
"Hi [First Name], we tried to call to check in after your
recent appointment. Hope you're recovering well! If you have
any concerns, reply to this message or call us on [number].
— [Clinic Name]"
```

**Rebooking (Module 8):**
```
"Hi [First Name], it's been a while since we've seen you!
We'd love to get you back in. Check availability and book
here: [link]. — [Clinic Name]"
```

**Re-engagement (Module 8):**
```
"Hi [First Name], we've been thinking of you! We have some
new services you might love. Book a catch-up here: [link]
or reply and we'll call you. — [Clinic Name]"
```

---

## Voicemail Drop (Outbound)

When AI agent reaches an answering machine on an outbound call:

```
Voicemail detected (beep / silence / "please leave a message")
        │
        ▼
AI agent plays pre-recorded voicemail drop message:

  "Hi [First Name], it's [AI Name] from [Clinic Name].
   I was just calling to [reason — e.g., check in after
   your recent visit / follow up on your enquiry].
   Feel free to call us back on [number] or reply to the
   text I'll send you now. Have a great day!"
        │
        ▼
SMS sent immediately after drop (see templates above)
        │
        ▼
GHL logged: "Voicemail drop — [flow type]"
Tag added: `voicemail_drop_sent`
Attempt count incremented
```

---

## SMS Sending Rules

| Rule | Setting |
|------|---------|
| Max SMS per contact per day | 2 |
| Minimum gap between SMS | 60 minutes |
| Opt-out / DND respected | Yes — suppress if GHL DND active |
| Personalisation required | First name at minimum |
| Link tracking | GHL tracked link (click metrics) |
| STOP handling | Auto-adds GHL DND, logs unsubscribe |

---

## GHL Configuration

### Voicemail Mailbox Setup
- Configure in GHL phone settings: inbound call → voicemail if unanswered after 20 seconds
- Voicemail greeting: recorded MP3 uploaded to GHL

### SMS Automation Workflows
- Each fallback type = dedicated GHL workflow
- Triggered by: tag added (e.g., `voicemail_left`, `outbound_no_answer`)
- Personalisation: `{{contact.first_name}}`, `{{appointment.booking_link}}`

---

## Out-of-Hours Auto-Response

For inbound calls / SMS received outside business hours:

**Inbound Call:**
- Voicemail with out-of-hours greeting: "We're currently closed but open again [day] at [time]..."

**Inbound SMS:**
- Auto-reply via GHL: "Thanks for your message! We're currently closed. We'll be back in touch [next open time]. To book online: [link]"

---

## Monitoring & Alerts

| Alert | Condition | Action |
|-------|-----------|--------|
| Voicemail backlog | >5 unreviewed voicemails | SMS alert to manager |
| Transcription failure | Transcription error rate > 10% | Slack / email alert to tech team |
| SMS delivery failure | Delivery rate drops below 95% | GHL workflow alert |
