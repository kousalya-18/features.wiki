# Content & Library

| | |
|---|---|
| **Admin path** | Library (central module) → + New resource; Event detail → Content tab → Add from Library |
| **User path** | Library (browse materials); Session content surfaces within Session detail |

## How it works

- **Central Library:** search by title or tag; + New resource with a resource-type selector (**Video** confirmed; PDF and Slides referenced in placeholder text but not directly confirmed — see [Open Items](Open-Items)).
- Resources are **link-based** (e.g. YouTube, Drive), not direct file uploads. Fields: resource type, title, link, comma-separated tags, and an internal-only note never shown to candidates.
- Resources are **single-source**: editing a resource in the central Library updates it everywhere it is attached, rather than each event holding an independent copy.
- **Event Content tab:** candidate content block with a Draft / Publish state and an Add from Library action; separate Files (title, file type, pasted Drive/Dropbox link) and Videos (title, YouTube link) sections.
- **User-side Library:** browsable list of materials with All / Recently Viewed / Saved tabs, search, and an empty state when no materials exist.

## Cross-reference

> A resource added to the central Library only reaches a candidate once an admin attaches it to that candidate's event via the Content tab's Add from Library action; it then appears in the candidate's Library and/or session content.

## Testing status (from Master Sheet)

| Sub-feature | Status |
|---|---|
| Content & Library | ✅ Available |
| Library (central module) | ✅ Available |

Test cases: Editing a resource in central Library updates it everywhere attached · Draft vs Publish state respected on Content tab · Internal-only note never shown to candidate · User Library All/Recently Viewed/Saved tabs & search work; empty state shown · Search returns correct results by title/tag · New resource form validates required fields · Resource remains link-based (no direct file upload).
