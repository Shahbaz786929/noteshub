# NotesHub – REST API Endpoints (from SRS v1.0)

Base URL: `/api` · JSON by default · upload = `multipart/form-data` · download = file stream
Auth: `Authorization: Bearer <access token>` on every endpoint except Public ones.

| FR | Method | Endpoint | Access | Purpose | Owner | Status |
|----|--------|----------|--------|---------|-------|--------|
| FR-01 | POST | `/auth/register` | Public | Register student/faculty | Hashir | ⏳ |
| FR-02 | POST | `/auth/login` | Public | Login, returns JWT | Hashir | ⏳ |
| FR-02 | POST | `/auth/refresh` | Public (refresh token) | New access token (optional) | Hashir | ⏳ |
| FR-02 | POST | `/auth/logout` | Logged in | Logout / revoke refresh token | Hashir | ⏳ |
| FR-03 | GET / PUT | `/users/me` | Logged in | View / update own profile | Hashir | ⏳ |
| FR-03 | PUT | `/users/me/password` | Logged in | Change password | Hashir | ⏳ |
| FR-03 | GET | `/users/me/notes` | Logged in | My uploads (all statuses) | Sami | ⏳ |
| FR-12 | GET | `/colleges`, `/departments`, `/subjects?departmentId=&semester=` | Public | Dropdown / filter data | Abutalha | ⏳ |
| FR-04 | POST | `/notes` | Student, verified Faculty | Upload note | Sami | ⏳ |
| FR-04 | PUT | `/notes/{id}` | Owner | Update own note | Sami | ⏳ |
| FR-04 | DELETE | `/notes/{id}` | Owner / Admin | Delete own note | Sami | ⏳ |
| FR-05/06 | GET | `/notes?q=&collegeId=&departmentId=&subjectId=&semester=&academicYear=&tag=&page=&size=&sort=` | Logged in | Browse + search + filter + paging | Abutalha | ⏳ |
| FR-05 | GET | `/notes/{id}` | Logged in | Note details | Abutalha | ⏳ |
| FR-07 | GET | `/notes/{id}/download` | Logged in | Download approved note | Sami | ⏳ |
| FR-13 | GET | `/users/me/downloads` | Logged in | My download history | Sami | ⏳ |
| FR-08 | GET | `/notes/{id}/reviews` | Logged in | List reviews | Abutalha | ⏳ |
| FR-08 | POST / PUT / DELETE | `/notes/{id}/reviews/me` | Logged in | Create / update / delete my review | Abutalha | ⏳ |
| FR-09 | POST / DELETE | `/notes/{id}/bookmark` | Logged in | Add / remove bookmark | Abutalha | ⏳ |
| FR-09 | GET | `/users/me/bookmarks` | Logged in | My bookmarks | Abutalha | ⏳ |
| FR-10 | POST | `/notes/{id}/reports` | Logged in | Report a note | Abutalha | ⏳ |
| FR-11 | GET | `/admin/notes?status=PENDING` | Admin | Moderation queue | Hashir | ⏳ |
| FR-11 | POST | `/admin/notes/{id}/approve` · `/reject` · `/remove` | Admin | Moderation decision (with remarks) | Hashir | ⏳ |
| FR-11 | GET | `/admin/reports?status=OPEN` | Admin | Reports list | Hashir | ⏳ |
| FR-11 | POST | `/admin/reports/{id}/resolve` · `/dismiss` | Admin | Process report | Hashir | ⏳ |
| FR-11 | GET / PUT | `/admin/users`, `/admin/users/{id}/status` | Admin | Manage users (block/unblock) | Hashir | ⏳ |
| FR-11 | POST | `/admin/users/{id}/verify-faculty` | Admin | Verify faculty | Hashir | ⏳ |
| FR-12 | POST / PUT / DELETE | `/admin/colleges`, `/admin/departments`, `/admin/subjects` | Admin | Manage reference data | Abutalha | ⏳ |
| FR-13 | GET | `/admin/stats` | Admin | Platform statistics | Sami | ⏳ |

Update **Status** to ✅ when the endpoint is merged into `develop`.

## Response formats
```json
// success
{ "success": true, "data": { }, "message": "Note uploaded" }

// paged list
{ "content": [ ], "page": 0, "size": 12, "totalElements": 87, "totalPages": 8 }

// error
{ "success": false, "error": "VALIDATION_FAILED", "message": "rating: must be between 1 and 5", "timestamp": "..." }
```

## HTTP status codes
`200` OK · `201` Created · `400` Validation error · `401` Missing/invalid/expired token · `403` Not allowed (role/ownership) · `404` Not found · `409` Duplicate (email, review, bookmark) · `413` File too large · `415` File type not allowed
