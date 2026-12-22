# Contributing to NotesHub

Every team member follows these rules so that nobody's work gets overwritten.

## Branches
| Branch | Purpose | Who pushes |
|--------|---------|-----------|
| `main` | Stable, demo-ready code | Only the leader, at sprint end (via Pull Request) |
| `develop` | All finished features are merged here | Through Pull Requests only |
| `feature/FR-xx-short-name` | One branch per task | The task owner |
| `fix/short-name` | Bug fixes | Anyone |

Examples: `feature/FR-02-login-jwt`, `feature/FR-06-search-filters`, `fix/upload-size-error`

**Never commit directly to `main` or `develop`.**

## Daily steps in GitHub Desktop
1. **Current branch → `develop`** → click **Fetch origin**, then **Pull origin**
2. **Branch → New branch** → name it `feature/FR-xx-...` → base it on **develop**
3. Write code. Commit small pieces with clear messages
4. **Push origin** (the first time it says **Publish branch**)
5. **Branch → Create Pull Request** → on GitHub set **base: develop** ← compare: your branch
6. Add one teammate as a reviewer. Fix their comments, then they **merge**
7. After the merge: switch to `develop`, **Pull origin**, delete your old branch

Before starting work each day, update your branch with the latest `develop`:
first **Fetch origin**, then **Branch → Merge into current branch… → choose `origin/develop` → Merge**.

## Commit messages
```
feat: add login API with JWT
fix: reject files larger than 20 MB
docs: update API list for reviews
refactor: move file checks into FileStorageService
test: add Postman tests for bookmarks
chore: add MySQL config
```

## Pull Request rules
- One feature per PR. Keep it small
- Title format: `FR-04: Upload note API`
- Link the issue in the description: `Closes #12`
- At least **1 approval** before merging
- The code must run locally before you ask for a review

## Never commit
- `.env`, passwords, the JWT secret, database credentials
- `node_modules/`, `target/`, `dist/`, uploaded files (`uploads/`)
- IDE folders (`.idea/`, `.vscode/`)

These are already in `.gitignore`. Use `.env.example` files to show which variables are needed.

## Conflicts
If GitHub Desktop shows a **merge conflict**:
1. Open the file in VS Code or IntelliJ
2. Keep the correct lines between the `<<<<<<<` and `>>>>>>>` markers, and delete the markers
3. Commit → push
4. If unsure, ask the owner of that file before deleting their code
