# Roadmap & In-Progress Features

Features not yet fully live, grouped by build stage (from the Master Sheet). Move an item to its feature page and mark it Available once tested and shipped.

## 🟡 Built — Not Yet Tested

| Feature | Description |
|---|---|
| [Payments](Payments-and-Coupons) | Payment link generation, expiry, promotions gating. |
| [Admissions](Admission-and-Partner-Collaboration) | Open vs. invite-only admission, CSV import matching. |
| [Partners (collaboration)](Admission-and-Partner-Collaboration) | Roster export/eligibility import between admin and partner. |
| [Arena (Live Quiz)](Arena-Live-Quiz) | Live synchronous quiz module. |
| [Coupons](Payments-and-Coupons) | Manual discount codes. |
| Merge Cohorts *(no page yet)* | Combines multiple batches/cohorts into a single working group, so scheduling, rosters, and reporting can be managed together instead of separately. |
| Feature Flags *(no page yet — see [Journey system](#the-journey-system) below)* | Toggles controlling rollout of the in-progress "Journey" tier-progression system — candidate journey dashboard, auto-provisioning, sequential stage enforcement. |

### Test Cases

- [ ] Merge Cohorts: merged cohort shows combined roster correctly
- [ ] Merge Cohorts: scheduling/reporting reflects the merged group, not the originals separately
- [ ] Feature Flags: each flag independently toggles its behaviour
- [ ] Feature Flags: default OFF confirmed for all six flags
- [ ] Feature Flags: no unintended behaviour change when flipped

## 🟠 Has Prototype — Not Yet Implemented

| Feature | Description |
|---|---|
| [Partner-Internal Coupons](Payments-and-Coupons) | Auto-generated, silently-applied discounts from partner eligibility responses. |
| PPT (Presentation module) *(no page yet)* | Deliver presentation slide decks directly within the app's content or session flow, instead of relying on an external link. |

### Test Cases

- [ ] PPT: slide deck renders correctly within session/content flow
- [ ] PPT: navigation between slides works on both desktop and mobile

## 💡 Idea Stage — Not Yet Pitched or Implemented

| Feature | Description |
|---|---|
| 200-Hour Bootcamp Program *(Journey pathway — no page yet)* | A planned entry pathway where candidates aiming for the 600-hour bootcamp can skip the 200-hour stage by clearing an entry Assessment; others progress step-by-step through the regular 200 → 600 hour sequence. |

### Test Cases

- [ ] Candidates clearing entry Assessment route directly to 600-hour track
- [ ] Others follow the standard sequence
- [ ] Journey tier selector reflects correct pathway per candidate

## The "Journey" System

Several items above — **Feature Flags** and the **200-Hour Bootcamp Program** — are part of a broader in-progress tier-progression system: candidate journey dashboard cards, sequential tier admission, auto re-invitation, and Forms/Arena locking by journey stage.

The six specific flags (referenced on [Home](Home#scope-notes)) are: `arena_live`, `auto_provisioning`, `journey_dashboard`, `open_signup`, `progression_enforce`, `progression_shadow`.

It's under active development and intentionally excluded from the main feature docs until it stabilizes.

> ⚠️ **Unconfirmed — please verify:** No priority/sequencing is indicated for which 🟡 items will be tested and shipped next. If your team has a target order, add it here.