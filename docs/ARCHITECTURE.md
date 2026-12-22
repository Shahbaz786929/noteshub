# NotesHub – System Architecture

Based on SRS v1.0 (PGCP-AC-008).

## 1. Overview
NotesHub is a three-tier client–server web application:

| Tier | Technology | Responsibility |
|------|-----------|----------------|
| Presentation | React + Material UI | Pages, forms, validation messages, calling REST APIs |
| Application | Spring Boot | Business rules, authentication, authorization, file handling, REST APIs |
| Data | MySQL + private file storage | Relational data and metadata in MySQL; file contents in private storage |

![Architecture](architecture.png)

## 2. Backend layers
| Layer | Package | Responsibility |
|-------|---------|----------------|
| Security | `security`, `config` | JWT filter reads `Authorization: Bearer <token>`, validates signature, expiry and user status, sets role |
| Controller | `controller` | Receives HTTP requests, validates DTOs (`@Valid`), returns responses. No business logic |
| Service | `service` | Business rules: ownership checks, moderation state changes, rating averages, download recording |
| Repository | `repository` | Database access through Spring Data JPA (parameterized queries only) |
| Entity / DTO | `entity`, `dto` | JPA entities map to tables; DTOs are what the API sends and receives. Entities are never returned directly |
| File storage | `storage` | `FileStorageService` interface; `LocalFileStorageService` saves files outside the web root. Can be swapped for S3 later |
| Errors | `exception` | `GlobalExceptionHandler` returns one consistent error format |

```
backend/src/main/java/com/noteshub/
├── config/        SecurityConfig, CorsConfig, OpenApiConfig
├── security/      JwtService, JwtAuthFilter, CustomUserDetailsService
├── controller/    AuthController, UserController, NoteController, ReviewController,
│                  BookmarkController, ReportController, ReferenceDataController, AdminController
├── service/       one service per controller area
├── repository/    Spring Data JPA repositories
├── entity/        User, College, Department, Subject, Note, Tag, Review, Bookmark,
│                  Report, ModerationAction, Download, RefreshToken
├── dto/           request/ and response/ objects
├── storage/       FileStorageService, LocalFileStorageService
└── exception/     GlobalExceptionHandler, custom exceptions
```

## 3. Frontend structure
```
frontend/src/
├── api/          axiosClient.js (base URL, token, 401 handling) + one file per area
├── context/      AuthContext (logged-in user, role, login/logout)
├── routes/       ProtectedRoute, RoleRoute (STUDENT / FACULTY / ADMIN)
├── components/   Navbar, NoteCard, FilterBar, RatingStars, ReviewList, FileUpload ...
├── pages/
│   ├── auth/      Login, Register
│   ├── notes/     NotesListing, NoteDetails, UploadNote, MyUploads
│   ├── user/      Profile, Bookmarks, DownloadHistory
│   └── admin/     AdminDashboard, PendingNotes, Reports, FacultyVerification, Users, ReferenceData
└── utils/        constants, formatters
```
Hiding a button on the frontend is not security. The backend checks every permission.

## 4. Request flow
Example: a student searches for notes.

1. The student types a keyword and picks filters on **NotesListing**.
2. Axios sends `GET /api/notes?q=normalization&departmentId=2&semester=5&page=0&size=12&sort=createdAt,desc` with the JWT.
3. **JwtAuthFilter** validates the token. If it is missing, invalid or expired, the API returns `401`.
4. **NoteController** validates the parameters (allowed sort fields only) and calls `NoteService.search(...)`.
5. **NoteService** adds the rule `status = APPROVED` and builds the filters.
6. **NoteRepository** runs the query on MySQL.
7. The API returns a page of `NoteSummaryDto` plus pagination metadata. React renders the cards.

## 5. Key workflows

### 5.1 Registration and login (FR-01, FR-02)
- Register: `POST /api/auth/register` → validate fields → reject duplicate email → BCrypt hash → save. Role is STUDENT or FACULTY only; an ADMIN can never be created publicly. Faculty start with `faculty_verified = false`.
- Login: `POST /api/auth/login` → check password → return a short-lived **access token** (JWT). A refresh token is optional (hashed in `refresh_tokens`, revocable on logout).

### 5.2 Upload (FR-04)
1. The user fills in title, description, subject, department, semester, academic year, college, tags and the file.
2. React sends **multipart/form-data** to `POST /api/notes`.
3. The backend checks: logged in · Faculty must be verified · file size limit · file type allowlist (PDF, DOCX, PPTX) checked by **file content**, not just the extension.
4. `FileStorageService` saves the file under a random `storage_key` in private storage.
5. A note row is saved with `status = PENDING`.

### 5.3 Moderation (FR-11)
![Note lifecycle](note-lifecycle.png)

Every admin decision is saved in `moderation_actions` (admin, decision, remarks, time).

### 5.4 Download (FR-07, FR-13)
`GET /api/notes/{id}/download` → user must be logged in · note must be APPROVED · file path comes only from the stored `storage_key`, never from the client → stream the file → save a row in `downloads` → `download_count + 1`. A missing file returns a controlled error and is logged.

### 5.5 Reviews, bookmarks, reports (FR-08, FR-09, FR-10)
- Review: rating 1–5 plus an optional comment. One review per user per note (unique key). Average recalculated on create, update and delete.
- Bookmark: unique `(user_id, note_id)`.
- Report: reason (INCORRECT, DUPLICATE, COPYRIGHT, SPAM, INAPPROPRIATE) + description → status OPEN → an admin resolves or dismisses it.

## 6. Database
![ER diagram](er-diagram.png)

Key rules:
- `reviews` UNIQUE(note_id, user_id) · `bookmarks` UNIQUE(user_id, note_id)
- Indexes on `notes(status)`, `notes(subject_id)`, `notes(department_id)`, `notes(semester)`, `notes(created_at)`
- Foreign keys on every relationship; related writes run inside `@Transactional`

## 7. Security checklist (SRS 6.3)
- BCrypt passwords · signed JWT with expiry · role + ownership checked on the server
- Files outside the public web root, served only through authorized endpoints
- No passwords, secrets or tokens in logs or API responses
- Input validation on every DTO; repository/ORM queries only (no string-built SQL)
- Secrets (DB password, JWT secret) come from environment variables and are never committed

## 8. Error format
```json
{ "success": false, "error": "VALIDATION_FAILED", "message": "title: must not be blank", "timestamp": "2027-01-10T10:15:30" }
```
