# Payments & Coupons

| | |
|---|---|
| **Admin path** | Event detail → Payments tab → Create pay link; Coupons (central module) |
| **User path** | Session detail → Payment information; discount code entry at checkout |

## How it works

- **Payment link generator:** amount (₹), optional expiry date and time, Create pay link.
- **Promotions:** applicable to every participant registered for the event (not partner-specific); gated until a payment amount is set; integrates with the Coupons module.
- **Manual (candidate-entered) coupons:** code, discount type (e.g. Percent), value, internal label, max uses; created **Off by default** and must be explicitly Activated. List shows code, discount, usage (used/max), assignment, and status.
- Coupons are also organized **under Partners**, not only as a flat event-wide list: an admin sends a partner an eligibility list, and the partner returns discount terms assigned **per individual candidate** (e.g. Student A — 10%, Student B — 25%) rather than one blanket rate for the whole partner.
- **Internal (auto-generated) coupons:** generated automatically from that partner eligibility response and applied automatically at checkout, at the specific rate assigned to each candidate; codes are never shown in the Coupons list and cannot be typed by a candidate.
- The coupon code itself stays hidden from the candidate, but the resulting discount is visible to them at checkout — shown either as a specific discounted amount or as a percentage / full-discount indicator (e.g. "50% off" or "Fully discounted").

## Cross-reference

> The payment link an admin creates on the Payments tab is the same link a candidate sees and pays through on their Session Detail screen; the per-candidate discount rates a partner returns through the eligibility import ([Admission & Partner Collaboration](Admission-and-Partner-Collaboration)) are what generate each candidate's individual internal coupon, so a sponsored candidate never has to enter a code.

## Testing status (from Master Sheet)

| Sub-feature | Status |
|---|---|
| Payments | 🟡 Built — not yet tested |
| Coupons | 🟡 Built — not yet tested |
| Partner-Internal Coupons | 🟠 Has prototype — not yet implemented |

Test cases logged: Pay link generates for the entered amount and honours expiry · Promotions stay locked until an amount is set · Payment status reflects correctly on candidate Session detail · Coupon stays Off until explicitly Activated · Usage cap enforced (blocks after max uses) · Applied discount matches configured type/value · Internal coupon code never appears in the Coupons list or UI · Correct per-candidate rate applies automatically at checkout · No code-entry field shown to the sponsored candidate.
