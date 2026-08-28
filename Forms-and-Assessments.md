# Forms & Assessments

| | |
|---|---|
| **Admin path** | Forms (central module) → build form; Event detail → Forms tab → attach form |
| **User path** | Forms attached to an event are completed within the candidate's session flow |

## How it works

- Two form types: **Assessment form** and **Feedback form**.
- **Assessment forms** carry per-question marks and an overall time limit that begins counting down from the moment the candidate opens the form on the user side (e.g. 30 minutes) — a fixed countdown and per-question point allocation, not a live/aggregate scoring engine comparable to Arena.
- **Feedback forms** carry no scores or marks.
- Forms are created independently in the central Forms module, then manually attached to a specific event from that event's Forms tab — **creation and attachment are two separate steps.**
- **Event Forms tab:** lists forms attached to the event; empty state links out to the central Forms page.

## Cross-reference

> A form only becomes visible to candidates after it is both built centrally **and** attached to their specific event — building it alone does not surface it to any user.

## Testing status (from Master Sheet)

| Sub-feature | Status |
|---|---|
| Forms — Assessment | ✅ Available |
| Forms — Feedback | ✅ Available |

Test cases: Timer starts exactly on open and counts down (e.g. 30 min) · Marks recorded per question · Form only visible after being both built AND attached to the event · Submission after time-out is blocked · Feedback form carries no marks/score field · Feedback submission saved and visible to admin · Empty state on Event Forms tab links out to central Forms page.
