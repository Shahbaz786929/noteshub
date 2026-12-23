# NotesHub – Collaborative Notes Sharing Platform for Colleges

**Project Code:** PGCP-AC-008 · **Course:** PGCP-AC, CDAC Bengaluru · **Mentor:** Mr Jaisurya

NotesHub is a web platform where college students and faculty upload, browse, search, download, rate, review, bookmark and report academic notes. Administrators moderate content, verify faculty accounts and manage reference data.

📄 **Requirements:** [Software Requirements Specification (SRS) v1.0](docs/NotesHub_SRS_v1.0.pdf)

## Tech Stack
| Layer | Technology |
|-------|------------|
| Frontend | React, JavaScript, Material UI, React Router, Axios |
| Backend | Java, Spring Boot, Spring MVC, Spring Security, JWT, Spring Data JPA, RESTful APIs |
| Database | MySQL |
| File storage | Private server storage (outside web root), served through authorized APIs |
| Tools | Git, GitHub, Postman, IntelliJ IDEA / VS Code |

## User Roles
| Role | Can do |
|------|--------|
| Student | Browse, search, download approved notes · upload notes (moderated) · rate, review, bookmark, report · view own uploads and download history |
| Faculty | Everything a student can · upload lecture notes once verified by an admin |
| Admin | Approve / reject / remove notes · process reports · verify faculty · manage users, colleges, departments, subjects · view statistics |

## Architecture
![Architecture](docs/architecture.png)

Full details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Database Design
![ER Diagram](docs/er-diagram.png)

## Note Moderation Lifecycle
![Note lifecycle](docs/note-lifecycle.png)

## Repository Structure
```
noteshub/
├── backend/      Spring Boot REST API
├── frontend/     React + Material UI client
├── docs/         SRS, architecture, diagrams, API list, sprint plan
├── CONTRIBUTING.md   Git rules every member follows
└── README.md
```

## Team
| Member | Role | Main ownership |
|--------|------|----------------|
| Mohd Hashir | Group Leader · Backend | Auth, JWT, users & profile, admin & moderation APIs (FR-01, 02, 03, 11) |
| Sami Hussain | Backend | Notes upload/update/delete, private file storage, download & history (FR-04, 07, 13) |
| Mohammad Shahbaz | Backend Lead | Reference data, browse/search/filter, reviews, bookmarks, reports (FR-05, 06, 08, 09, 10, 12) |
| Mohammad Aateef Khan | Frontend Lead | Layout, auth pages, notes listing/search, note details (reviews, bookmark, report) |
| Md Abutalha | Frontend · QA | Upload & My Uploads, profile, bookmarks, download history, admin dashboard, Postman tests |

## Project Status
- [x] SRS v1.0 prepared
- [x] Architecture, ER diagram and team workflow
- [ ] Sprint 1 – Setup, authentication, reference data
- [ ] Sprint 2 – Notes upload, browse, search, download
- [ ] Sprint 3 – Reviews, bookmarks, reports, admin moderation
- [ ] Sprint 4 – Statistics, testing, documentation, demo

## How We Work
- Development plan and sprint tasks: [docs/WORKFLOW.md](docs/WORKFLOW.md)
- Git rules (branches, commits, pull requests): [CONTRIBUTING.md](CONTRIBUTING.md)
- API list: [docs/api-endpoints.md](docs/api-endpoints.md)
