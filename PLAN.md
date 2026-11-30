# Product development plan

Each round completes one feature or repair. Future items are planned, not implemented claims.

## Current round

global-lesson-search

## Roadmap

### lesson-search-filter — Add lesson search/filter in phase lesson list

Status: done

Acceptance:
- Filter input in lesson list filters by title and ID
- Real-time filtering as user types
- No results message when filter matches nothing
- Active lesson highlighted in list
- Frontend builds and lints without errors

Implementation: `frontend/src/App.jsx`, `frontend/src/App.css`

Tests: `Manual verification: filter works, build passes, lint passes`

### continue-implementation — Continue implementation and resolve known failures

Status: done

Acceptance:
- Run checks, fix failures, and implement the next planned feature

Tests: `Verified: filter logic correct, lint passes, backend API serves data with corrections`

### global-lesson-search — Global lesson search across all phases

Status: done

Acceptance:
- GET /api/search?q= returns matching lessons across all phases by title and ID
- Empty query returns zero results
- Frontend global search box queries the endpoint and lists matches
- Selecting a global result navigates to its phase and lesson
- Frontend lint and build pass

Implementation: `backend/main.py`, `frontend/src/App.jsx`, `frontend/src/App.css`

Tests: `Smoke: TestClient /api/search?q=llava returns 2; empty q returns 0; frontend lint+build pass`

