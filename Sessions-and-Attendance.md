# Sessions & Attendance

| Path Type | Details |
|---|---|
| **Admin path** | Event detail → Roster tab |
| **User path** | Home / Dashboard → Sessions (list) → Session detail |

## Admin: Roster Tab
<img width="733" height="526" alt="roster" src="https://github.com/user-attachments/assets/f8416486-93e1-4e26-bda2-92cfa3cff784" />

Live list of candidates registered via this specific event. Empty state shown when no registrations exist yet.

## User: Sessions List
<img width="467" height="437" alt="sessions - user" src="https://github.com/user-attachments/assets/8773b3a4-b8b7-4dd8-821e-f45e47ce79ac" />

- Summary line (e.g. "2 sessions in your journey")
- Per-session status: **ENDED** (lifecycle) shown separately from a green **completion checkmark** — two distinct status concepts
- Date/time
- Payment status

> ⚠️ **Unconfirmed — please verify:** What specifically triggers **ENDED** vs. the **completion checkmark**. Currently unclear whether ENDED simply means the session time has passed, while the checkmark means required activities were completed — or something else. See [Open Items](Open-Items).

## User: Session Detail

- Session information (name, date/time, location)
- Attendance status
- Session activities/content
- Completion status
- Peer review
- Payment information

> ⚠️ **Unconfirmed — please verify:** The precise business logic behind the Home/Dashboard session count, completed-sessions count, and overall progress percentage was not observable from the UI. Confirm with the dev team rather than assuming. See [Open Items](Open-Items).

## Cross-reference

A candidate appearing on the admin's Roster tab is the same registration that produces an entry in that candidate's user-side Sessions list.

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Roster (Sessions & Attendance) | ✅ Available |

### Test Cases

- [ ] Roster entry appears the moment a candidate registers
- [ ] Session status (ENDED vs. completion checkmark) displayed as two distinct concepts
- [ ] Empty state shown when no registrations exist