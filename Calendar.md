# Calendar

| Path Type | Details |
|---|---|
| **Admin path** | Calendar (top-level nav item) |
| **User path** | — (no direct user-facing equivalent) |

## Overview
<img width="828" height="312" alt="calendar" src="https://github.com/user-attachments/assets/6456c5f8-bbf0-4562-af39-195e406426d1" />

A cross-partner calendar aggregating all events.

- **On-page copy:** *"Tap a day with events to see details. Filter by partner below."*
- Month navigation (previous/next) plus a **Today** shortcut
- Partner filter chips: **All**, plus one chip per partner
- Events render as colored bars on their date; color is assigned per event/partner, not by a fixed category

## Viewing Event Details

Clicking a date opens a summary popover listing that day's events (partner, format, time), with a **View Details** link through to the full Event detail page.

## Scope

Calendar is **read/navigation only** — events are created from the Partner or Event pages, not from Calendar itself.

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Calendar | ✅ Available |

### Test Cases

- [ ] Clicking a date opens a summary popover with View Details link
- [ ] Partner filter chips correctly narrow events shown
- [ ] Calendar is read-only (no event creation from this screen)