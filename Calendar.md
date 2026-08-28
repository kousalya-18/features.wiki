# Calendar

| | |
|---|---|
| **Admin path** | Calendar (top-level nav item) |
| **User path** | — (no direct user-facing equivalent) |

## How it works

- A cross-partner calendar aggregating all events. On-page copy: *"Tap a day with events to see details. Filter by partner below."*
- Month navigation (previous/next) plus a **Today** shortcut.
- Partner filter chips: **All**, plus one chip per partner.
- Events render as colored bars on their date; color is assigned per event/partner, not by a fixed category.
- Clicking a date opens a summary popover listing that day's events (partner, format, time) with a **View Details** link through to the full Event detail page.
- Calendar is **read/navigation only** — events are created from the Partner or Event pages, not from Calendar itself.

## Testing status (from Master Sheet)

**Calendar — ✅ Available**

Test cases: Clicking a date opens a summary popover with View Details link · Partner filter chips correctly narrow events shown · Calendar is read-only (no event creation from this screen).
