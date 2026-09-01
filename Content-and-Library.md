# Content & Library

| Path Type | Details |
|---|---|
| **Admin path** | Library (central module) → + New resource; Event detail → Content tab → Add from Library |
| **User path** | Library (browse materials); Session content surfaces within Session detail |

## Central Library
<img width="624" height="249" alt="library" src="https://github.com/user-attachments/assets/7b1011c4-0964-4cfd-9a96-c1cc5a99709d" />

Search by title or tag. **+ New resource** with a resource-type selector.

- Resources are **link-based** (e.g. YouTube, Drive), not direct file uploads
- **Fields:** resource type, title, link, comma-separated tags, and an internal-only note never shown to candidates
- Resources are **single-source**: editing a resource in the central Library updates it everywhere it is attached, rather than each event holding an independent copy

> ⚠️ **Unconfirmed — please verify:** Full list of resource types. **Video** is confirmed; PDF and Slides are referenced in placeholder text but not directly confirmed in testing. See [Open Items](Open-Items).

## Event Content Tab

- Candidate content block with a **Draft / Publish** state
- **Add from Library** action — attaches a central Library resource to this event
- Separate **Files** section (title, file type, pasted Drive/Dropbox link)
- Separate **Videos** section (title, YouTube link)

> ⚠️ **Unconfirmed — please verify:** Whether the Content tab's **Files/Videos** sections are the same underlying resource type as Library's Video/PDF/Slides selector displayed differently, or a genuinely separate system for event-specific content not sourced from the central Library. See [Open Items](Open-Items).

## User-Side Library
<img width="552" height="303" alt="library user" src="https://github.com/user-attachments/assets/3700db4c-ca53-4cdc-9040-8089f66edcf7" />

Browsable list of materials with **All / Recently Viewed / Saved** tabs, search, and an empty state when no materials exist.

## Cross-reference

A resource added to the central Library only reaches a candidate once an admin attaches it to that candidate's event via the Content tab's **Add from Library** action; it then appears in the candidate's Library and/or session content.

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Content & Library (overall) | ✅ Available |
| Library (central module) | ✅ Available |
| Event Content tab (Draft/Publish, Add from Library) | ⬜ Not yet in table — see test case below |

### Test Cases

- [ ] Editing a resource in central Library updates it everywhere attached
- [ ] Draft vs Publish state respected on Content tab
- [ ] Internal-only note never shown to candidate
- [ ] User Library All/Recently Viewed/Saved tabs & search work; empty state shown
- [ ] Search returns correct results by title/tag
- [ ] New resource form validates required fields
- [ ] Resource remains link-based (no direct file upload)