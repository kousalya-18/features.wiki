# Arena (Live Quiz)

| | |
|---|---|
| **Admin path** | Event detail → Arena tab → select a Canvas → enable / start / stop |
| **User path** | Joins via the same event QR/link already used for registration — no second QR required |

## How it works

- A **live, synchronous multiple-choice quiz** module for event participants.
- Questions are authored in a separate content-authoring flow ("**Canvas**") and selected into the Arena session from this tab; empty state: *"No Arena session yet — pick a canvas below to set up the Arena for this Event."*
- **Host workflow:** enable → select/configure questions → start (go live) → run questions → stop/end → results and analytics.
- Live results are **aggregated by default**; individual participant names or answer histories are not shown on the common result screen.

## Cross-reference

> Because Arena participants join via the existing registration QR/link, the admin-side Registration QR ([Event Setup & Registration](Event-Setup-and-Registration)) doubles as the entry point for both event attendance and Arena participation.

## Testing status (from Master Sheet)

**Arena (Live Quiz) — 🟡 Built — not yet tested**

Test cases logged: Canvas questions persist correctly after creation/import · Host enable → start → stop flow runs without errors · Live leaderboard shows aliases only, never real names.

> Note: `arena_live` feature flag defaults to OFF in the sandbox environment, and Arena has not been load-tested at scale (200+ concurrent participants) as of the last engineering review. See [Open Items](Open-Items).
