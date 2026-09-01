# Payments & Coupons

| Path Type | Details |
|---|---|
| **Admin path** | Event detail → Payments tab → Create pay link; Coupons (central module) |
| **User path** | Session detail → Payment information; discount code entry at checkout |

## Payment Link Generator
<img width="581" height="329" alt="payment" src="https://github.com/user-attachments/assets/3f28996e-9f98-4b8b-bbdf-ba1f321237d9" />

- Amount (₹)
- Optional expiry date and time
- **Create pay link** action

## Promotions
<img width="581" height="305" alt="payment promotions" src="https://github.com/user-attachments/assets/8d7d45a6-d698-458b-ac1c-7b4134b60c49" />

- Applicable to every participant registered for the event (not partner-specific)
- Gated until a payment amount is set
- Integrates with the Coupons module

## Manual (Candidate-Entered) Coupons

- **Fields:** code, discount type (e.g. Percent), value, internal label, max uses
- Created **Off by default** — must be explicitly **Activated**
- **List shows:** code, discount, usage (used/max), assignment, and status

## Partner-Linked Coupons

Coupons are also organized **under Partners**, not only as a flat event-wide list.

- An admin sends a partner an eligibility list
- The partner returns discount terms assigned **per individual candidate** (e.g. Student A — 10%, Student B — 25%), rather than one blanket rate for the whole partner
- See [Admission & Partner Collaboration](Admission-and-Partner-Collaboration) for the eligibility-import flow

### Internal (Auto-Generated) Coupons

- Generated automatically from the partner eligibility response
- Applied automatically at checkout, at the specific rate assigned to each candidate
- Codes are **never shown** in the Coupons list and **cannot be typed** by a candidate
- The code itself stays hidden from the candidate, but the resulting discount is visible at checkout — shown either as a specific discounted amount or a percentage/full-discount indicator (e.g. "50% off" or "Fully discounted")

## Cross-reference

The payment link an admin creates on the Payments tab is the same link a candidate sees and pays through on their Session Detail screen. The per-candidate discount rates a partner returns through the eligibility import ([Admission & Partner Collaboration](Admission-and-Partner-Collaboration)) are what generate each candidate's individual internal coupon, so a sponsored candidate never has to enter a code.

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Payments | 🟡 Built — not yet tested |
| Coupons | 🟡 Built — not yet tested |
| Partner-Internal Coupons | 🟠 Has prototype — not yet implemented |

### Test Cases (Logged, Not Yet Run)

- [ ] Pay link generates for the entered amount and honours expiry
- [ ] Promotions stay locked until an amount is set
- [ ] Payment status reflects correctly on candidate Session detail
- [ ] Coupon stays Off until explicitly Activated
- [ ] Usage cap enforced (blocks after max uses)
- [ ] Applied discount matches configured type/value
- [ ] Internal coupon code never appears in the Coupons list or UI
- [ ] Correct per-candidate rate applies automatically at checkout
- [ ] No code-entry field shown to the sponsored candidate