# System Administration (Admin-Only)

| Path Type | Details |
|---|---|
| **Admin path** | System → Staff / Activity Log / Status / Backups / System Settings |
| **User path** | — (no user-side equivalent; every screen here is reached only through the admin console) |

## Staff

*On-page copy: "People who can sign in to the console."*

- Add a staff member by mobile number and role (roles observed: **Program Manager**, **Super Admin**)
- Current staff list shows name, phone number, role badge, and a delete action per member

### Testing Status

| Sub-feature | Status |
|---|---|
| Staff | ✅ Available |

- [ ] New staff member can sign in with assigned role
- [ ] Role-based access enforced correctly
- [ ] Delete removes console access immediately

## Activity Log

*On-page copy: "Actions taken by staff in the console — who did what, and when."*

- Filterable by action type ("All actions" dropdown)
- Each entry shows actor, action, entity type, and a relative timestamp (e.g. event created, institution created, session created, otp verified)
- Confirms `institution` is the underlying/backend term for the UI-facing `Partner` — see [Terminology](Terminology)
- A Unit is a structural/organizational entity identified by its Type and name; it is not itself logged as a session

### Testing Status

| Sub-feature | Status |
|---|---|
| Activity Log | ✅ Available |

- [ ] Filter by action type returns correct subset
- [ ] 'Institution' (backend) correctly maps to 'Partner' (UI)
- [ ] All key actions logged

## Status

*On-page copy: "A live snapshot of the running service."*

| Field | Observed Value |
|---|---|
| Version | dev |
| Environment | development |
| SMS mode | Sandbox |
| Database | Up |
| Redis | Not Configured |

Live counts (system-wide, cross-checkable against module dashboards): Candidates, Staff, Events, Partners, Forms.

### Testing Status

| Sub-feature | Status |
|---|---|
| Status | ✅ Available |

- [ ] Live counts match individual module dashboards
- [ ] Status fields reflect actual environment configuration

## Backups

*On-page copy: "Encrypted database backups run automatically every night (2–4 AM); the latest 7 are kept."*

- Backups are **AES-256 encrypted at rest**, decrypted only on authenticated download; every create and download is recorded in the Activity Log
- Manual **Back up now** action available
- Restore reference (on-page): decrypt is automatic on download, followed by `pg_restore -d <scratch_db> <file>.dump`

> ⚠️ **Unconfirmed — please verify:** In this environment, backups are **not currently configured** (requires the `BACKUP_ENCRYPTION_KEY` environment variable). Since backups aren't active here, the testing status below reflects on-page documentation review, not a live verified backup/restore cycle. Confirm actual restore behavior in an environment with backups enabled.

### Testing Status

| Sub-feature | Status |
|---|---|
| Backups | ✅ Available *(documented; not live-verified — see note above)* |

- [ ] Manual backup completes and is logged in Activity Log
- [ ] Download requires authentication and auto-decrypts
- [ ] Restore reference documented and verified in a live environment

## System Settings — Rate Limits

*On-page copy: "See and tune every rate-limit cap, reset live counters, and flip Event Mode for big events."*

| Limit | Window | Default |
|---|---|---|
| OTP requests per IP | 5 min | 20 |
| Event lookups per IP | 5 min | 30 |
| OTP verifications per IP | 5 min | 30 |
| Payment attempts per IP | 5 min | 10 |
| Coupon attempts per IP | 5 min | 20 |
| OTP requests per mobile number | 10 min | 5 |
| OTP requests per mobile number | 1 day | 10 |
| OTP verifications per mobile number | 10 min | 10 |

- Per-IP limits are intended to be raised for large events where many attendees share one WiFi/NAT IP
- Per-mobile limits are an anti-SMS-abuse guard; real candidates rarely hit them
- Additional controls: **Turn ON Event Mode** (global toggle for large events), **Restore safe defaults**, **Reset live counters** (per mobile/IP, or Reset ALL counters)

> **Feature flags:** System Settings also exposes flags governing the in-progress "Journey" tier-progression system (candidate dashboard journey cards, sequential tier admission, auto re-invitation, Forms/Arena locking by journey stage). Under active development — see [Roadmap](Roadmap-and-In-Progress-Features).

### Testing Status

| Sub-feature | Status |
|---|---|
| System Settings — Rate Limits | ✅ Available |

- [ ] Each rate limit throttles at its configured threshold
- [ ] Event Mode raises per-IP limits correctly
- [ ] Reset counters (single/ALL) clears live counters as expected

## Out of Scope

- **System → Testing** — intentionally left unexplored for this documentation pass
- Feature flags and the underlying Journey system — excluded as under active development