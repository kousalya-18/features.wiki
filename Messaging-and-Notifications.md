# Messaging & Notifications

| | |
|---|---|
| **Admin path** | Event detail → Messages tab → Send a message |
| **User path** | Notifications (bell icon) → updates panel |

## How it works

- **Send a message:** free-text body, optional join link (e.g. Google Meet), and custom button text.
- Messages **cannot be edited or deleted** once sent; corrections require a follow-up message.
- Delivery scope extends to everyone registered for the event and the rest of its series.
- "Seen" is defined as candidates who opened the notification, with a documented historical exception for messages sent before 10 August 2026.
- A **Sent log** records message history on the admin side.
- **User-side Notifications:** bell-icon entry point to an updates panel, with sound control, close action, and an empty state.

## Cross-reference

> Every message sent from an Event's Messages tab is what populates the candidate's Notifications panel and the Sent log the admin sees.

## Testing status (from Master Sheet)

**Messages — ✅ Available**

Test cases: Sent message appears in candidate Notifications · Messages cannot be edited/deleted once sent · Delivery reaches everyone registered for the event + series · Sent log records history on admin side; 'Seen' = opened.
