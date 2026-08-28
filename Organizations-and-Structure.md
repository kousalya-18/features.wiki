# Organizations & Structure

| | |
|---|---|
| **Admin path** | Partners (list) → + New Partner → Partner detail → Structure section → Add unit |
| **User path** | Profile — candidate sees their own organization / category info (read-only) |

## How it works

- **Partner** — the umbrella organization (called `institution` in the Activity Log). Two types: Educational institution (College / school) or SME / business (Company or firm).
- **New Partner form fields:** Partner type, Partner name (required), City, Contact name, Contact phone (all optional except type/name).
- **Partner detail page:** status badge, events/units summary line, Archive action, + New Event action.
- **Unit** — a child entity nested under a Partner, identified only by a **Type** tag (College, School, Department, Batch, or Section) and a **name**. It's a structural/organizational entity, not a session or event in its own right. The Structure section shows an empty state ("No structure yet") when none exist.
- **Add unit form fields:** Type (dropdown — College, School, Department, Batch, Section), Name (text, e.g. "CSE Department"), Parent (optional dropdown, defaults to "Top level (no parent)") — lets a Unit nest under another Unit, so a Partner's structure can go multiple levels deep (College → Department → Batch → Section).
- Events do **not** require a Unit to exist first — Units and Events are managed independently on a Partner's page.

## Cross-reference

> The Partner/Unit a candidate belongs to is what populates the organization details shown read-only on their Profile screen.

## Open question

Unit category options for SME / business partners weren't conclusively confirmed — a Unit tagged "College" was observed under an SME-type partner during review. See [Open Items](Open-Items).
