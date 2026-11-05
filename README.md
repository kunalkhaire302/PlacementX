# PlacementX

**Campus Placement Automation Platform**

*Digitizing the campus placement lifecycle, from student profiles to offer letters.*

Built as a capstone project for **NMIMS University**. Forked from [YashChaudhari999/PlacementX](https://github.com/YashChaudhari999/PlacementX).

![Status](https://img.shields.io/badge/status-single--college%20pilot-orange?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-20+-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)

**Live web app:** [placementx-ten.vercel.app](https://placementx-ten.vercel.app)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [User Roles](#user-roles)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Workflows](#workflows)
- [Data Model](#data-model)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Scripts](#scripts)
- [API Overview](#api-overview)
- [Business Rules](#business-rules)
- [Deployment](#deployment)
- [Project Status](#project-status)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

---

## Overview

Campus placements at NMIMS were run on spreadsheets, email threads and WhatsApp groups. **PlacementX** replaces that with one platform for the **Training & Placement Office (TPO)**, **students**, **coordinators** and **recruiters**, on web and mobile.

| Audience | What they do in PlacementX |
|----------|----------------------------|
| **Students** | Build profiles, discover eligible drives, apply, and track every application |
| **Placement cell (admin)** | Run drives, verify students, import data, and watch live analytics |
| **Coordinators** | Manage students and verifications within their own department |
| **Recruiters (HR)** | Submit drive details through a secure link, with no account needed |

### Placement lifecycle at a glance

```mermaid
flowchart LR
    A["Import<br/>students"] --> B["Profile<br/>& verify"]
    B --> C["Create<br/>drive"]
    C --> D["Eligibility<br/>check"]
    D --> E["Apply"]
    E --> F["Selection<br/>rounds"]
    F --> G["Offer<br/>letters"]
    G --> H["Analytics<br/>& reports"]
```

> **Status:** Single-college production pilot. According to the project maintainers, the web app is deployed on Vercel and the API on Render. The mobile source is complete and bundle-verified, but APK and device QA are pending. See [Project Status](#project-status) and [Known Limitations](#known-limitations).

> **Note on AI/ML:** Earlier versions included AI/ML features (success prediction, placement forecasting, resume parsing, embeddings, AI admin analytics) and a Python `ml-service`. These were **removed** to simplify the architecture. See [`ML_REMOVAL_REPORT.md`](ML_REMOVAL_REPORT.md).

---

## Features

| Area | Highlights |
|------|------------|
| **Student portal** | Unified login, multi-step profile, semester-wise marks, separate 10th/12th/Degree PDF uploads, drive discovery, application tracking, interview calendar, 13-panel settings |
| **Placement cell** | Drive wizard, eligibility engine, Excel/CSV bulk import, account provisioning, profile verification, update-request review, calendar, notification broadcasts |
| **Analytics & reports** | Placement overview, department breakdown, year-over-year comparison, package analysis, company stats, application funnel, exportable Excel reports |
| **HR portal** | Token-based wizard, auto-saved drafts, approve / reject / request-changes workflow, public recruiter event view |
| **Notifications** | In-app, Firebase push (FCM), Socket.io real-time, BullMQ queue, templates, scheduling |
| **Security** | Database-owned roles, 15-minute JWTs, OTP password reset (HMAC, timing-safe), rate limiting, private report storage |
| **Experience** | Light/dark theme, compact mode, responsive layouts, global loader, reduced-motion support |
| **Operations** | `/health` and `/health/ready` probes, graceful shutdown, CI with Prisma generation |

<details>
<summary><strong>Student settings: all 13 panels</strong></summary>

| Panel | Panel | Panel |
|-------|-------|-------|
| Account | Profile Preferences | Notifications |
| Security | Application Preferences | Calendar |
| Regional | Connected Devices | Privacy |
| Appearance | Danger Zone | Help & Support |

</details>

---

## User Roles

| Role | Authentication | Access scope |
|------|----------------|--------------|
| **STUDENT** | Firebase credential → API JWT | `/student/*` |
| **SUPER_ADMIN** | Firebase credential → API JWT | `/admin/*` (institution-wide) |
| **COORDINATOR** | Firebase credential → API JWT | Limited `/admin/*` (own department) |
| **HR / Recruiter** | Invitation token (no account) | `/hr-drive/:token` |
| **Guest** | None | `/login` and public pages |

```mermaid
flowchart TD
    U(["Request arrives"]) --> G{"Has valid<br/>JWT or token?"}
    G -- "No" --> PUB["Public pages<br/>/login, /about, /faq ..."]
    G -- "HR invitation token" --> HRP["HR portal<br/>/hr-drive/:token"]
    G -- "JWT" --> R{"Role reloaded<br/>from PostgreSQL"}
    R -- "STUDENT" --> S["/student/*"]
    R -- "SUPER_ADMIN" --> A["/admin/*<br/>full access"]
    R -- "COORDINATOR" --> C["/admin/students/*<br/>department-scoped"]
```

<details>
<summary><strong>Permission matrix</strong></summary>

| Capability | Student | Coordinator | Super Admin | HR |
|------------|:-------:|:-----------:|:-----------:|:--:|
| Own profile and applications | Yes | No | No | No |
| Apply to drives | Yes | No | No | No |
| Manage students (own department) | No | Yes | Yes | No |
| Verify profiles / update requests | No | Yes | Yes | No |
| Drive administration | No | No | Yes | No |
| Bulk import and provisioning | No | No | Yes | No |
| Analytics and reports | No | No | Yes | No |
| Broadcasts and calendar | No | No | Yes | No |
| Coordinator management and settings | No | No | Yes | No |
| Submit drive details via link | No | No | No | Yes |

</details>

---

## Tech Stack

| Layer | Location | Technologies |
|-------|----------|--------------|
| **Web** | `apps/web` | React 18, TypeScript, Vite, Tailwind CSS v4, shadcn/ui, Zustand, TanStack Query, React Router v7, React Hook Form + Zod, Recharts, FullCalendar, Framer Motion, Socket.io Client, Firebase SDK |
| **Mobile** | `apps/mobile` | React Native (Expo 54), TypeScript, React Navigation, Zustand, TanStack Query, expo-notifications, expo-secure-store, Socket.io Client, Firebase SDK |
| **API** | `apps/api` | Node.js ≥ 20, Express, TypeScript, Prisma, PostgreSQL, Firebase Admin, JWT, BullMQ + Redis, Socket.io, Zod, ExcelJS, Nodemailer (SMTP / Brevo), Supabase Storage |
| **Infrastructure** | n/a | Vercel, Render (Singapore), Supabase, Firebase, Brevo, GitHub Actions, Docker Compose (local PostgreSQL) |

---

## Architecture

### System architecture

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        Web["React Web App<br/>Vite · port 5173"]
        Mobile["React Native App<br/>Expo"]
        HR["HR Portal<br/>token-based"]
    end

    subgraph Backend["Backend · Express API · port 5000"]
        MW["Middleware<br/>JWT auth · authorize · rate limit"]
        CTRL["Controllers"]
        SVC["Services<br/>eligibility · notifications · email · reports"]
        SIO["Socket.io"]
        BQ["BullMQ workers"]
    end

    subgraph Data["Data and external services"]
        PG[("PostgreSQL<br/>Supabase")]
        FB["Firebase<br/>Auth · Storage · FCM"]
        RD[("Redis<br/>Valkey 8")]
        SB["Supabase Storage<br/>private reports bucket"]
        SMTP["Brevo email"]
    end

    Web -->|"REST + WebSocket"| MW
    Mobile -->|"REST + WebSocket"| MW
    HR -->|"REST"| MW
    MW --> CTRL --> SVC
    SVC --> PG
    SVC --> FB
    SVC --> SB
    SVC --> SMTP
    SVC --> BQ
    BQ --- RD
    BQ -->|"push"| FB
    SIO -.->|"live events"| Web
    SIO -.->|"live events"| Mobile
```

The API follows a layered pattern:

```text
Routes → Middleware (Auth + Authorization) → Controllers → Services → Prisma → PostgreSQL
```

### Authentication

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant W as Web / Mobile
    participant FB as Firebase Auth
    participant A as API
    participant DB as PostgreSQL

    U->>W: Email + password
    W->>FB: Sign in
    FB-->>W: Firebase ID token
    W->>A: POST /api/auth/firebase-login
    A->>FB: Verify ID token
    A->>DB: Load user and database-owned role
    Note over A: Browser-supplied roles are ignored
    A->>A: Issue short-lived JWT (15 min)
    A-->>W: token + user
    W->>W: Persist in Zustand store

    loop Every protected request
        W->>A: Authorization: Bearer token
        A->>A: Verify JWT
        A->>DB: Reload role and coordinator department
        A->>A: Enforce role and department scope
        A-->>W: Protected resource
    end
```

Login **fails closed**. If verification fails, there is no offline or client-selected role fallback. Accounts in `DEMO_EMAIL_ALLOWLIST` may sign in without Firebase email verification **in development only**. According to `.env.example`, production always ignores this exception.

### Notification pipeline

```mermaid
flowchart LR
    EVT["Event<br/>drive published · status change · broadcast"] --> NS["Notification service"]
    NS --> DBN[("Notification table")]
    NS --> Q{"Redis<br/>available?"}
    Q -- "Yes" --> BQ["BullMQ queue"]
    Q -- "No" --> FALL["Graceful fallback<br/>direct processing"]
    BQ --> W["Worker<br/>retries on failure"]
    FALL --> W
    W --> PUSH["FCM push"]
    W --> EMAIL["Email"]
    NS --> SOCK["Socket.io<br/>real-time delivery"]
    SOCK --> CLIENT["Web and mobile clients"]
    PUSH --> CLIENT
```

---

## Workflows

### Student onboarding

```mermaid
flowchart TD
    A["Admin imports Excel / CSV"] --> B["ImportedStudent records created"]
    B --> C["Admin triggers provisioning"]
    C --> D["User + StudentProfile accounts created"]
    D --> E["Student receives credentials"]
    E --> F["First login"]
    F --> G["Forced password change<br/>mustChangePassword = true"]
    G --> H["Student completes multi-step profile"]
    H --> I["Submit for verification"]
    I --> J{"Admin review"}
    J -- "Verified" --> K["Profile locked"]
    J -- "Rejected" --> H
    K --> L["Changes need an update request"]
    L --> M{"Admin approves?"}
    M -- "Yes" --> H
    M -- "No" --> K
```

### Profile status

```mermaid
stateDiagram-v2
    [*] --> NOT_COMPLETED
    NOT_COMPLETED --> PENDING_VERIFICATION: Student submits
    PENDING_VERIFICATION --> VERIFIED: Admin approves
    PENDING_VERIFICATION --> REJECTED: Admin rejects
    REJECTED --> PENDING_VERIFICATION: Student resubmits
    VERIFIED --> [*]
    note right of VERIFIED
        Locked. Edits require a
        ProfileUpdateRequest
    end note
```

### Placement drive lifecycle

Drives can be created directly by the admin (**Method A**) or collaboratively with HR (**Method B**).

```mermaid
stateDiagram-v2
    [*] --> WAITING_FOR_HR: Method B (admin sends HR link)
    [*] --> DRAFT: Method A (admin creates directly)
    WAITING_FOR_HR --> DRAFT: HR submits wizard
    DRAFT --> UNDER_REVIEW: Submitted for review
    UNDER_REVIEW --> DRAFT: Changes requested
    UNDER_REVIEW --> ACTIVE: Approved and published
    ACTIVE --> CLOSED: Applications closed
    CLOSED --> COMPLETED: Rounds and offers done
    COMPLETED --> [*]
```

### HR collaboration

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin
    participant API as API
    actor HR as HR / Recruiter
    participant S as Students

    Admin->>API: POST /hr/generate (drive, HR email)
    API-->>Admin: Secure invitation link (expiring)
    Admin->>HR: Sends link by email
    HR->>API: POST /hr/validate (token)
    API-->>HR: Workspace unlocked
    loop While filling the wizard
        HR->>API: PUT /hr/draft (auto-save)
    end
    HR->>API: POST /hr/submit
    API-->>Admin: Drive moves to review
    alt Approved
        Admin->>API: POST /admin/drives/:id/approve
        API-->>S: Drive ACTIVE, notification sent
    else Changes requested
        Admin->>API: POST /admin/drives/:id/request-changes
        API-->>HR: Link reopened for edits
    else Rejected
        Admin->>API: POST /admin/drives/:id/reject
    end
```

HR links carry an `expiresAt` timestamp, and expiry is enforced in **every** drive state, even after publication.

### Student application

```mermaid
flowchart TD
    S["Student clicks Apply"] --> E{"Eligibility engine"}
    E -- "Fails" --> X["Blocked with reason codes<br/>CGPA · backlogs · branch · gap ..."]
    E -- "Passes" --> T["Begin SERIALIZABLE transaction"]
    T --> D1{"Already applied?"}
    D1 -- "Yes" --> X2["Rejected: duplicate"]
    D1 -- "No" --> D2{"Drive capacity<br/>available?"}
    D2 -- "No" --> X3["Rejected: drive full"]
    D2 -- "Yes" --> D3{"Under global<br/>application limit?"}
    D3 -- "No" --> X4["Rejected: limit reached"]
    D3 -- "Yes" --> D4{"Live offer<br/>limit OK?"}
    D4 -- "No" --> X5["Rejected: offer limit"]
    D4 -- "Yes" --> OK["Commit application<br/>with eligibility snapshot"]
```

### Application status

```mermaid
stateDiagram-v2
    [*] --> APPLIED
    APPLIED --> SHORTLISTED
    APPLIED --> REJECTED
    SHORTLISTED --> INTERVIEWED
    SHORTLISTED --> REJECTED
    INTERVIEWED --> OFFERED
    INTERVIEWED --> REJECTED
    OFFERED --> [*]
    REJECTED --> [*]
```

### OTP password reset

Flow: `POST /auth/password-reset/request` → `POST /auth/password-reset/verify` (returns a single-use reset grant) → `POST /auth/password-reset/confirm` (updates the database password and the Firebase Auth password).

| Safeguard | Value |
|-----------|-------|
| OTP lifetime | 5 minutes |
| Reset grant lifetime | 10 minutes, single use |
| Resend cooldown | 60 seconds |
| Max failed attempts | 5 per challenge |
| Storage | HMAC-SHA-256 hash keyed with `PASSWORD_RESET_SECRET` |
| Comparison | Constant-time |

---

## Data Model

Schema source of truth: [`apps/api/prisma/schema.prisma`](https://github.com/kunalkhaire302/PlacementX/blob/main/apps/api/prisma/schema.prisma)

### Core entities

```mermaid
erDiagram
    USER ||--o| STUDENT_PROFILE : has
    USER ||--o| ADMIN_PROFILE : has
    USER ||--o| COORDINATOR_PROFILE : has
    USER ||--o{ DEVICE_TOKEN : registers
    USER ||--o{ NOTIFICATION : receives
    USER ||--o| NOTIFICATION_PREFERENCE : configures
    USER ||--o{ PASSWORD_RESET_CHALLENGE : requests

    COMPANY ||--o{ PLACEMENT_DRIVE : hosts
    PLACEMENT_DRIVE ||--o{ DRIVE_APPLICATION : receives
    PLACEMENT_DRIVE ||--o{ SELECTION_ROUND : contains
    PLACEMENT_DRIVE ||--o{ HR_INVITATION_LINK : issues
    PLACEMENT_DRIVE ||--o{ DRIVE_AUDIT_LOG : records

    STUDENT_PROFILE ||--o{ DRIVE_APPLICATION : submits
    STUDENT_PROFILE ||--o{ PROFILE_UPDATE_REQUEST : requests
    STUDENT_PROFILE ||--o{ PROFILE_AUDIT_LOG : tracked_by
    STUDENT_PROFILE ||--o{ STUDENT_DOCUMENT : uploads
    STUDENT_PROFILE ||--o| STUDENT_PREFERENCE : sets

    DRIVE_APPLICATION ||--o| OFFER_LETTER : yields
    DRIVE_APPLICATION ||--o{ APPLICATION_ROUND_RESULT : scored_in
    SELECTION_ROUND ||--o{ APPLICATION_ROUND_RESULT : produces
```

`DriveApplication` has a unique constraint on `(driveId, studentId)`, so a student can apply to a drive only once.

<details>
<summary><strong>Full entity catalogue</strong></summary>

| Group | Entities |
|-------|----------|
| **Accounts** | `User`, `AdminProfile`, `CoordinatorProfile`, `StudentProfile`, `AccountActivationToken`, `PasswordResetChallenge` |
| **Drives** | `Company`, `PlacementDrive`, `SelectionRound`, `DriveApplication`, `ApplicationRoundResult`, `OfferLetter`, `DriveAuditLog`, `HrInvitationLink` |
| **Policy & eligibility** | `PlacementPolicyVersion`, `EligibilityEvaluation`, `AttendanceExceptionReview` |
| **Student data** | `ImportedStudent`, `StudentDocument`, `StudentPreference`, `ProfileUpdateRequest`, `ProfileAuditLog` |
| **Notifications** | `Notification`, `NotificationCampaign`, `NotificationTemplate`, `NotificationPreference`, `DeviceToken` |
| **Reports** | `ReportTemplate`, `ReportExportHistory`, `ScheduledReport` |
| **Configuration** | `SystemSetting`, `SettingAuditLog`, `AcademicYear`, `Semester`, `CustomCalendarEvent` |

</details>

Additional database documentation: [`database_architecture.md`](database_architecture.md), [`database_scheme.md`](database_scheme.md), [`excel_schema.json`](excel_schema.json).

---

## Repository Structure

```text
PlacementX/
├── .github/workflows/        CI workflows
├── apps/
│   ├── api/                  Express + Prisma backend
│   │   ├── prisma/           schema.prisma + migrations
│   │   └── src/              config, controllers, middlewares, routes, services, socket, utils
│   ├── web/                  React (Vite) web app
│   │   └── src/features/     admin, auth, hr-portal, notifications, public, student
│   └── mobile/               React Native (Expo) app
├── packages/                 Shared workspace packages (types, ui, utils, validation, firebase, config, ...)
├── Student_data/             Excel files for student import
├── docs/                     Audits, deployment notes, mobile docs
├── scripts/                  Utility scripts (e.g. security-audit.mjs)
├── supabase/                 Supabase configuration
├── All Prompts/              Prompt files
├── docker-compose.yml        Local PostgreSQL
├── .env.example              Environment template
├── database.rules.json       Firebase database rules
├── storage.rules             Firebase storage rules
├── run.bat / run.sh          Convenience launchers (Windows / Unix)
├── ARCHITECTURE.md           System architecture notes
├── CAPSTONE_DELIVERABLES.md  Capstone deliverables
├── ML_REMOVAL_REPORT.md      Report on the removed AI/ML features
├── project_context.md        Project context and change log
├── SECURITY.md               Security policy
└── package.json              npm workspaces root
```

<details>
<summary><strong>Files to modify with care</strong></summary>

| File | Why |
|------|-----|
| `apps/api/prisma/schema.prisma` | Database source of truth; changes need a migration |
| `apps/web/src/routes/index.tsx` | Central routing; route changes require guard updates |
| `apps/web/src/stores/authStore.ts` | Auth state used by every protected route |
| `apps/api/src/middlewares/auth.middleware.ts` | JWT verification; changes affect all protected endpoints |
| `packages/types/` | Shared by web and mobile |

</details>

---

## Getting Started

### Prerequisites

| Requirement | Notes |
|-------------|-------|
| Node.js ≥ 20, npm ≥ 10 | Required |
| Firebase project | Auth, Storage and FCM enabled |
| Supabase project | Or a local PostgreSQL instance |
| Docker | Optional, for local PostgreSQL |
| Redis | Optional locally (`REDIS_REQUIRED=false` by default), required for production queues |

### Installation and run

```bash
# 1. Clone and install
git clone https://github.com/kunalkhaire302/PlacementX.git
cd PlacementX
npm install

# 2. Configure environment (fill in Firebase, Supabase, JWT and password-reset secrets)
cp .env.example .env.local

# 3. Database
docker-compose up -d            # Option A: local PostgreSQL
                                # Option B: set DATABASE_URL / DIRECT_URL for Supabase
cd apps/api
npx prisma db push              # disposable dev databases only
npm run db:seed                 # seeds an admin and a test student
cd ../..

# 4. Run API (port 5000) + Web (port 5173)
npm run dev
```

Run apps individually:

```bash
npm run dev --workspace=@placementx/api
npm run dev --workspace=@placementx/web

# Mobile (Expo)
cd apps/mobile && npm start
```

- On Windows, use `run.bat`. On Unix, use `run.sh`.
- Seed credentials are defined in the seed script (`apps/api/src/seed.ts`) and are for **local development only**. Never use them in production.
- For persistent or deployed databases, use committed migrations (`npm run db:migrate:deploy`) instead of `db push`.

---

## Environment Variables

Copy `.env.example` to `.env.local` (gitignored). **Never commit real secrets.**

| Group | Variables |
|-------|-----------|
| **Database** | `DATABASE_URL`, `DIRECT_URL` |
| **Supabase** | `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_STORAGE_BUCKET` (template: `student-documents`), `SUPABASE_REPORTS_BUCKET` (template: `generated-reports`) |
| **Firebase (client)** | `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_DATABASE_URL`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`, `VITE_FIREBASE_MEASUREMENT_ID` |
| **Firebase (server)** | `FIREBASE_WEB_API_KEY`, `FIREBASE_DATABASE_URL`, optional `FIREBASE_SERVICE_ACCOUNT_PATH` / `FIREBASE_SERVICE_ACCOUNT_KEY` (workload identity or application-default credentials preferred in production) |
| **Auth** | `JWT_SECRET`, `JWT_ACCESS_EXPIRES_IN` (`15m`), `JWT_ISSUER` (`placementx-api`), `JWT_AUDIENCE` (`placementx-clients`), `PASSWORD_RESET_SECRET` (at least 32 random characters) |
| **Email** | `BREVO_API_KEY` (Brevo HTTPS API preferred), SMTP fallback: `SMTP_HOST`, `SMTP_PORT` (`587`), `SMTP_USER`, `SMTP_PASSWORD`; plus `EMAIL_FROM`, `EMAIL_FROM_NAME`, `EMAIL_LOGO_URL` |
| **Queues** | `REDIS_URL`, `REDIS_REQUIRED` (`false`), optional `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |
| **Local Docker** | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` |
| **Access control** | `DEMO_EMAIL_ALLOWLIST` (development only), `OFFICIAL_STUDENT_EMAIL_DOMAINS` (comma-separated college domains for the importer), `CORS_ORIGINS`, `TRUST_PROXY` |
| **Rate limiting** | `AUTH_RATE_LIMIT_WINDOW_MS` (`900000`), `AUTH_RATE_LIMIT_MAX` (`10`) |
| **Application** | `VITE_APP_NAME`, `VITE_APP_ENV`, `NODE_ENV`, `PORT` (`5000`), `FRONTEND_URL` |
| **Admin seeding** | `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`, `SEED_VERIFY_ADMIN_EMAIL` (commented out in the template; for trusted one-time provisioning only) |
| **Mobile** | `EXPO_PUBLIC_API_URL` (required for standalone builds) |

Firebase browser values are public identifiers, not authorization secrets. Restrict the API key to the intended Firebase APIs and app identifiers.

---

## Scripts

| Command | Scope | Description |
|---------|-------|-------------|
| `npm run dev` | Root | Start API and web together |
| `npm run build` | Root | Build all workspaces |
| `npm run lint` | Root | Lint all workspaces |
| `npm run type-check` | Root | TypeScript checks |
| `npm run format` / `npm run format:check` | Root | Prettier write / check |
| `npm run seed` | Root | Seed the database |
| `npm run security:scan` | Root | Run `scripts/security-audit.mjs --history` |
| `npm run db:push` | `apps/api` | Dev-only schema sync |
| `npm run db:migrate:deploy` | `apps/api` | Apply committed migrations |
| `npm run db:migrate:status` | `apps/api` | Inspect migration state |
| `npm run db:studio` | `apps/api` | Prisma Studio |
| `npm run db:seed` | `apps/api` | Seed the database |

---

## API Overview

**Base URL (local):** `http://localhost:5000/api` · **Auth:** `Authorization: Bearer <JWT>`

| Prefix | Description | Auth |
|--------|-------------|------|
| `/api/auth` | Login, register, Firebase login, change password, current user, OTP password reset | Mixed |
| `/api/admin` | Dashboard, students, coordinators, calendar, import, provisioning, verifications, update requests | Admin |
| `/api/admin/drives` | Drive CRUD, applications, HR drive review | Mixed |
| `/api/admin/analytics` | Placement stats and insights | Admin |
| `/api/admin/reports` | Report generation, download, history | Admin |
| `/api/admin/settings` | System settings | Admin |
| `/api/hr` | Link generation, validation, drafts, submission | Admin / token |
| `/api/recruiter` | Event view, shortlisting, interviews | Token |
| `/api/student` | Profile, applications, interviews, documents | Student |
| `/api/student/settings` | Preferences, privacy, devices, support, deactivation, data export | Student |
| `/api/notifications` | Notifications, preferences, devices, broadcast, scheduling | JWT |
| `/api/public` | Public placement stats | None |
| `/health`, `/health/ready` | Liveness and readiness probes | None |

**Health endpoints**

| Endpoint | Success | Failure | Checks |
|----------|---------|---------|--------|
| `GET /health` | `200 {"status":"ok"}` | n/a | Express process only |
| `GET /health/ready` | `200 {"status":"ready"}` | `503 {"status":"not_ready"}` | Redis PING with a 2 s timeout |

Neither endpoint exposes credentials, internal addresses or stack traces.

---

## Business Rules

> These rules must not be broken accidentally during development.

| # | Rule | Detail |
|---|------|--------|
| 1 | **Profile lock** | Verified profiles are read-only; changes go through a `ProfileUpdateRequest` |
| 2 | **Eligibility** | Min CGPA, allowed branches, current and total backlogs, year gap, semester, passing year, gender, required resume/portfolio/GitHub/LinkedIn |
| 3 | **Unique application** | One application per student per drive |
| 4 | **Safe concurrency** | Applications use a serializable transaction (duplicate, capacity, limit and offer rechecks) |
| 5 | **Forced password change** | Provisioned accounts must change password on first login |
| 6 | **HR link expiry** | Enforced in every drive state |
| 7 | **Role access** | `SUPER_ADMIN` is institution-wide; `COORDINATOR` is department-scoped |
| 8 | **Offer limits** | Multiple offers disallowed; applications per student capped (default 5) via settings |

---

## Deployment

The deployment details below are as documented by the project maintainers.

```mermaid
flowchart LR
    DEV["Developer"] -->|"git push main"| GH["GitHub"]
    GH --> CI["GitHub Actions<br/>Prisma generate · lint · type-check · tests"]
    CI -->|"auto-deploy"| VC["Vercel<br/>Web app · SPA routing"]
    CI -->|"auto-deploy"| RN["Render · Singapore<br/>Express API"]

    RN --> KV[("Render Key Value<br/>Valkey 8")]
    RN --> SP[("Supabase<br/>PostgreSQL + Storage")]
    RN --> FBS["Firebase<br/>Auth · FCM"]
    RN --> BR["Brevo<br/>Email"]
    VC -->|"HTTPS"| RN
    USER["Users"] --> VC
```

| Service | Platform | Notes |
|---------|----------|-------|
| Web | Vercel | `apps/web/vercel.json` SPA routing, auto-deploys from `main` |
| API | Render (Singapore) | Free tier, auto-deploys from `main` |
| Redis | Render Key Value | Valkey 8, private network |
| Database | Supabase | PostgreSQL via Prisma |
| Auth / FCM | Firebase | Google Cloud |
| Email | Brevo | HTTPS API with SMTP fallback (Nodemailer) |

### Release checklist

- Provision PostgreSQL/Supabase, Redis, Firebase and API/web runtimes.
- Create a **private** Supabase bucket named `generated-reports`.
- Set production secrets: `JWT_SECRET`, `PASSWORD_RESET_SECRET`, Firebase Admin credentials, Redis, Supabase and email credentials.
- New database: run `npm run db:migrate:deploy`.
- Existing `db push` database: back up, verify it matches the baseline, then mark `20260919000000_baseline` as applied with `prisma migrate resolve`. **Never run the baseline SQL on a populated database.**
- Verify `/health` and `/health/ready`.
- Run production builds, tests and live end-to-end checks before admitting users.

> Render's free tier sleeps after 15 minutes of inactivity (30–60 s cold start). See `docs/RENDER_FREE_TIER_KEEPALIVE.md`.

---

## Project Status

Status below is as reported by the project maintainers.

| Area | Status |
|------|--------|
| Web application | Deployed |
| API | Deployed |
| Password reset and email | Operational |
| Health monitoring | Live |
| Auth and RBAC, profiles and verification, drives and HR portal, eligibility and applications, notifications, analytics and reports, student settings, health and CI | Completed |
| Automated tests | In progress (8 API test files reported; E2E coverage expanding) |
| Monitoring, backups, alerting | In progress |
| Mobile app | Source and bundle verified; APK release blocked (APK toolchain, device QA, push credentials) |
| Multi-tenant isolation | Not started |
| Firebase to PostgreSQL migration | Pending |
| Deployed E2E testing | Pending |
| Render keepalive automation | Pending |

---

## Known Limitations

| Issue | Severity | Notes |
|-------|:--------:|-------|
| **No multi-tenant isolation** | Critical for SaaS | Single-college design. Tenant scoping is needed across DB, storage, queues and Socket.io before serving multiple colleges |
| **Mobile release incomplete** | High | Source, TypeScript, contract tests and Android export pass; no APK or device-install claim is made |
| **Render cold starts** | Medium | 30–60 s first request after idle on the free tier |
| **Large Excel chunk** | Medium | About 949 KB in the web build; load spreadsheet features on demand |
| **Limited test coverage** | Medium | Broader auth, authorization, import, report and E2E coverage needed |
| **Dual Firebase / PostgreSQL** | Medium | Firebase remains for Auth/FCM while PostgreSQL holds app data |
| **Email provider dependency** | Low | Production password reset depends on Brevo availability |

---

## Contributing

**Before changing code**

1. Read `project_context.md` and `ARCHITECTURE.md`.
2. Check `apps/api/prisma/schema.prisma` before any database change.
3. Follow the controller → service → Prisma pattern and the feature-based layout in `apps/web/src/features/`.
4. Use Prisma for data access, Zod for validation, TanStack Query for fetching and shadcn/ui for components.

**After changing code**

```bash
npm run type-check
npm run lint
```

If the Prisma schema changed, create and review a migration (use `db:push` only on disposable databases), then update `project_context.md` and its change log.

---

## Security

See [`SECURITY.md`](SECURITY.md) for the security policy. Never commit real credentials; use `.env.local` (gitignored) and the provided `.env.example` template. The root `security:scan` script runs the repository's security audit script.

---

## License

No `LICENSE` file is present in the repository root, so no license terms are granted at this time. This project was built as a capstone project for NMIMS University.
