# AppForge — AI-Powered Full-Stack Mobile & Web Application Builder

AppForge is an end-to-end AI application development environment following the core workflow:
**Describe -> Generate -> Customize -> Connect -> Test -> Export -> Publish**.

## Architecture

- **Frontend (`frontend/`)**: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Zustand, Monaco Editor, and React Flow.
- **Backend (`backend/`)**: FastAPI, SQLAlchemy (async), Pydantic, PyJWT, Bcrypt, Fernet encryption, Pillow, and QRCode.
- **Generated Apps**: Validated Expo Router + React Native + TypeScript codebases (`app/_layout.tsx`, `app/(tabs)/*`, `components/AppWidgets.tsx`, `theme/tokens.ts`, `services/backend.ts`, `backend/schema.sql`).
- **Database**: 18+ relational tables with organization tenant isolation (`users`, `organizations`, `organization_members`, `subscriptions`, `projects`, `project_versions`, `application_screens`, `application_components`, `design_themes`, `ai_generation_jobs`, `ai_generation_history`, `project_assets`, `backend_integrations`, `database_configurations`, `github_connections`, `deployments`, `build_jobs`, `usage_records`, `audit_logs`).

## Running Locally

### 1. Start the FastAPI Backend

```powershell
cd backend
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

API docs are available at `http://localhost:8000/docs`.

### 2. Start the Next.js Frontend

```powershell
cd frontend
npm run dev
```

Open `http://localhost:3000` in your browser.

## Environment Configuration

See [docs/environment.md](docs/environment.md) and `backend/.env.example` for optional external providers:
- **AI Providers**: `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` (falls back transparently to the built-in `local-spec-compiler` when unset).
- **CloudHike / ImageKit / GitHub / Google SSO / Expo EAS**: Each displays an honest disconnected state until configured via `.env` or encrypted in-app settings.

## Running Tests

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest -v
```
"# my-app" 
