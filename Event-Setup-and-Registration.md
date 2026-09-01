# Event Setup & Registration

| Path Type | Details |
|---|---|
| **Admin path** | Partner detail → Schedule an event → Event detail → Overview tab → Registration QR |
| **User path** | Scan (QR scanner) → candidate joins the event → event appears under Sessions |
<img width="633" height="517" alt="event setup" src="https://github.com/user-attachments/assets/08dc74c4-8a9c-41d1-b51a-f8b8ea47c495" />

## Overview & Stats

Event header shows name, tags, date/time, and three stat cards: **Registered**, **Attended**, **Forms live**.

## Readiness Checklist

Live-evaluated on every page load (not manually ticked). Flags unset capacity, draft candidate content, or missing forms, alongside confirmed items (Name, Joining link, Admission).

## Preparation

Free-text, admin-only logistics to-do list (e.g. projector, trainer, snacks).

## Notes

Collapsible free-text notes.

## Registration QR

QR code and fixed registration link, with **Download**, **Copy link**, and **Regenerate** actions.

## Reach & Conversion

Funnel metrics (Link opens → Registered → Attended), with channel attribution.

> ⚠️ **Unconfirmed — please verify:** How "channel attribution via query parameters" works in practice — which parameters are used and where admins configure or view them.

## Timing & Registration

- Session start/end
- Separately configurable registration close date
- Journey tier selector — see the [Home page scope notes](Home#scope-notes); the Journey system is still in progress and mostly excluded from this wiki
- Edit times and Cancel event actions

## Follow-up Events

Add follow-up — explicitly shares the same audience and partner as the current event.

## Export Event Data

- Candidate activity
- Form responses
- Action log
- Reach / opens

## Cross-reference

The Registration QR generated here is exactly what the candidate scans with the user-side Scan feature to join the event.

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Overview — Registration QR | ✅ Available |
| Overview — Session Timing | ✅ Available |
| Regenerate invalidates old code | ⬜ Not yet in table — see test case below |
| Reach & conversion funnel accuracy | ⬜ Not yet in table — see test case below |
| Readiness checklist live state | ⬜ Not yet in table — see test case below |
| Registration close timing enforcement | ⬜ Not yet in table — see test case below |
| Edit times reflects on candidate side | ⬜ Not yet in table — see test case below |
| Cancel event reflects on user side | ⬜ Not yet in table — see test case below |
| Follow-up events inherit audience/partner | ⬜ Not yet in table — see test case below |

### Test Cases

- [ ] QR/link successfully registers a candidate
- [ ] Regenerate invalidates the old code
- [ ] Reach & conversion funnel updates correctly
- [ ] Readiness checklist reflects live state
- [ ] Registration closes exactly at configured date/time
- [ ] Edit times updates candidate-visible session time
- [ ] Cancel event reflects correctly on user side
- [ ] Follow-up events correctly inherit audience/partner