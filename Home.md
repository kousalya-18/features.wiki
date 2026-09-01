# my.i45g.com — Application Wiki

<p align="left">
  <img width="675" height="150" alt="i45g logo" src="https://github.com/user-attachments/assets/0bfb4411-001c-480a-a708-3a464dca01aa" />
</p>

**i45G Coaching & Cohort Management Platform**

A dual-sided platform connecting the **i45G Admin console** with a **candidate-facing application**. Admins manage Partners (institutions/companies), schedule Events, build Forms and Library content, run Payments, Coupons, Messaging, Admission and the live Arena quiz module. Candidates register via QR/link, attend sessions, complete forms, view library content, make payments, and track their own progress.

> **Note:** The Journey tier-progression system is planned but not yet implemented in this build. See [Roadmap and In-Progress Features](Roadmap-and-In-Progress-Features) for details.

> Documented from a **development/sandbox** environment (Version: dev · Environment: development · SMS mode: Sandbox · Redis: Not Configured). Some behavior may differ in production.

## Start here

| Page | What it covers |
|---|---|
| [Navigation Map](Navigation-Map) | Quick-reference nav trees for both the User app and Admin console |
| [Getting Started](Getting-Started) | Setup instructions *(needs input — see page)* |
| [Feature / Navigation Matrix](Feature-Navigation-Matrix) | One table mapping every feature to its admin path, user path, and access level |
| [End-to-End Testing Flow](End-to-End-Testing-Flow) | The full candidate + admin journey, step by step |
| [Roadmap & In-Progress Features](Roadmap-and-In-Progress-Features) | What's built-not-tested, prototyped, or still an idea |
| [Open Items Requiring Clarification](Open-Items) | Known gaps to confirm with the dev team |
| [Terminology](Terminology) | Admin UI terms vs. backend/Activity Log terms |

## Feature areas

- [Organizations & Structure](Organizations-and-Structure)
- [Event Setup & Registration](Event-Setup-and-Registration)
- [Sessions & Attendance](Sessions-and-Attendance)
- [Content & Library](Content-and-Library)
- [Forms & Assessments](Forms-and-Assessments)
- [Payments & Coupons](Payments-and-Coupons)
- [Messaging & Notifications](Messaging-and-Notifications)
- [Admission & Partner Collaboration](Admission-and-Partner-Collaboration)
- [Arena (Live Quiz)](Arena-Live-Quiz)
- [Calendar](Calendar)
- [Profile & Support](Profile-and-Support)
- [Reporting & Analytics](Reporting-and-Analytics)
- [System Administration (admin-only)](System-Administration)

## App structure at a glance

**User App:** Home/Dashboard, Sessions, Library, Profile, Scan, Notifications, Contact Support

**Admin Console:** Partners, Events (9 tabs), Calendar, Forms, Library, Coupons, System

## Scope notes

- The **System → Testing** module was intentionally left unexplored.
- The in-progress **"Journey" tier-progression system** (feature flags: `arena_live`, `auto_provisioning`, `journey_dashboard`, `open_signup`, `progression_enforce`, `progression_shadow`) is under active development and mostly excluded here — see [Roadmap](Roadmap-and-In-Progress-Features).

---


## Contributing to this Wiki

- Keep facts and assumptions clearly separated — label unverified details as **"Unconfirmed — please verify."**
- Match existing page structure (heading levels, table formats) when adding new pages.
- Add new pages to `_Sidebar.md` under the correct section so they don't become orphaned.
- Note the environment/version you tested against, if behavior might differ between dev and production.
- Keep one page per feature area — don't split a single feature across multiple pages unless it's genuinely large.