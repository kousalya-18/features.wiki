# Open Items Requiring Clarification

Items identified during documentation review that need confirmation from the product or engineering team before being treated as settled. Each item also has a matching **⚠️ Unconfirmed — please verify** callout on its source page — when an item here is resolved, update the wording in both places (or better, delete the callout on the source page and remove the line here, keeping the source page as the single source of truth).

> **Status legend:** ⬜ Open · 🔄 Asked, awaiting answer · ✅ Resolved (ready to remove)

## 🔴 Major — Needs a Full Walkthrough

| Item | Source Page | Status | Notes |
|---|---|---|---|
| Admission tab invite-list-restricted mode | [Admission & Partner Collaboration](Admission-and-Partner-Collaboration) | ⬜ Open | Full workflow and UI not directly observed — only the default "open" mode was verified. |
| System → Testing module | [System Administration](System-Administration) | ⬜ Open | Not explored; remains fully undocumented. |
| Session count / progress calculation | [Sessions & Attendance](Sessions-and-Attendance) | ⬜ Open | Precise business logic behind session count, completion %, and overall progress not observable from the UI. |
| Journey / tier-progression feature-flag system | [Roadmap & In-Progress Features](Roadmap-and-In-Progress-Features) | ⬜ Open | Excluded from main docs as under active development; revisit once complete. |

## 🟡 Minor — Quick to Confirm

| Item | Source Page | Status | Notes |
|---|---|---|---|
| Unit category options for SME / business partners | [Organizations & Structure](Organizations-and-Structure) | ⬜ Open | A Unit tagged "College" was observed under an SME-type partner. Unclear whether unit categories are shared across partner types, or if this was a test-data artifact. |
| Library resource types | [Content & Library](Content-and-Library) | ⬜ Open | Video is confirmed. PDF and Slides are implied by placeholder text but not directly confirmed. |
| Event format options | [Event Setup & Registration](Event-Setup-and-Registration) | ⬜ Open | Confirmed set beyond Onsite and Hybrid unknown — a third option such as Online is plausible but unconfirmed. |
| Arena at scale | [Arena (Live Quiz)](Arena-Live-Quiz) | ⬜ Open | Production readiness for 200+ concurrent participants not load-tested as of last engineering review; `arena_live` flag defaults OFF in sandbox. |

---

**To resolve an item:** confirm the answer with product/engineering → update the source page (replace its ⚠️ callout with the confirmed fact) → change this table's Status to ✅ → remove the row once the wiki is next reviewed.