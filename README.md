# ScholarFlex

ScholarFlex is a full-stack intern assessment, learning management, and
internship lifecycle platform built with React 19, Express 5, Prisma ORM, and
MySQL. It unifies candidate intake, domain-based MCQ testing, curated YouTube
playlist learning, fine-grained video telemetry, session time tracking, NOC
document review, weekly mentor evaluations, and cohort analytics behind a
role-based access model.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Personas & Capabilities](#personas--capabilities)
- [Tech Stack](#tech-stack)
- [Repository Layout](#repository-layout)
- [Local Development Setup](#local-development-setup)
- [Operations & Deployment](#operations--deployment)
- [Troubleshooting & Further Docs](#troubleshooting--further-docs)

## Architecture Overview

```text
+-----------------------+    HTTPS / REST     +-----------------------+
|  React 19 + Vite SPA  | <-----------------> |  Express 5 API Server |
| (Tailwind, Recharts,  |  Bearer + Refresh   |  (Cluster + 5m Cron)  |
|  Axios 401 Retry)     |  Open Token Header  +-----------+-----------+
+-----------+-----------+                                 |
            |                                             | Prisma ORM
            v                                             v
+-----------------------+                     +-----------------------+
|  Firebase Analytics   |                     |  MySQL 8.0 / Aiven    |
+-----------------------+                     |  (SSL CA + Pooling)   |
                                              +-----------+-----------+
                                                          |
                                              +-----------+-----------+
                                              | SMTP (OTP) &          |
                                              | YouTube Data API v3   |
                                              +-----------------------+
```

The backend runs either as a single Node.js process (`development` or Docker)
or in Node cluster mode (`NODE_ENV=production` with `ENABLE_CLUSTER` enabled).
In cluster mode, only worker `1` executes the 5-minute `autoFinishStaleSessions`
time-tracking cron job to prevent duplicate sweeps across workers.

## Personas & Capabilities

| Role | Access Scope & Key Capabilities |
| :--- | :--- |
| `SUPER_ADMIN` | Full platform control: admin CRUD, system settings toggle |
| | (e.g. candidate registration), dashboard KPIs, question paper |
| | authoring, intern/candidate CRUD, marks/scores, retests, NOC |
| | approval, feedback review, evaluations, projects, analytics. |
| `ADMIN` | Operational management without test score visibility: domain |
| | and institute management, student/open-student/Firebase |
| | analytics, timer logs, project assignments, evaluations. |
| `STUDENT` | Selected/enrolled intern portal: OTP login, onboarding profile, |
| | adaptive domain assessments, playlist video player with watch |
| | tracking, live session timer with attendance checks, NOC PDF |
| | upload, project view, and internship feedback submission. |
| `OPEN_STUDENT` | Passwordless light registration (name, email, phone) with a |
| | 30-day session token. Full playlist browsing and video watch |
| | tracking; intern-only tabs remain locked until conversion. |
| Public User | Self-service candidate registration (`/register`) when enabled |
| | by `SystemSetting`, plus landing entry points. |

When an admin creates or uploads an intern whose email matches an existing
`OpenStudent`, `openStudentConversionService` transfers incomplete video
progress into `VideoProgress`, links `convertedToInternId`, and invalidates the
open session tokens.

## Tech Stack

- **Frontend**: React 19, Vite 7, React Router 7, Tailwind CSS v4, Axios,
  React Hook Form, Zod 4, Recharts 3, Framer Motion, Lottie React, Lucide
  Icons, XLSX, Firebase Analytics.
- **Backend**: Node.js 18+, Express 5, Prisma ORM 6, `express-validator`,
  `jsonwebtoken`, `bcryptjs`, `cookie-parser`, `cors`, `multer`, `archiver`,
  `nodemailer`, `csv-parse`, `xlsx`.
- **Database**: MySQL 8.0 via Prisma (with legacy PostgreSQL SQL reference
  scripts in `database/`).
- **Infrastructure**: Docker, Docker Compose, Nginx (frontend static stage),
  PM2 (`backend/ecosystem.config.js`), Vercel SPA rewrites.

## Repository Layout

```text
Scholarflex/
├── backend/
│   ├── config/             # Prisma pooling, Aiven CA cert, Nodemailer
│   ├── controllers/        # Route handlers (auth, tests, video, admin)
│   ├── middleware/         # JWT auth, open-session, SQLi/XSS, logs
│   ├── models/             # Data access helpers (User, Student, etc.)
│   ├── prisma/             # schema.prisma and SQL migrations
│   ├── routes/             # Express routers mounted under /api/*
│   ├── scripts/            # DB setup, seeding, key fixes, sheet import
│   ├── services/           # OTP service & open-student conversion
│   ├── utils/              # Academic year, batch, internship status
│   ├── Dockerfile
│   ├── docker-entrypoint.sh
│   ├── ecosystem.config.js # PM2 cluster config
│   └── server.js           # Express app, middleware, cluster, cron
├── database/               # MySQL/PostgreSQL reference SQL schemas
├── docs/                   # Deep-dive docs (AUTH_REFRESH_TOKEN.md)
├── frontend/
│   ├── public/             # Static assets & service worker (sw.js)
│   ├── src/
│   │   ├── analytics/      # Firebase page and user trackers
│   │   ├── components/     # Dashboard, interns, tests, video UI
│   │   ├── config/         # Route paths (paths.js) & routes.jsx
│   │   ├── contexts/       # SidebarContext & StudentLayoutContext
│   │   ├── hooks/          # useAuth hook
│   │   ├── pages/          # Admin, student, login, public, error
│   │   ├── services/api.js # Axios client & refresh-on-401 retry
│   │   └── utils/          # Auth storage, timer storage, templates
│   ├── Dockerfile          # Multi-stage Vite build -> Nginx Alpine
│   └── vercel.json         # SPA fallback rewrite rule
├── papersets/              # 8 ready-to-import domain JSON papers
├── docker-compose.yml      # MySQL 8.0 + backend orchestration
├── MIGRATION_INSTRUCTIONS.md
└── SECURITY_UPGRADE_SUMMARY.md
```

## Local Development Setup

### Option A: Manual Node + MySQL Setup

Prerequisites: Node.js 18+, npm, MySQL 8.0+.

1. **Install dependencies**:

```bash
cd backend && npm install
cd ../frontend && npm install
```

2. **Configure environment files**: Create `.env` (or `backend/.env`) and
   `frontend/.env` with your database, JWT, SMTP, and API URL configuration.

3. **Generate Prisma client, sync schema, and seed roles/statuses**:

```bash
cd backend
npm run prisma:generate
npm run prisma:migrate:deploy   # or: npm run prisma:db:push
npm run db:seed
npm run db:check
```

4. **Start backend and frontend in separate terminals**:

```bash
# Terminal 1 (API on :5000)
cd backend && npm run dev

# Terminal 2 (Vite SPA on :5173)
cd frontend && npm run dev
```

Verify API health at `GET http://localhost:5000/health`.

### Option B: Docker Compose (DB + Backend)

Ensure a root `.env` defines `DB_ROOT_PASSWORD`, `DB_PASSWORD`, `JWT_SECRET`,
`REFRESH_SECRET`, and SMTP credentials:

```bash
docker compose up --build -d
```

`backend/docker-entrypoint.sh` waits on optional `DB_HOST`/`DB_PORT`, runs
`npx prisma db push`, regenerates the Prisma client, and starts Express on
port `5000`. Run the frontend locally (`cd frontend && npm run dev`) or build
its Nginx container via `frontend/Dockerfile`.

## Operations & Deployment

### Useful Backend Scripts

- `npm run start:cluster`: Run Express across all CPU cores locally.
- `npm run start:pm2:prod`: Launch PM2 cluster (`backend/ecosystem.config.js`).
- `npm run db:recalculate-scores`: Recompute stored test attempt totals.
- `npm run db:fix-keys`: Repair foreign key constraints when migrating data.
- `backend/kill-port.ps1` / `kill-port.bat`: Free port `5000` on Windows.
- `backend/scripts/import-students-from-google-sheets.js`: Batch student import.

### Production Deployment Notes

- **Backend**: Configure `NODE_ENV=production` and `FRONTEND_URL` with exact
  HTTPS origin(s) so cross-domain refresh cookies (`sameSite=none; secure`)
  are accepted by browsers.
- **Frontend**: `frontend/vercel.json` rewrites all paths to `/index.html` for
  client-side React Router navigation. Set `VITE_API_BASE_URL` in build env.

## Troubleshooting & Further Docs

- **Cross-domain 401 refresh loops**: Verify `NODE_ENV=production`, exact
  `FRONTEND_URL` match, and distinct `JWT_SECRET` / `REFRESH_SECRET` values.
  See [AUTH_REFRESH_TOKEN.md](docs/AUTH_REFRESH_TOKEN.md).
- **Schema drift or open-student tables**: See
  [MIGRATION_INSTRUCTIONS.md](MIGRATION_INSTRUCTIONS.md) and
  `backend/scripts/fix-migration-drift.md`.
- **SQL injection & security middleware details**: See
  [SECURITY_UPGRADE_SUMMARY.md](SECURITY_UPGRADE_SUMMARY.md).
- **Service-specific docs**: See [backend/README.md](backend/README.md),
  [frontend/README.md](frontend/README.md), and
  [database/README.md](database/README.md).
