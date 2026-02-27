

# PharmaIntel

PharmaIntel is a full-stack reference implementation for pharmaceutical search, AI-assisted medical chat, and report generation. It combines a React frontend, an Express REST API (`node-api`), and a small AI microservice (`ai-services`) that hosts prompt templates and LLM integration logic.

Purpose: help product teams prototype an AI-enabled pharma assistant with searchable drug data, user profiles, reporting, and admin tooling.

----

**Quick links**
- API entry: [backend/node-api/src/server.js](backend/node-api/src/server.js)
- AI service entry: [backend/ai-services/src/server.js](backend/ai-services/src/server.js)
- Frontend entry: [frontend/src/main.jsx](frontend/src/main.jsx)
- Seed data: [backend/node-api/src/utils/seedDrugs.js](backend/node-api/src/utils/seedDrugs.js)

----

## Architecture Overview

- Frontend: React SPA (Vite) providing UI for landing, auth, dashboard, medical assistant, drug search/profile, reports, and admin.
- API: `backend/node-api` — Express server exposing REST endpoints for auth, profiles, drugs, reports, AI proxies, and admin operations.
- AI Services: `backend/ai-services` — small service that centralizes prompt templates and LLM calls; the API may proxy requests to it.
- Data store: MongoDB (configured in `backend/node-api/src/config/db.js`) and optional Redis for caching.

Communication flow (dev): frontend -> node-api -> ai-services (optional) and node-api -> MongoDB

----

## Folder Structure (important files)

- backend/
  - ai-services/
    - package.json — service scripts and dependencies
    - src/server.js — AI service HTTP entry
    - src/prompts/ — prompt templates used by AI features
  - node-api/
    - package.json — API scripts and dependencies
    - src/server.js — main Express app ([link above](backend/node-api/src/server.js))
    - src/config/env.js — environment variable mapping ([link](backend/node-api/src/config/env.js))
    - src/config/db.js — MongoDB connector ([link](backend/node-api/src/config/db.js))
    - src/controllers/ — route handlers (auth, ai, drug, report, profile, admin)
    - src/models/ — data models (e.g., `Drug.js`, `User.js`)
    - src/routes/ — Express route registration
    - src/utils/seedDrugs.js — example seed script ([link](backend/node-api/src/utils/seedDrugs.js))
- frontend/
  - package.json — scripts for `dev`, `build`, `preview`
  - src/
    - main.jsx — React entry ([link](frontend/src/main.jsx))
    - App.jsx — top-level routes and providers
    - components/ — UI components (chatbot, common layout, etc.)
    - services/ — client-side API wrappers (`api.js`, `ai.service.js`)
    - i18n/ & locales — translations (`en`, `fr`, `hi`, `te`)

----

## Tech Stack

- Backend API: Node.js, Express, Mongoose (MongoDB), Redis (optional), JWT auth, Winston/morgan-style logging.
- AI: small Express service with prompt templates; pluggable to any LLM provider via HTTP/SDK.
- Frontend: React (Vite), React Router, i18next for localization.
- Tooling: npm, nodemon (dev), Vite for frontend dev-server.

----

## Environment Variables

Key variables used by the API (see `backend/node-api/src/config/env.js`):

- `PORT` — API server port (default 5000)
- `MONGO_URI` — MongoDB connection string
- `JWT_SECRET` — JWT signing secret
- `AI_SERVICE_URL` — URL for the AI microservice (if used)
- `AI_API_KEY` — optional LLM provider key for direct calls

Hint: keep secrets out of source control and create a `.env` or use a secrets manager in production.

----

## Setup & Run (development)

Prerequisites: Node.js (14+), npm, MongoDB (local or cloud). Redis is optional.

1) Start the API

```powershell
cd backend/node-api
npm install
npm run dev
```

The API's `package.json` exposes `start` (node src/server.js) and `dev` (nodemon src/server.js).

2) Start the AI microservice (optional if API proxies directly)

```powershell
cd backend/ai-services
npm install
npm run dev
```

3) Start the frontend

```powershell
cd frontend
npm install
npm run dev
```

The frontend uses Vite (`dev`, `build`, `preview` scripts in `frontend/package.json`).

4) (Optional) Seed sample drugs

