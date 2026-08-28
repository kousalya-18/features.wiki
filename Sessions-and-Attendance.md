# Sessions & Attendance

| | |
|---|---|
| **Admin path** | Event detail → Roster tab |
| **User path** | Home / Dashboard → Sessions (list) → Session detail |

## How it works

- **Admin Roster tab:** live list of candidates registered via this specific event; empty state shown when no registrations exist yet.
- **User Sessions list:** summary line (e.g. "2 sessions in your journey"), per-session status — **ENDED** (lifecycle) shown separately from a green **completion checkmark** (two distinct status concepts), date/time, and payment status.
- **Session Detail (user side):** session information (name, date/time, location), attendance status, session activities/content, completion status, peer review, and payment information.

> The precise business logic behind the Home/Dashboard session count, completed-sessions count, and overall progress percentage was not observable from the UI — confirm with the dev team rather than assuming. See [Open Items](Open-Items).

## Cross-reference

> A candidate appearing on the admin's Roster tab is the same registration that produces an entry in that candidate's user-side Sessions list.

## Testing status (from Master Sheet)

**Roster (Sessions & Attendance) — ✅ Available**

Test cases: Roster entry appears the moment a candidate registers · Session status (ENDED vs. completion checkmark) displayed as two distinct concepts · Empty state shown when no registrations exist.
