# vector-hub-144 — Ryan Vo

Current version: `1.10.0`.

AI Engineering documentation platform with lesson corrections from upstream issue #585.

> Work in progress. This checkpoint may be incomplete or fail tests. See PLAN.md and STATUS.md before use.

Maintainer: Ryan Vo <ryandtvo@gmail.com>

## Quick Start

### Backend (FastAPI)

```bash
cd backend
python3 -m venv venv
venv/bin/pip install -r requirements.txt
venv/bin/python main.py
# Serves at http://localhost:8000
# API docs at http://localhost:8000/docs
```

### Frontend (Vite + React)

```bash
cd frontend
npm install
npm run dev
# Serves at http://localhost:5173
```

## API Endpoints

- `GET /api/health` — Health check
- `GET /api/phases` — List all 20 phases with lesson counts
- `GET /api/phases/{num}` — Get phase with lessons
- `GET /api/lessons/{id}` — Get lesson with corrections
- `GET /api/search?q=` — Search lessons across all phases by title and ID

## Features Implemented

- **Phase 12 (Multimodal AI)** lessons with corrections applied from upstream factual errors
- Inline correction display: toggle between original (strikethrough) + corrected, or clean corrected version
- Corrections panel showing field-level diffs with explanatory notes
- Phase sidebar navigation with lesson lists
- Lesson search/filter in phase lesson list (filters by title and ID, real-time, no-results message, active highlight)
- Global lesson search across all phases with navigation to results
## Data Source

Lesson corrections based on [rohitg00/ai-engineering-from-scratch#585](https://github.com/rohitg00/ai-engineering-from-scratch/issues/585) — factual/self-contradiction errors in English docs across phases 00–19.