```powershell
cd backend/node-api
node src/utils/seedDrugs.js
```

----

## API Endpoints (high-level)

- `/api/auth/*` — authentication (login/register)
- `/api/profile/*` — user profile management
- `/api/drugs/*` — search and drug details
- `/api/reports/*` — generate and fetch reports
- `/api/ai/*` — AI-related endpoints (proxies or server-side prompts)
- `/api/admin/*` — admin utilities

Check `backend/node-api/src/routes` for exact route definitions.

----

## Security, Privacy & Operational Notes

- Protect `JWT_SECRET`, DB credentials, and LLM API keys using environment variables and secrets management.
- Implement rate-limiting on AI endpoints (a dependency like `express-rate-limit` is already included in `node-api/package.json`).
- Validate and sanitize user inputs to prevent injection attacks and malformed prompts.
- Consider caching LLM responses for repeated queries to reduce cost and latency (Redis is included as a dependency).

----

## Advantages

- Modular separation between AI logic and application API — easier to swap LLM providers or scale AI components independently.
- Internationalization is pre-baked in the frontend.
- Example seed data and models help bootstrapping local development.

## Limitations & Recommendations

- No Docker or CI configuration in the repo — add `Dockerfile` and `docker-compose.yml` for reproducible local stacks.
- Tests are not present — add unit and integration tests for API controllers and critical frontend components.
- Production readiness: add health checks, structured logging, monitoring, and secure secret storage before deployment.

----

## Contributing

- Follow standard GitHub flow: create a branch, open a PR, and include tests for non-trivial changes.
- Keep secrets out of commits. Add a `.env.example` describing required variables.

----

If you'd like, I can now:

- add a `.env.example` file with the variables above,
- scaffold `Dockerfile` and a `docker-compose.yml` to run MongoDB, API, AI service, and frontend locally, or
- generate a CI workflow and basic test scaffolding for the API.

Tell me which of the three you want next and I'll implement it.

----

## Polished Project README (Expanded)

Below is an expanded, professional, and comprehensive README suitable for product handoff, internal docs, and onboarding.

### Executive summary

PharmaIntel is an extensible prototype designed to demonstrate how AI can augment pharmaceutical workflows: searchable drug data, clinician/patient-facing conversational assistant, automated report generation, and admin/analytics tooling. It is structured to be easily extended, tested, and containerized for staging or production deployment.

### Project goals

- Provide a single-codebase example of integrating LLM-driven capabilities with existing CRUD APIs and searchable clinical data.
- Offer a modular architecture so AI logic, business logic, and UI can each scale independently.
- Support localization, role-based features, and an extensible prompt library for iterative AI improvements.

### Detailed architecture

1. Frontend (React + Vite)
   - Responsibilities: client UX, routing, authentication flows, i18n, and client-side calls to the API.
   - Key files: `frontend/src/main.jsx`, `frontend/src/App.jsx`, components under `frontend/src/components/` and services in `frontend/src/services/`.

2. API (Express - `node-api`)
   - Responsibilities: authentication, business rules, data persistence (MongoDB), caching (Redis optional), and AI endpoint proxies.
   - Key files: `backend/node-api/src/server.js`, controllers under `backend/node-api/src/controllers/`, models under `backend/node-api/src/models/`, routing under `backend/node-api/src/routes/`.
   - Middleware: request logging, JSON parsing, CORS, rate-limiting (see dependency `express-rate-limit`).

3. AI Services (`ai-services`)
   - Responsibilities: centralize prompt templates and any provider-specific code (the service can call external LLMs or be used as an internal prompt proxy).
   - Key files: `backend/ai-services/src/server.js`, prompt templates under `backend/ai-services/src/prompts/`.

4. Data & cache
   - Primary: MongoDB (configured in `backend/node-api/src/config/db.js`).
   - Optional cache: Redis (dependencies included).

5. Dev / Ops patterns
   - Local dev: run each component independently (Vite for frontend, nodemon for API and AI service).
   - Production: containerize each component, use an orchestrator (k8s or docker-compose for simple stacks), and use managed MongoDB + secrets.

### Component responsibilities and extension points

