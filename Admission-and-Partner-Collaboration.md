# Admission & Partner Collaboration

| Path Type | Details |
|---|---|
| **Admin path** | Event detail → Admission tab; Event detail → Partners tab |
| **User path** | Scan / registration link — open join, or pre-authorized via invite/eligibility list |

## Admission Tab

- **Default mode:** Open to anyone with the link or QR
- **Restrict to an invite list:** switches the event to invite-only mode
- **Import a list:** accepts a CSV with a `mobile` or `unique_id` column (name optional); candidates who haven't yet signed up can be pre-listed and are matched automatically the moment they register

> ⚠️ **Unconfirmed — please verify:** Only the default "open" admission mode was directly observed. The full workflow and UI for invite-list-restricted mode wasn't verified in detail. See [Open Items](Open-Items).

## Partners Tab

### Send a Roster to a Partner

Exports name, role, ID, organization, and attempt status (**never scores**) for that partner's own candidates only.

### Import a Partner's Eligibility List

- Gated behind having exported a roster first — a partner can only submit back eligibility for candidates already sent to them
- The returned list assigns discount terms **per individual candidate**, rather than a single rate for the whole partner

### Sponsored Candidates for This Event

A dedicated section for candidates sponsored via a partner.

### Multiple Partners per Event

A single event can involve multiple partners: one owning partner plus additional partners who sponsor or co-participate.

## Cross-reference

A candidate on a partner's imported eligibility list is matched automatically at registration — this is the same mechanism that produces the internal, auto-applied coupons described in [Payments & Coupons](Payments-and-Coupons).

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Admissions | 🟡 Built — not yet tested |
| Partners (collaboration) | 🟡 Built — not yet tested |

### Test Cases (Logged, Not Yet Run)

- [ ] Open mode allows any link/QR holder to register
- [ ] Invite-list mode blocks anyone not on the list
- [ ] CSV import matches by mobile/unique_id, name optional
- [ ] Roster export includes only that partner's own candidates, never scores
- [ ] Eligibility import gated until a roster has been sent
- [ ] Per-candidate discount terms apply correctly at checkout