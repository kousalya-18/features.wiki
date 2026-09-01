# Messaging & Notifications

| Path Type | Details |
|---|---|
| **Admin path** | Event detail → Messages tab → Send a message |
| **User path** | Notifications (bell icon) → updates panel |

## Admin: Send a Message
<img width="575" height="356" alt="messages" src="https://github.com/user-attachments/assets/6624187a-ddc5-4518-9a91-a31f3b53f9b6" />

- Free-text body
- Optional join link (e.g. Google Meet)
- Custom button text
- Messages **cannot be edited or deleted** once sent — corrections require a follow-up message
- Delivery scope extends to everyone registered for the event **and the rest of its series**

> ⚠️ **Unconfirmed — please verify:** "Seen" is defined as candidates who opened the notification, with a documented historical exception for messages sent before 10 August 2026. The exact nature of that exception (why it exists, how it affects reporting) wasn't detailed — confirm with the dev team. See [Open Items](Open-Items).

## Admin: Sent Log

Records message history on the admin side.

## User: Notifications Panel

Bell-icon entry point to an updates panel, with sound control, close action, and an empty state.

## Cross-reference

Every message sent from an Event's Messages tab is what populates the candidate's Notifications panel and the Sent log the admin sees.

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Messages | ✅ Available |

### Test Cases

- [ ] Sent message appears in candidate Notifications
- [ ] Messages cannot be edited/deleted once sent
- [ ] Delivery reaches everyone registered for the event + series
- [ ] Sent log records history on admin side
- [ ] "Seen" = opened