- Frontend: `services/api.js` and `services/ai.service.js` are the client-side integration points. Hook new endpoints or change base URLs here.
- API: controllers use models from `src/models` — add new models for new domain data, or add services under `src/services` for complex business logic.
- AI: all prompt text and templates live under `ai-services/src/prompts` — store versioned prompts and experiment with contextual instructions.

### Data model overview (summary)

- `Drug` (example fields): `genericName`, `brandNames`, `drugClass`, `indications`, `dosageForms`, `strengths`, `sideEffects`, `pregnancy`, `schedule`, `highRisk`, `keywords`.
- `User` (typical fields): `name`, `email`, `passwordHash`, `roles`, `profile`.
- `Report`: stores AI-generated content and metadata (author, createdAt, inputPrompt, modelUsed, status).

### API Examples

Example: search drugs (client-side uses `frontend/src/services/api.js`)

curl example:

```bash
curl -X GET 'http://localhost:5000/api/drugs?q=paracetamol' -H 'Accept: application/json'
```

Example: request AI report generation (API may proxy to `AI_SERVICE_URL`)

```bash
curl -X POST 'http://localhost:5000/api/reports' \
  -H 'Content-Type: application/json' \
  -d '{"title":"Drug interaction check","notes":"Patient on warfarin and paracetamol"}'
```

### Deployment (recommended minimal Docker setup)

Below is a minimal `docker-compose.yml` blueprint (add to repo as needed). It runs MongoDB, the API, the AI service, and the frontend reverse-proxied or served separately. Use secrets or environment injection for production credentials.

```yaml
version: '3.8'
services:
  mongo:
    image: mongo:6
    restart: unless-stopped
    volumes:
      - mongo-data:/data/db

  api:
    build: ./backend/node-api
    environment:
      - MONGO_URI=mongodb://mongo:27017/pharmadb
      - JWT_SECRET=changeme
      - AI_SERVICE_URL=http://ai:5010
    depends_on:
      - mongo

  ai:
    build: ./backend/ai-services
    environment:
      - PORT=5010

  frontend:
    build: ./frontend
    environment:
      - VITE_API_BASE_URL=http://localhost:5000
    ports:
      - '3000:3000'

volumes:
  mongo-data:
```

This is a template — adjust build contexts, ports, and env vars for your environment.

### Testing & quality

Recommendations:
- Add unit tests for controllers using Jest or Mocha + Supertest.
- Add E2E tests for critical user flows (login, search, report generation) with Playwright or Cypress.
- Run linting (`frontend` already has `eslint` config and scripts) during CI.

### Observability & production readiness

- Add structured logging and a log aggregator (e.g., Winston + ELK/Datadog).
- Add health endpoints and readiness checks for each service.
- Add request tracing (e.g., OpenTelemetry) for cross-service LLM calls.

### Security considerations

- Never commit secrets. Use `.env` locally and a secrets store in production.
- Rate-limit AI and public endpoints. The repo already contains `express-rate-limit` as a dependency.
- Sanitize user-provided input that becomes part of prompts — defend against prompt injection.

### Limitations (expanded)

- No test suite included — add automated tests before production rollout.
- LLM provider integration and cost control are left to operator configuration; plan rate limits and caching.
- No multi-tenant or RBAC enforcement beyond basic roles — extend `User` and middleware for fine-grained access control.

### Onboarding checklist for new developers

1. Install Node.js and npm.
2. Create a `.env` in `backend/node-api` with `MONGO_URI`, `JWT_SECRET`, `AI_SERVICE_URL` (and in `ai-services` set provider keys). See `backend/node-api/src/config/env.js`.
3. Start MongoDB or use a managed instance.
4. Run `npm install` in `backend/node-api`, `backend/ai-services`, and `frontend`.
5. Run `npm run dev` for each service.

### Contributing

- Use feature branches and open PRs.
- Include tests for any logic change and update docs when adding endpoints or prompt changes.

----

If you want, I can implement one of these now:

- create a `.env.example` and add a short developer onboarding script,
- scaffold `Dockerfile` + `docker-compose.yml` files and add a README section on running with Docker,
- or add CI (GitHub Actions) + a basic Jest + Supertest scaffold for the API with one smoke test.

Reply with which option you prefer and I'll implement it.

