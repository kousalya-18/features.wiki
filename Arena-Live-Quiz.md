# Arena (Live Quiz)

| Path Type | Details |
|---|---|
| **Admin path** | Event detail → Arena tab → select a Canvas → enable / start / stop |
| **User path** | Joins via the same event QR/link already used for registration — no second QR required |

## Overview

A **live, synchronous multiple-choice quiz** module for event participants.

## Canvas (Question Authoring)

Questions are authored in a separate content-authoring flow ("**Canvas**") and selected into the Arena session from this tab.

- **Empty state:** *"No Arena session yet — pick a canvas below to set up the Arena for this Event."*

## Host Workflow

Enable → select/configure questions → start (go live) → run questions → stop/end → results and analytics.

## Results

Live results are **aggregated by default**; individual participant names or answer histories are not shown on the common result screen.

## Cross-reference

Because Arena participants join via the existing registration QR/link, the admin-side Registration QR ([Event Setup & Registration](Event-Setup-and-Registration)) doubles as the entry point for both event attendance and Arena participation.

> ⚠️ **Unconfirmed — please verify:** The `arena_live` feature flag defaults to **OFF** in the sandbox environment, and Arena has not been load-tested at scale (200+ concurrent participants) as of the last engineering review. See [Open Items](Open-Items).

## Testing Status

*(Source: Master Sheet — verify freshness against current build before relying on this section.)*

| Sub-feature | Status |
|---|---|
| Arena (Live Quiz) | 🟡 Built — not yet tested |

### Test Cases (Logged, Not Yet Run)

- [ ] Canvas questions persist correctly after creation/import
- [ ] Host enable → start → stop flow runs without errors
- [ ] Live leaderboard shows aliases only, never real names