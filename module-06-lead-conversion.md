# Module 06: Lead Conversion Call Agent

## Purpose
Trigger outbound AI calls to warm leads immediately or shortly after they submit an enquiry, maximising conversion speed while leads are at peak interest.

---

## Trigger Sources

| Lead Source | GHL Entry Point | Delay Before Call |
|-------------|-----------------|-------------------|
| Website contact form | GHL form submission webhook | 3–5 minutes |
| Facebook / IG lead form | GHL social media integration | 5 minutes |
| Google Ads form | GHL ad integration | 3 minutes |
| Manual referral | Staff enters into GHL | 10 minutes |
| SMS/chat enquiry | GHL conversation webhook | 2 minutes |

---

## Full Outbound Conversion Flow

```
Lead enquiry received (GHL webhook)
        │
        ▼
GHL workflow: "Lead Conversion — Outbound Trigger"
        │
        ▼
Wait [configured delay]
        │
        ▼
Suppression check (Module 13)
  ├── Active call in progress? → skip
  ├── DND flag? → suppress
  ├── Outside hours window? → schedule next available window
  └── CLEAR → proceed
        │
        ▼
AI agent initiates outbound call to lead
        │
        ▼
Lead answers?
  ├── YES → Consultation flow (Module 2)
  │           ├── Objection handling as needed
  │           └── Book if ready (Module 3)
  └── NO  → Attempt 2 logic (see retry table below)
```

---

## Retry Schedule

| Attempt | Timing | Channel |
|---------|--------|---------|
| Attempt 1 | Within 5 min of enquiry | Outbound call |
| Attempt 2 | 1 hour after attempt 1 (no answer) | Outbound call |
| Attempt 3 | Next business day, 10:00 AM | Outbound call |
| Fallback | After 3 failed call attempts | SMS + email nurture (Module 11) |

**Rules:**
- Only count as "no answer" if call duration < 10 seconds (not picked up)
- If voicemail reached: leave voicemail drop (Module 9), count as attempt
- After 3 attempts with no response: move to "Consultation Pending" stage, enrol in 7-day nurture

---

## Business Hours Configuration

```json
{
  "calling_hours": {
    "monday":    { "start": "09:00", "end": "18:30" },
    "tuesday":   { "start": "09:00", "end": "18:30" },
    "wednesday": { "start": "09:00", "end": "18:30" },
    "thursday":  { "start": "09:00", "end": "18:30" },
    "friday":    { "start": "09:00", "end": "17:00" },
    "saturday":  { "start": "09:30", "end": "13:00" },
    "sunday":    null
  },
  "timezone": "Europe/London",
  "bank_holidays": "suppress_all"
}
```

If call triggered outside hours:
- Queue call for start of next calling window
- Send immediate SMS: "Thanks for your enquiry! We'll call you shortly."

---

## AI Agent Script — Lead Conversion Call

```
Opening (answered):
"Hi, is that [First Name]? Great! This is [AI Name] calling from
[Clinic Name]. You recently got in touch with us — I just wanted
to give you a quick call to answer any questions and see if we
can help. Is now a good time?"

[If yes → Module 2 consultation flow]

[If busy]:
"Of course, no problem at all. When would be a better time for
us to call you back?" → Schedule callback task in GHL

[If wrong time / hanging up]:
"Not a problem — I'll send you a quick message with some info
and you can reach us whenever suits you." → SMS follow-up
```

---

## GHL Actions Per Attempt

| Event | GHL Action |
|-------|-----------|
| Outbound call initiated | Log call activity, tag `outbound_attempt_1` |
| Call answered | Tag `call_answered`, update `last_call_date` |
| Booked on call | Module 3 + tag `converted`, pipeline → "Booked" |
| Call not answered | Tag `attempt_{n}_no_answer`, retry scheduled |
| Voicemail left | Tag `voicemail_left`, Module 9 SMS sent |
| Max attempts reached | Pipeline → "Consultation Pending", nurture enrolled |

---

## Lead Scoring (Optional Enhancement)

Assign a score at enquiry creation to prioritise outbound timing:

| Signal | Score Weight |
|--------|-------------|
| Visited pricing page | +20 |
| Returned visitor | +15 |
| Referred by existing client | +25 |
| High-value service enquiry | +20 |
| Social media DM | +10 |
| Time since enquiry < 10 min | +15 |

- Score > 70 → Priority 1: call within 2 minutes
- Score 40–70 → Standard: call within 5 minutes
- Score < 40 → Low: call within 30 minutes

---

## Outbound Caller ID

- Use clinic's primary phone number as outbound caller ID
- Consistent number builds recognition / trust
- Never use personal staff numbers for AI outbound calls
