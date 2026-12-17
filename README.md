# Pharmacy Management System

A hospital pharmacy management system, built feature by feature with
[Spec Kit](docs/speckit-guide.md). The project rules are in
[.specify/memory/constitution.md](.specify/memory/constitution.md), and feature specs go in
[specs/](specs).

The code is at a clean starting point: both apps boot, the backend answers a health check and
verifies Supabase sign-in tokens, and the frontend shows the API and sign-in status.

The application is split into two Git submodules:

| Folder | What it is | Stack |
| --- | --- | --- |
| [PMS-backend](PMS-backend) | REST API | Python 3.12, FastAPI, psycopg 3, Alembic |
| [PMS-frontend](PMS-frontend) | Web app | React 19, TypeScript, Vite, MUI, Ant Design |

Both use a [Supabase](https://supabase.com) project: PostgreSQL for data, and Supabase Auth for
sign-in.

## Prerequisites

- Git
- Python 3.12
- Node.js 20.19+ or 22.12+ (required by Vite 8) and npm
- A Supabase project. From its dashboard you need:
  - the project URL and the anon (public) key (Project Settings → API)
  - the Postgres connection string, "Session pooler" URI (Connect → Session pooler)

Docker is optional; it can run the backend instead of a local Python environment.

## 1. Get the code

```bash
git clone --recurse-submodules https://github.com/Jeevanantham-Poongodi/Pharmacy-Management-System.git
cd Pharmacy-Management-System
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

## 2. Backend

```bash
cd PMS-backend
python -m venv venv
```

Activate the virtual environment:

```bash
# Windows (PowerShell)
venv\Scripts\Activate.ps1
# macOS / Linux
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements-dev.txt
```

Copy `.env.example` to `.env` and fill it in:

| Variable | Value |
| --- | --- |
| `SUPABASE_URL` | Supabase project URL, e.g. `https://<project-ref>.supabase.co` |
| `DATABASE_URL` | Postgres "Session pooler" connection string |
| `SUPABASE_JWT_MODE` | `jwks` (default for new projects) or `secret` |
| `SUPABASE_JWT_SECRET` | Only when `SUPABASE_JWT_MODE=secret` |
| `CORS_ORIGINS` | `http://localhost:5173` |

There are no migrations yet. When a feature adds tables, apply them with `alembic upgrade head`.

Start the API:

```bash
uvicorn main:app --reload
```

The API runs on http://localhost:8000. Check http://localhost:8000/api/v1/health, and see the
interactive API docs at http://localhost:8000/docs.

### Backend with Docker (alternative)

With `.env` filled in as above, from `PMS-backend`:

```bash
docker compose up --build
```

Run migrations from a local Python environment as described above.

## 3. Frontend

In a second terminal:

```bash
cd PMS-frontend
npm install
```

Copy `.env.example` to `.env.local` and fill it in:

| Variable | Value |
| --- | --- |
| `VITE_API_BASE_URL` | `http://localhost:8000` |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon (public) key. Never the service-role key |

Everything in this file is built into the JavaScript the browser downloads, so put only public
values in it.

Start the development server:

```bash
npm run dev
```

Open http://localhost:5173. It shows the API and database status. Keep port 5173: the backend
only accepts requests from the origins in `CORS_ORIGINS`.

## Running tests

```bash
# Backend (from PMS-backend, virtual environment active)
pytest
ruff check . && ruff format --check .

# Frontend (from PMS-frontend)
npm test
npm run lint
```

## Troubleshooting

| Problem | Likely cause |
| --- | --- |
| `PMS-backend` or `PMS-frontend` is empty | Submodules not fetched: run `git submodule update --init --recursive` |
| Frontend says "Cannot reach the server" | Backend not running, or another program is already using port 8000 (check with `netstat -ano \| findstr :8000`) |
| Health shows `database not_configured` | `DATABASE_URL` is empty in `PMS-backend/.env`; restart the backend after setting it |
| Browser shows CORS errors | Frontend not on `http://localhost:5173`, or that origin is missing from `CORS_ORIGINS` |
| Signed-in API calls return 401 | Wrong `SUPABASE_JWT_MODE`, or `SUPABASE_URL` points at a different project |
| `alembic` cannot connect | Use the "Session pooler" connection string, and check the database password |
| `alembic` says "Can't locate revision" | The database still records an old PMS migration; see "Starting from an empty database" below |
| Activation script blocked in PowerShell | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once |

## Starting from an empty database

A Supabase database used by an earlier version of this project still has its tables and an
`alembic_version` row pointing to a migration that no longer exists. Before the first new
migration, either use a new Supabase project, or drop the old tables and the `alembic_version`
table in the existing one.

## More documentation

- [docs/speckit-guide.md](docs/speckit-guide.md): how to build features with Spec Kit
- [PMS-backend/README.md](PMS-backend/README.md): setup, migrations, code layout
- [PMS-frontend/README.md](PMS-frontend/README.md): setup, scripts, code layout
- [docs/decisions.md](docs/decisions.md): project decisions
- [docs/flows/Hospital_Pharmacy_System_Flow_v2.pdf](docs/flows/Hospital_Pharmacy_System_Flow_v2.pdf): business-process reference
- [specs](specs): feature specifications, plans and tasks
