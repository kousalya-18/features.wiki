# Open Items Requiring Clarification

Items identified during documentation review that need confirmation from the product or engineering team before being treated as settled.

- **Unit category options for SME / business partners** — a Unit tagged "College" was observed under a partner created as SME / business type, rather than a business-specific category. Not conclusively established whether unit categories are shared across partner types or whether this was a selection made during testing.
- **Library resource types** — the full list of resource types available in the Library's New Resource dropdown beyond Video (PDF and Slides are implied by placeholder text but not directly confirmed).
- **Event format options** — the complete set beyond Onsite and Hybrid (a third option such as Online is plausible but unconfirmed).
- **Admission tab invite-list-restricted mode** — full workflow and UI not directly observed (only the default "open" mode was verified).
- **Session count / progress calculation** — the precise business logic behind user-side session count, completion percentage, and overall progress calculations was not observable from the UI.
- **System → Testing module** — not explored; remains fully undocumented.
- **Journey / tier-progression feature-flag system** — excluded from the main docs as under active development; revisit once complete. See [Roadmap](Roadmap-and-In-Progress-Features).
- **Arena at scale** — production readiness for 200+ concurrent participants has not been load-tested as of the last engineering review; `arena_live` flag defaults to off in the sandbox.

> As items here get resolved, move the answer into the relevant feature page and delete the line here.
