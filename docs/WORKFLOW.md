# NotesHub – Development Workflow and Sprint Plan

Course ends **7 Feb 2027**. Plan: 4 sprints from 23 Dec 2026. Adjust the dates if the mentor gives a different submission date.

## 1. How we work (every sprint)
1. **Sprint planning (day 1, 30 min):** pick tasks from the board, assign owners.
2. **Stand-up (15 min, Mon/Wed/Fri):** what I did · what I'll do next · what's blocking me.
3. **Mid-sprint integration:** merge to `develop`, run frontend and backend together.
4. **Sprint end:** demo to the team (and the mentor if possible), the leader merges `develop` → `main`, quick retro.

Tasks live on the **GitHub Projects** board: Backlog → To Do → In Progress → In Review → Done. Every task is a GitHub **Issue** named with its FR number, e.g. `FR-04: Upload note API`.

## 2. Ownership
| Member | Backend / Frontend | SRS requirements |
|--------|--------------------|------------------|
| Mohd Hashir (Leader) | Backend | FR-01 Registration · FR-02 Login/JWT · FR-03 Profile · FR-11 Admin & moderation APIs · repo, merges, reviews |
| Sami Hussain | Backend | FR-04 Upload/update/delete · private file storage · FR-07 Download · FR-13 Download history & stats |
| Md Abutalha | Backend | FR-12 Reference data · FR-05 Browse · FR-06 Search/filter/sort/paging · FR-08 Reviews · FR-09 Bookmarks · FR-10 Reports |
| Mohammad Shahbaz | Frontend lead | Project setup, layout, routing, AuthContext · Login/Register · Notes listing & filters · Note details (reviews, bookmark, report) |
| Mohammad Aateef Khan | Frontend + QA | Upload & My Uploads · Profile, Bookmarks, Download history · Admin dashboard (pending notes, reports, faculty verification, users, reference data) · Postman collection & test evidence |

**API contract first:** before coding a feature, the backend owner writes the request/response JSON in `docs/api-endpoints.md`. The frontend owner can then build against mock data in parallel.

## 3. Sprint plan

### Sprint 1 — 23 Dec to 5 Jan: Setup, auth, reference data
| Task | Owner |
|------|-------|
| Spring Boot project, MySQL config, base packages, error handler | Hashir |
| React + MUI project, routing, layout, AuthContext, Axios client | Shahbaz |
| Database schema for all tables (from ER diagram) | Hashir + Abutalha |
| FR-01 Register API (no public admin, faculty unverified) | Hashir |
| FR-02 Login API, JWT filter, role security | Hashir |
| FR-12 Colleges/departments/subjects APIs + seed data | Abutalha |
| FileStorageService (local private folder) + validation | Sami |
| Login & Register pages (connected to APIs) | Shahbaz |
| Profile page UI, Postman collection started | Aateef |

### Sprint 2 — 6 Jan to 19 Jan: Notes core
| Task | Owner |
|------|-------|
| FR-04 Upload (multipart) / update / delete own notes | Sami |
| FR-07 Download + FR-13 download records | Sami |
| FR-05 Browse + FR-06 search, filters, sort, pagination | Abutalha |
| FR-03 Profile APIs (view/update, change password, my uploads) | Hashir |
| Notes listing page with filters and pagination | Shahbaz |
| Note details page + download button | Shahbaz |
| Upload note page + My Uploads page | Aateef |

### Sprint 3 — 20 Jan to 31 Jan: Feedback and moderation
| Task | Owner |
|------|-------|
| FR-08 Reviews (one per user, average rating) | Abutalha |
| FR-09 Bookmarks | Abutalha |
| FR-10 Reports | Abutalha |
| FR-11 Admin: approve/reject/remove, moderation log, faculty verification, user management | Hashir |
| FR-13 Admin statistics API | Sami |
| Reviews, bookmark and report UI on Note details | Shahbaz |
| Bookmarks & Download history pages | Aateef |
| Admin dashboard: pending notes, reports, faculty verification, users | Aateef |

### Sprint 4 — 1 Feb to 7 Feb: Hardening and delivery
| Task | Owner |
|------|-------|
| Acceptance criteria testing (SRS section 8) with evidence | Aateef + all |
| Bug fixing, responsive UI pass | Shahbaz + Aateef |
| Security pass: ownership checks, file checks, no secrets in logs | Hashir + Sami |
| REST API documentation (Swagger / docs) | Abutalha |
| User guide, setup & deployment guide, backup/restore note | Hashir + Sami |
| Final demo, report and slides | All |

## 4. Definition of Done
A task is **Done** only when:
- The code is merged into `develop` through a reviewed Pull Request
- It works end to end in the browser (or in Postman for API-only work)
- The API is listed in `docs/api-endpoints.md`
- No passwords, keys or `.env` files are committed
- The Issue is moved to **Done** on the board

## 5. Git workflow (summary)
![Git workflow](git-workflow.png)

Full rules: [CONTRIBUTING.md](../CONTRIBUTING.md)
