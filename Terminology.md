# Terminology

The application uses different terms for the same underlying entities depending on context (admin UI vs. Activity Log / backend). This mapping avoids confusion in future documentation or development discussions.

| Admin UI Term | Activity Log / Backend Term | Definition |
|---|---|---|
| Partner | Institution / "parent session" | The top-level umbrella organization (e.g. a college or a business) |
| Unit | — (not a session) | A structural/organizational entity nested under a Partner, defined by a Type (College, School, Department, Batch, or Section) and a name — e.g. a specific department or batch |
| Event | Event | A scheduled activity under a Partner; may or may not have a Unit attached |
| Candidate | Person | An end user / event participant, referred to as "User" on the candidate-facing side |
