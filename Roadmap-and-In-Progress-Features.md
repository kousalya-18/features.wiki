# Roadmap & In-Progress Features

Features not yet fully live, grouped by build stage (from the Master Sheet). Move an item to its feature page and mark it Available once tested and shipped.

## 🟡 Built — not yet tested

| Feature | Description |
|---|---|
| [Payments](Payments-and-Coupons) | Payment link generation, expiry, promotions gating. |
| [Admissions](Admission-and-Partner-Collaboration) | Open vs. invite-only admission, CSV import matching. |
| [Partners (collaboration)](Admission-and-Partner-Collaboration) | Roster export/eligibility import between admin and partner. |
| [Arena (Live Quiz)](Arena-Live-Quiz) | Live synchronous quiz module. |
| [Coupons](Payments-and-Coupons) | Manual discount codes. |
| Merge Cohorts | Combines multiple batches/cohorts into a single working group, so scheduling, rosters, and reporting can be managed together instead of separately. Test cases: merged cohort shows combined roster correctly; scheduling/reporting reflects the merged group, not the originals separately. |
| Feature Flags | Toggles controlling rollout of the in-progress "Journey" tier-progression system — candidate journey dashboard, auto-provisioning, sequential stage enforcement. Test cases: each flag independently toggles its behaviour; default OFF confirmed for all six flags; no unintended behaviour change when flipped. |

## 🟠 Has prototype — not yet implemented

| Feature | Description |
|---|---|
| [Partner-Internal Coupons](Payments-and-Coupons) | Auto-generated, silently-applied discounts from partner eligibility responses. |
| PPT (Presentation module) | Deliver presentation slide decks directly within the app's content or session flow, instead of relying on an external link. Test cases: slide deck renders correctly within session/content flow; navigation between slides works on both desktop and mobile. |

## 💡 Idea stage — not yet pitched or implemented

| Feature | Description |
|---|---|
| 200-Hour Bootcamp Program (Journey pathway) | A planned entry pathway where candidates aiming for the 600-hour bootcamp can skip the 200-hour stage by clearing an entry Assessment; others progress step-by-step through the regular 200 → 600 hour sequence. Test cases: candidates clearing entry Assessment route directly to 600-hour track; others follow the standard sequence; Journey tier selector reflects correct pathway per candidate. |

## The "Journey" system

Several of the above (Feature Flags, 200-Hour Bootcamp) are part of a broader in-progress tier-progression system: candidate journey dashboard cards, sequential tier admission, auto re-invitation, and Forms/Arena locking by journey stage. It's under active development and intentionally excluded from the main feature docs until it stabilizes.
