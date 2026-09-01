# Organizations & Structure

| Path Type | Details |
|---|---|
| **Admin path** | Partners (list) → + New Partner → Partner detail → Structure section → Add unit |
| **User path** | Profile — candidate sees their own organization/category info (read-only) |

## Partner
<img width="800" height="426" alt="Organizations and Structure 2" src="https://github.com/user-attachments/assets/08a4e76d-77af-4482-aebe-05884f2388a8" />

The umbrella organization. See [Terminology](Terminology) for its backend/Activity Log naming.

- **Two types:** Educational institution (College / School) or SME / business (Company or firm)
- **New Partner form fields:** Partner type, Partner name (required); City, Contact name, Contact phone (optional)
- **Partner detail page shows:** status badge, events/units summary line, Archive action, + New Event action

## Unit
<img width="496" height="169" alt="unit" src="https://github.com/user-attachments/assets/673a0884-339a-45f7-a7c8-254b81404b67" />

A child entity nested under a Partner. It's a structural/organizational entity, **not** a session or event in its own right.

- Identified by a **Type** tag (College, School, Department, Batch, or Section) and a **Name**
- The Structure section shows an empty state ("No structure yet") when none exist
- **Add unit form fields:**
  - Type (dropdown — College, School, Department, Batch, Section)
  - Name (text, e.g. "CSE Department")
  - Parent (optional dropdown, defaults to "Top level (no parent)") — lets a Unit nest under another Unit

> ⚠️ **Unconfirmed — please verify:** Whether Unit nesting has a maximum depth, or is genuinely unlimited. Currently only observed up to 3 levels (College → Department → Batch → Section).

> ⚠️ **Unconfirmed — please verify:** Unit Type options for SME/business partners. A Unit tagged "College" was observed under an SME-type partner during review — unclear if Unit Type options are restricted by Partner type at all, or shared across both. See [Open Items](Open-Items).

## Relationship to Events

Events do **not** require a Unit to exist first — Units and Events are managed independently on a Partner's page.

## Cross-reference

The Partner/Unit a candidate belongs to is what populates the organization details shown read-only on their Profile screen.