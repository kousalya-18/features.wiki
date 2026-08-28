# Event Setup & Registration

| | |
|---|---|
| **Admin path** | Partner detail → Schedule an event → Event detail → Overview tab → Registration QR |
| **User path** | Scan (QR scanner) → candidate joins the event → event appears under Sessions |

## How it works

- Event header shows name, tags, date/time, and three stat cards: **Registered**, **Attended**, **Forms live**.
- **Readiness checklist** — live-evaluated on every page load (not manually ticked); flags unset capacity, draft candidate content, or missing forms, alongside confirmed items (Name, Joining link, Admission).
- **Preparation** — free-text, admin-only logistics to-do list (e.g. projector, trainer, snacks).
- **Notes** — collapsible free-text notes.
- **Registration QR** — QR code and fixed registration link, with Download, Copy link, and Regenerate actions.
- **Reach & conversion** — funnel metrics (Link opens → Registered → Attended), with channel attribution via query parameters.
- **Timing & registration** — session start/end, a separately configurable registration close date, a Journey tier selector, Edit times and Cancel event actions.
- **Follow-up events** — Add follow-up, explicitly sharing the same audience and partner as the current event.
- **Export event data** — Candidate activity, Form responses, Action log, Reach / opens.

## Cross-reference

> The Registration QR generated here is exactly what the candidate scans with the user-side Scan feature to join the event.

## Testing status (from Master Sheet)

| Sub-feature | Status |
|---|---|
| Overview — Registration QR | ✅ Available |
| Overview — Session Timing | ✅ Available |

Test cases: QR/link successfully registers a candidate · Regenerate invalidates the old code · Reach & conversion funnel updates correctly · Readiness checklist reflects live state · Registration closes exactly at configured date/time · Edit times updates candidate-visible session time · Cancel event reflects correctly on user side · Follow-up events correctly inherit audience/partner.
