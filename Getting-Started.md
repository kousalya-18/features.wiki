# Getting Started

> **This page is a placeholder.** The source documents (feature doc + testing sheet) cover *what the app does*, not *how to set it up locally*. Fill in the sections below — ask a senior dev or check the repo's README/`.env.example` if you're not sure.

## Prerequisites

- [ ] Runtime/language version (e.g. Node.js version, Python version)
- [ ] Database (looks like PostgreSQL — `pg_restore` is referenced for backups)
- [ ] Redis (currently **Not Configured** in the sandbox environment — confirm if required for local dev)
- [ ] Any required accounts/API keys (SMS provider — sandbox mode is used; payment gateway; Google Drive/YouTube if Library links need testing)

## Local setup

```bash
git clone <repo-url>
cd <repo-folder>
# install dependencies
# copy .env.example to .env and fill in values
# run database migrations
# start the dev server
```
*(Replace with your project's actual commands.)*

## Required environment variables (known so far)

| Variable | Purpose |
|---|---|
| `BACKUP_ENCRYPTION_KEY` | Required for automated nightly database backups (AES-256 at rest). Not set in the sandbox environment documented, so backups are currently inactive there. |

Add the rest of the app's required env vars here as you find them (DB connection string, SMS provider keys, payment gateway keys, etc.).

## Running tests

*(Fill in once you know the test runner — e.g. `npm test`, `pytest`.)*

## Feature flags (disabled by default)

The following flags gate the in-progress "Journey" tier-progression system and are OFF by default in the sandbox: `arena_live`, `auto_provisioning`, `journey_dashboard`, `open_signup`, `progression_enforce`, `progression_shadow`. See [Roadmap](Roadmap-and-In-Progress-Features) for what they control.
