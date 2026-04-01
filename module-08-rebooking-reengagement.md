# Module 08: Rebooking & Re-engagement Flows

## Purpose
Proactively prompt clients due for follow-up treatment to rebook, and re-engage lapsed clients who have not been in contact for an extended period.

---

## Two Distinct Flows

| Flow | Target | Trigger |
|------|--------|---------|
| Rebooking | Active clients with no upcoming appointment | Treatment interval elapsed |
| Re-engagement | Lapsed clients with no contact in 90+ days | Inactivity threshold |

---

## Flow A: Rebooking (Active Clients)

### Trigger Logic (Middleware — Nightly Sync)

```
Nightly Cliniko sync
        │
        ▼
For each patient:
  - Last appointment date?
  - Upcoming appointment? (any in Cliniko)
  - Treatment type?
        │
        ▼
Calculate: days since last appointment
        │
        ▼
Compare to rebooking interval (per treatment):
  ├── Physio: 14 days
  ├── Massage: 28 days
  ├── Acupuncture: 21 days
  └── Rehab: 7 days
        │
  Interval exceeded AND no upcoming appointment?
        │
        ├── YES → Add GHL tag: `rebooking_due`
        │         Move to: "Rebooking Campaign" pipeline stage
        │         Trigger: Rebooking outreach sequence
        └── NO  → No action
```

### Rebooking Outreach Sequence

```
Day 0 (tag added): SMS — rebooking nudge
        │
  No response in 48h?
        │
Day 2: Email — "We miss you" with booking link
        │
  No response in 48h?
        │
Day 4: Outbound AI call (suppression check first)
        │
  No response / no booking?
        │
Day 7: Final SMS with limited-time offer (optional)
        │
  Still no booking?
        │
→ Move to Re-engagement flow (Flow B)
```

### Rebooking AI Call Script

```
"Hi [First Name], it's [AI Name] from [Clinic Name].
We noticed it's been about [X weeks] since your last session
with [Practitioner]. We just wanted to check in and see if
you'd like to get another appointment in.

How have you been feeling since your last visit?"

[Patient responds positively → offer slots]
[Patient unsure → light objection handling]
[Patient declines → note reason, tag, exit]
```

---

## Flow B: Re-engagement (Lapsed Clients)

### Trigger Logic

```
Contact has:
  - Last appointment > 90 days ago (configurable)
  - No active GHL automation running
  - Not in DND / suppressed state
  - Not already in "Closed Lost"
        │
        ▼
Add tag: `lapsed_client`
Move pipeline to: "Re-engagement"
Enrol in re-engagement sequence
```

### Re-engagement Sequence

```
Day 0: SMS — "We've been thinking of you" + personal touch
        │
Day 3: Email — Highlight new services / offers / testimonials
        │
Day 7: Outbound AI call (personal check-in)
        │
  Call answered and interested?
  ├── YES → Consultation flow → booking (Module 3)
  └── NO  → Day 10: Final SMS ("We'll be here when you're ready")
                │
         No response → Move to "Closed Lost" pipeline stage
```

### Re-engagement AI Call Script

```
"Hi [First Name], this is [AI Name] from [Clinic Name].
We noticed it's been a while since we've seen you and just
wanted to reach out to see how you've been getting on.

Is there anything we can help you with, or shall we get
you booked back in?"
```

---

## Rebooking Interval Configuration

```json
{
  "rebooking_intervals_days": {
    "physio_initial": 14,
    "physio_followup": 7,
    "sports_massage": 28,
    "deep_tissue_massage": 21,
    "acupuncture": 21,
    "post_surgical_rehab": 7
  },
  "lapsed_threshold_days": 90,
  "re_engagement_final_days": 10
}
```

---

## GHL Tags Used

| Tag | Meaning |
|-----|---------|
| `rebooking_due` | In interval window, no upcoming appointment |
| `rebooking_sequence_active` | Currently in rebooking outreach |
| `lapsed_client` | No contact for 90+ days |
| `re_engagement_active` | In re-engagement sequence |
| `re_engaged` | Successfully rebooked from lapsed state |
| `closed_lost` | No response after full sequence |

---

## Suppression During Rebooking

Before each outreach step:
- Check: already booked? → stop sequence
- Check: DND / unsubscribed? → suppress
- Check: active conversation in GHL? → delay
- Check: welfare call due in < 24h? → hold rebooking contact

---

## Reporting KPIs

| Metric | Formula |
|--------|---------|
| Rebooking rate | Rebooked / Rebooking due contacts |
| Re-engagement rate | Re-engaged / Lapsed clients contacted |
| Avg days to rebook | Date rebooked − Date rebooking sequence started |
| Channel conversion | % booked via SMS vs email vs AI call |
| Sequence drop-off | At which step most contacts disengage |
