# End-to-End Testing Flow

Walk the whole candidate + admin journey in order, verifying the hand-off at each step. Use this as a regression checklist before a release.

| Step | Actor | Action | Expected Result / What to Verify |
|---|---|---|---|
| 1 | Admin | Create a Partner (institution/company) and, if needed, add Units (College/Department/Batch/Section) under it. | Partner saves and appears in the Partners list; Unit structure reflects the correct parent/child nesting. |
| 2 | Admin | From the Partner, schedule a new Event (name, date/time, format, capacity). | Event appears in Calendar and on the Partner page; readiness checklist flags any missing pieces (capacity, content, forms). |
| 3 | Admin | Open the Event's Overview tab and generate/copy the Registration QR. | QR code and fixed link are generated; Download / Copy link / Regenerate all work correctly. |
| 4 | Admin | Build a Form centrally (Forms module) — Assessment and/or Feedback — then attach it to the Event via the Forms tab. | Form is NOT visible to any user until both built and attached; once attached it shows under the Event's Forms tab. |
| 5 | Admin | Add Content: create/select a resource in the central Library, then attach it via the Event's Content tab (Add from Library) and set Draft/Publish. | Resource only reaches the candidate once attached and Published. |
| 6 | User | Candidate scans the Registration QR (or opens the link) to register for the Event. | Candidate is registered; entry appears instantly on the Admin's Roster tab; Reach & conversion funnel updates (Link opens → Registered). |
| 7 | User | Candidate opens Home/Dashboard → Sessions and views the Session Detail for the registered event. | Session shows correct date/time, location, attendance status, and any attached content/library items. |
| 8 | Admin | Send a Message to the Event (Messages tab) with an optional join link. | Message appears in the candidate's Notifications (bell icon) panel; Sent log on admin side records it; message cannot later be edited/deleted. |
| 9 | User | Candidate opens the attached Form (Assessment or Feedback) from the session flow and submits it. | Assessment: timer starts on open and enforces the countdown; marks recorded per question. Feedback: submission saved with no marks. Admin receives the response under Event exports (Form responses). |
| 10 | Admin | Create a Payment link (Payments tab) for the Event, with optional expiry. | Pay link generates correctly and is gated appropriately (Promotions only available once amount is set). |
| 11 | User | Candidate opens Session Detail → Payment information and completes payment (entering a manual coupon code where applicable). | Same pay link created by admin is shown; manual coupon discount is validated and applied correctly at checkout; internal/auto-coupons apply silently with no code entry required. |
| 12 | Admin | (If applicable) Send a roster to a Partner and later import that Partner's returned eligibility list. | Partner receives only their own candidates' roster (no scores); returned eligibility assigns individual discount rates that auto-generate internal coupons for those candidates. |
| 13 | Admin | Open the Event's Arena tab, select a Canvas, and run enable → start → stop. | Candidates join via the same Registration QR/link (no second QR); live results aggregate correctly without exposing individual identities on the shared screen. |
| 14 | Admin | Export Event data (Candidate activity, Form responses, Action log, Reach/opens) from the Overview tab. | Exported data matches what was recorded across every step above. |
| 15 | User | Candidate reviews Home/Dashboard → 'Your Progress' widget after the session ends. | Sessions-completed count and progress percentage reflect the completed session; candidate can only see their own data. |
| 16 | Admin | Check System → Activity Log and System → Status for the full trail of the above actions. | Every action (event created, form attached, session created, OTP verified, etc.) is logged with actor, action, and timestamp; live counts match module dashboards. |

Each step links to its detailed feature page — see the [Feature / Navigation Matrix](Feature-Navigation-Matrix) for quick jumps.
