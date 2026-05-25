# PathForge

Local-first career assistant: job tracking, resume matching, and interview prep.

## Prerequisites

- [Conda](https://docs.conda.io/) (Miniconda or Anaconda)
- Node.js 20+ (for frontend, Phase 1+)

## Backend (conda)

Create and activate the environment once:

```bash
cd backend
conda env create -f environment.yml
conda activate pathforge
```

Update dependencies after `environment.yml` changes:

```bash
conda env update -f environment.yml --prune
```

Run the API from the `backend` directory:

```bash
conda activate pathforge
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Or use the helper script from the repo root:

```bash
chmod +x scripts/dev-backend.sh
./scripts/dev-backend.sh
```

- API: http://127.0.0.1:8000
- Docs: http://127.0.0.1:8000/docs
- Health: http://127.0.0.1:8000/api/health

SQLite database file: `backend/storage/pathforge.db`

## Phase 1 status

- [x] FastAPI + SQLite + applications CRUD API
- [ ] React frontend + layout + applications UI

See `brain/brain.md` for the full system design and roadmap.
