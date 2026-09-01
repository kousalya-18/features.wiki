# Forms & Assessments

| Path Type | Details |
|---|---|
| **Admin path** | Forms (central module) → build form; Event detail → Forms tab → attach form |
| **User path** | Forms attached to an event are completed within the candidate's session flow |

## Form Types

There are two form types: **Assessment form** and **Feedback form**.

### Assessment Forms

- Per-question marks and an overall time limit
- Countdown begins the moment the candidate opens the form on the user side (e.g. 30 minutes)
- This is a **fixed countdown with per-question point allocation** — not a live/aggregate scoring engine comparable to [Arena](Arena-Live-Quiz)

### Feedback Forms

Carry no scores or marks.

## Creation & Attachment
<img width="579" height="397" alt="forms" src="https://github.com/user-attachments/assets/56823a3d-be84-4b59-9ea4-e52d2f8bbe6b" />

Forms are created independently in the central **Forms** module, then manually attached to a specific event from that event's **Forms tab** — **creation and attachment are two separate steps.**

## Event Forms Tab

Lists forms attached to the event. Empty state links out to the central Forms page.

## Cross-reference

A form only becomes visible to candidates after it is both built centrally **and** attached to their specific event — building it alone does not surface it to any user.

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Forms — Assessment | ✅ Available |
| Forms — Feedback | ✅ Available |

### Test Cases

- [ ] Timer starts exactly on open and counts down (e.g. 30 min)
- [ ] Marks recorded per question
- [ ] Form only visible after being both built AND attached to the event
- [ ] Submission after time-out is blocked
- [ ] Feedback form carries no marks/score field
- [ ] Feedback submission saved and visible to admin
- [ ] Empty state on Event Forms tab links out to central Forms page