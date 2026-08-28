# Admission & Partner Collaboration

| | |
|---|---|
| **Admin path** | Event detail → Admission tab; Event detail → Partners tab |
| **User path** | Scan / registration link — open join, or pre-authorized via invite/eligibility list |

## How it works

- **Admission tab default mode:** Open to anyone with the link or QR.
- **Restrict to an invite list:** switches the event to invite-only mode.
- **Import a list:** accepts a CSV with a `mobile` or `unique_id` column (name optional); candidates who haven't yet signed up can be pre-listed and are matched automatically the moment they register.
- **Partners tab — Send a roster to a partner:** exports name, role, ID, organization, and attempt status (never scores) for that partner's own candidates only.
- **Partners tab — Import a partner's eligibility list:** gated behind having exported a roster first; a partner can only submit back eligibility for candidates already sent to them. The returned list assigns discount terms **per individual candidate** rather than a single rate for the whole partner.
- **Sponsored candidates for this event:** a dedicated section for candidates sponsored via a partner.
- A single event can involve **multiple partners:** one owning partner plus additional partners who sponsor or co-participate.

> Only the default "open" admission mode was directly observed; the full workflow and UI for invite-list-restricted mode wasn't verified in detail. See [Open Items](Open-Items).

## Cross-reference

> A candidate on a partner's imported eligibility list is matched automatically at registration — this is the same mechanism that produces the internal, auto-applied coupons described in [Payments & Coupons](Payments-and-Coupons).

## Testing status (from Master Sheet)

| Sub-feature | Status |
|---|---|
| Admissions | 🟡 Built — not yet tested |
| Partners (collaboration) | 🟡 Built — not yet tested |

Test cases logged: Open mode allows any link/QR holder to register · Invite-list mode blocks anyone not on the list · CSV import matches by mobile/unique_id, name optional · Roster export includes only that partner's own candidates, never scores · Eligibility import gated until a roster has been sent · Per-candidate discount terms apply correctly at checkout.
