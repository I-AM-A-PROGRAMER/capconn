# Capacity Connect — Backend API Server (`cap-conn-backend`)

> **Enterprise Node.js & Prisma Learning Management Engine**  
> Built for the Smart India Hackathon (SIH) — High-Throughput REST API with 3-Tier RBAC, Cloudflare R2 Presigned Streaming, AI Question Synthesis, and Immutable Audit Logging.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture & Design Principles](#-architecture--design-principles)
- [Technology Stack](#-technology-stack)
- [Directory Structure](#-directory-structure)
- [Database Schema & Prisma Data Models](#-database-schema--prisma-data-models)
- [Security, RBAC & Middleware Chain](#-security-rbac--middleware-chain)
- [Direct-to-Edge Cloud Storage (S3 / Cloudflare R2)](#-direct-to-edge-cloud-storage-s3--cloudflare-r2)
- [AI-Powered Assessment Generation Pipeline](#-ai-powered-assessment-generation-pipeline)
- [Comprehensive REST API Reference](#-comprehensive-rest-api-reference)
  - [1. Authentication & Session (`/`)](#1-authentication--session-)
  - [2. User Governance & Approvals (`/users`)](#2-user-governance--approvals-users)
  - [3. Trainee & Trainer Profiles (`/profiles`)](#3-trainee--trainer-profiles-profiles)
  - [4. Subjects & Competency Mapping (`/subjects`, `/competencies`)](#4-subjects--competency-mapping-subjects-competencies)
  - [5. Courses & Multi-Trainer Management (`/courses`)](#5-courses--multi-trainer-management-courses)
  - [6. Enrollments (`/enrollments`)](#6-enrollments-enrollments)
  - [7. Learning Resources & Presigned Media (`/resources`)](#7-learning-resources--presigned-media-resources)
  - [8. Assessments, AI MCQs & Grading (`/assessments`)](#8-assessments-ai-mcqs--grading-assessments)
  - [9. Feedback & Ratings (`/feedback`)](#9-feedback--ratings-feedback)
  - [10. Announcements & Achievements (`/announcements`, `/achievements`)](#10-announcements--achievements-announcements-achievements)
  - [11. Certifications (`/certifications`)](#11-certifications-certifications)
  - [12. Notifications & Direct Messages (`/notifications`, `/messages`)](#12-notifications--direct-messages-notifications-messages)
  - [13. Executive Dashboard & Metrics (`/dashboard`)](#13-executive-dashboard--metrics-dashboard)
- [Environment Configuration](#-environment-configuration)
- [Getting Started & Local Setup](#-getting-started--local-setup)
- [Database Migrations & Seeding](#-database-migrations--seeding)
- [Production Deployment & DevOps](#-production-deployment--devops)

---

## 🌟 Overview

The **Capacity Connect Backend** is a modular, layered REST API built on **Node.js, Express.js, and Prisma ORM**. It serves as the centralized backend engine powering the Capacity Connect portal, managing role-gated access across **Trainees**, **Trainers**, and **Administrators**.

Key architectural features include:
- **Strict Decoupled Clean Architecture:** 16 isolated feature domains following the Route $\to$ Controller $\to$ Service $\to$ Repository design pattern.
- **Zero Circular Dependencies:** Verified by full Abstract Syntax Tree (AST) architecture graph analysis.
- **Direct-to-Edge Media Streaming:** Presigned S3/R2 upload & download tokens prevent server memory and bandwidth bottlenecks.
- **Zero-Trust Audit Trail (`createAuditLog`):** Every user approval, role elevation, assessment grade, and course state mutation is immutably recorded.

---

## 🏛️ Architecture & Design Principles

```
  HTTP Request
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│ Express Server (app.js)                                     │
│   ├── Security Middleware: Helmet, CORS, RateLimiter        │
│   └── Route Gateway (16 Feature Domains)                    │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ Middleware Barrier                                          │
│   ├── authenticate()           -> Validates JWT Signature   │
│   ├── requireUser              -> Resolves DB User & Status │
│   ├── requireApprovedUser()    -> Enforces APPROVED status  │
│   ├── requireRole(role)        -> RBAC Authorization        │
│   └── validate(zodSchema)      -> Input Validation          │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ Controllers (*.controller.js)                              │
│   └── Extracts params, delegates to Service Layer           │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ Services (*.service.js)                                     │
│   ├── Business logic, calculations & permission checks      │
│   ├── Cloudflare R2 / AWS S3 Presigner                      │
│   ├── OpenAI Assessment Synthesis Engine                    │
│   └── Dispatches Audit Logs via createAuditLog()            │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ Repositories (*.repository.js)                              │
│   └── Database abstraction & Prisma ORM transactional logic │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ PostgreSQL Relational Database                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Technology Stack

| Domain | Technology / Package | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Runtime** | Node.js | `>=20.0.0` | Event-driven server execution environment |
| **API Framework** | Express.js | `^4.21.2` | Fast, unopinionated REST API server |
| **ORM & DB** | Prisma ORM / PostgreSQL | `^6.4.1` | Type-safe migrations, connection pooling, ACID transactions |
| **Security & Auth** | JSON Web Token (`jsonwebtoken`) | `^9.0.2` | Stateless signed session verification |
| **Password Hashing**| BCrypt (`bcrypt`) | `^5.1.1` | Secure salted password hashing |
| **Cloud Storage** | AWS SDK for S3 (`@aws-sdk/client-s3`) | `^3.758.0` | S3 / Cloudflare R2 object storage integration |
| **Presigned URLs** | `@aws-sdk/s3-request-presigner` | `^3.758.0` | Short-lived signed PUT/GET token generation |
| **Validation** | Zod (`zod`) | `^3.24.2` | Schema-driven runtime input sanitization & validation |
| **AI Integration** | OpenAI SDK (`openai`) | `^7.5.0` | GPT-4 Vision & JSON schema MCQ question synthesis |
| **Telemetry** | Pino (`pino`, `pino-pretty`) | `^9.6.0` | High-throughput structured JSON logging |
| **API Defense** | Helmet / `express-rate-limit` | `^8.0.0` | HTTP header hardening and IP rate limiting |

---

## 📁 Directory Structure

```
cap-conn-backend/
├── prisma/
│   ├── schema.prisma                 # Complete database models & relational schema
│   ├── seed.js                       # Comprehensive database seeder (Roles, Courses, MCQs)
│   └── migrations/                   # SQL migration history
├── src/
│   ├── config/
│   │   ├── env.js                    # Strict environment variable loader & validation
│   │   └── r2.js                     # Cloudflare R2 / AWS S3 client configuration
│   ├── database/
│   │   └── prisma.js                 # Global PrismaClient singleton
│   ├── features/                     # 16 Isolated Feature Domains
│   │   ├── achievements/             # Platform achievement showcase
│   │   ├── announcements/            # System broadcasts & alerts
│   │   ├── assessments/              # MCQ & Document tests, submissions, AI generator
│   │   ├── auth/                     # Register, Login, Token generation & validation
│   │   ├── certifications/           # Digital certificate registry & issuance
│   │   ├── competencies/             # Competency taxonomy & trainer matching engine
│   │   ├── courses/                  # Course lifecycle & multi-trainer collaboration
│   │   ├── dashboard/                # Platform metrics & executive analytics
│   │   ├── enrollments/              # Trainee course enrollment management
│   │   ├── feedback/                 # Multi-tier feedback (Course, Trainer, Resource)
│   │   ├── messages/                 # Direct messaging & conversation threads
│   │   ├── notifications/            # Push alerts, event triggers & unread counters
│   │   ├── profiles/                 # Trainee & Trainer rich CV profiles
│   │   ├── resources/                # Cloudflare R2 study materials & video storage
│   │   ├── subjects/                 # Subject taxonomy registry
│   │   └── users/                    # Admin user approval & role modification
│   ├── middleware/
│   │   ├── authenticate.js           # JWT verification & header decoding
│   │   ├── errorHandler.js           # Global standardized API error catcher
│   │   ├── rateLimiter.js            # Standard and strict IP rate limiters
│   │   ├── rawBody.js                # Webhook raw payload capture
│   │   ├── requireApprovedUser.js    # Enforces account approval barrier
│   │   ├── requireRole.js            # Role-Based Access Control gate
│   │   ├── requireUser.js            # Database user existence validator
│   │   └── validate.js               # Zod schema validation middleware
│   ├── utils/
│   │   ├── ApiError.js               # Custom operational HTTP error class
│   │   ├── asyncHandler.js           # Async route wrapper for clean error propagation
│   │   ├── auditLog.js               # Centralized immutable audit logger
│   │   └── logger.js                 # Pino telemetry instance
│   ├── app.js                        # Express application configuration & route mapping
│   └── server.js                     # HTTP server startup & port listener
├── deploy.sh                         # Automated deployment script for Linux/EC2
├── ecosystem.config.js               # PM2 clustering & process management config
├── nginx.conf.example                # Production Nginx reverse proxy template
├── package.json                      # Dependencies and npm scripts
└── .env.example                      # Environment variables template
```

---

## 🗄️ Database Schema & Prisma Data Models

The relational schema is configured in `prisma/schema.prisma` with 22 distinct relational models:

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         Core Entities & Relations                        │
└──────────────────────────────────────────────────────────────────────────┘
  User (1) ──┬── (1) TraineeProfile ──┬── (N) Qualifications
             │                        ├── (N) WorkExperiences
             │                        ├── (N) Skills
             │                        └── (N) Interests
             │
             ├── (1) TrainerProfile ──┬── (N) TrainerCompetencies ── (N) Competency ── (1) Subject
             │                        └── (N) Qualifications / WorkExperiences / Skills
             │
             ├── (N) CoursesCreated ── (1) Course ──┬── (N) Enrollments ── (1) User (Trainee)
             │                                      ├── (N) LearningResources
             │                                      ├── (N) Assessments ── (N) Questions ── (N) Options
             │                                      │          └── (N) Submissions ── (N) Answers
             │                                      ├── (N) CourseTrainers (Collaborators)
             │                                      └── (N) Feedback / TrainerFeedback
             │
             ├── (N) Certifications
             ├── (N) Notifications
             ├── (N) Announcements / Achievements
             ├── (N) Sent / Received DirectMessages
             └── (N) AuditLogs (Immutable System History)
```

### Key Enums:
- `Role`: `TRAINEE`, `TRAINER`, `ADMIN`
- `UserStatus`: `PENDING`, `APPROVED`, `REJECTED`, `SUSPENDED`
- `CourseStatus`: `DRAFT`, `PUBLISHED`, `ACTIVE`, `COMPLETED`, `ARCHIVED`, `SUSPENDED`
- `EnrollmentStatus`: `PENDING`, `ACTIVE`, `COMPLETED`, `DROPPED`, `REJECTED`
- `ResourceType`: `LECTURE`, `PRESENTATION`, `STUDY_MATERIAL`, `DOCUMENT`, `OTHER`
- `AssessmentType`: `MCQ`, `DOCUMENT`
- `EvaluationMode`: `INSTANT`, `MANUAL_RELEASE`

---

## 🔒 Security, RBAC & Middleware Chain

All routes are protected by a layered defense pipeline:

```javascript
// Example Route Definition
router.post(
  "/courses/:courseId/assessments",
  authenticate,          // 1. Verify JWT token signature
  requireUser,           // 2. Fetch active user from database
  requireApprovedUser,   // 3. Reject if user status is PENDING/REJECTED/SUSPENDED
  requireRole("TRAINER", "ADMIN"), // 4. Enforce RBAC
  validate(createAssessmentSchema), // 5. Validate input payload with Zod
  assessmentsController.createAssessment
);
```

### Tamper-Evident Audit Logging (`createAuditLog`)
Whenever state-mutating actions occur (e.g., approving users, publishing courses, deleting assessments, modifying grades), the backend writes an immutable entry:
```javascript
await createAuditLog({
  actorId: req.user.id,
  action: "ASSESSMENT_PUBLISHED",
  targetType: "ASSESSMENT",
  targetId: assessment.id,
  metadata: { courseId: assessment.courseId, title: assessment.title }
});
```

---

## ☁️ Direct-to-Edge Cloud Storage (S3 / Cloudflare R2)

To prevent video uploads from consuming Node.js event loops and memory:

```
Trainee/Trainer Client                 Backend API Server              Cloudflare R2 / AWS S3
       │                                       │                                  │
       │─── 1. POST /resources/upload-url ────>│                                  │
       │    { fileName, mimeType, size }       │─── 2. Generate Signed PUT URL ──>│
       │                                       │<── Return presigned upload URL ──│
       │<── 3. Return { uploadUrl, key } ──────│                                  │
       │                                                                          │
       │─── 4. PUT Large Video / PDF Binary File Directly to Signed URL ─────────>│
       │                                                                          │
       │─── 5. POST /resources (Register Metadata with storageKey) ──────────────>│
```

---

## 🤖 AI-Powered Assessment Generation Pipeline

The backend includes a dedicated AI assessment generator (`ai.service.js`):
1. **Input:** Receives an array of base64-encoded slide images or curriculum text.
2. **Synthesis:** Dispatches a structured schema prompt to OpenAI GPT-4 Vision.
3. **Structured Response:** Generates topic-specific multiple-choice questions with 4 distinct options, target correct answers, point values, and detailed rationale explanations.
4. **Draft Creation:** Automatically saves the generated quiz as a `DRAFT` assessment for the trainer to inspect, tweak, and publish.

---

## 📡 Comprehensive REST API Reference

### 1. Authentication & Session (`/`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/register` | Public | Register a new user (`TRAINEE` or `TRAINER`). Status defaults to `PENDING`. |
| `POST` | `/login` | Public | Authenticate user credentials, returns signed JWT and user profile. |
| `GET` | `/me` | Authenticated | Retrieve current session details and profile associations. |

### 2. User Governance & Approvals (`/users`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/users` | Admin | List all registered platform users with status/role filters. |
| `GET` | `/users/pending` | Admin | List pending user accounts awaiting approval. |
| `PATCH`| `/users/:id/approve` | Admin | Approve pending user (`PENDING` $\to$ `APPROVED`), triggers notification & audit log. |
| `PATCH`| `/users/:id/reject` | Admin | Reject user account with rejection reason. |
| `PATCH`| `/users/:id/role` | Admin | Elevate or change user role (`TRAINEE` $\leftrightarrow$ `TRAINER` $\leftrightarrow$ `ADMIN`). |
| `PATCH`| `/users/:id/suspend` | Admin | Suspend user access immediately. |

### 3. Trainee & Trainer Profiles (`/profiles`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/profiles/me` | Approved User | Retrieve authenticated user's complete CV profile. |
| `PUT` | `/profiles/me` | Approved User | Update full name, phone number, and biographical overview. |
| `POST`| `/profiles/me/skills` | Approved User | Add verified skill tag. |
| `POST`| `/profiles/me/qualifications` | Approved User | Add educational degree and institution details. |
| `POST`| `/profiles/me/work-experiences` | Approved User | Add career role, organization, and employment duration. |

### 4. Subjects & Competency Mapping (`/subjects`, `/competencies`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/subjects` | Public | List all organizational curriculum subjects. |
| `POST`| `/subjects` | Admin | Create a new subject category. |
| `GET` | `/competencies` | Approved User | List competencies mapped under subjects. |
| `POST`| `/competencies` | Admin | Register a new competency in the organizational taxonomy. |
| `POST`| `/competencies/match` | Admin | Algorithmic matching: finds suitable trainers based on competency tags. |

### 5. Courses & Multi-Trainer Management (`/courses`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/courses` | Approved User | Browse all active and published courses with search filters. |
| `POST`| `/courses` | Trainer, Admin | Create a new course draft. |
| `GET` | `/courses/:id` | Approved User | Fetch full course details, syllabus, trainer profile, and resources. |
| `PUT` | `/courses/:id` | Course Staff | Update course metadata, status, or description. |
| `PATCH`| `/courses/:id/publish` | Course Staff | Transition course from `DRAFT` to `PUBLISHED` (logged to audit trail). |
| `POST`| `/courses/:id/trainers/invite` | Course Creator | Invite a secondary trainer to collaborate on the course. |

### 6. Enrollments (`/enrollments`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST`| `/courses/:courseId/enroll` | Trainee | Enroll in a course (transitions to `ACTIVE` or `PENDING`). |
| `GET` | `/enrollments/my` | Trainee | List all active, pending, and completed enrollments for trainee. |
| `GET` | `/courses/:courseId/enrollments`| Course Staff | List all student enrollments and progress metrics for a course. |
| `PATCH`| `/enrollments/:id/approve` | Course Staff | Approve pending course enrollment application. |

### 7. Learning Resources & Presigned Media (`/resources`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST`| `/resources/upload-url` | Trainer, Admin | Generate short-lived presigned PUT URL for Cloudflare R2. |
| `POST`| `/courses/:courseId/resources` | Course Staff | Register uploaded resource metadata (`storageKey`, `type`, `size`). |
| `GET` | `/resources/:id/download-url` | Enrolled/Staff | Generate signed temporary streaming/download URL for media. |

### 8. Assessments, AI MCQs & Grading (`/assessments`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST`| `/courses/:courseId/assessments` | Course Staff | Create a new MCQ or Document assessment with deadline. |
| `POST`| `/assessments/generate-ai` | Trainer, Admin | Synthesize MCQs from slide images or topic syllabus via OpenAI. |
| `GET` | `/courses/:courseId/assessments` | Enrolled/Staff | List course assessments with published status and deadlines. |
| `POST`| `/assessments/:id/submit` | Trainee | Submit assessment answers. Auto-grades MCQs immediately. |
| `GET` | `/assessments/:id/submissions` | Course Staff | Inspect all student submissions, test timings, and scores. |
| `PATCH`| `/submissions/:id/grade` | Course Staff | Assign manual score and qualitative feedback to subjective tests. |

### 9. Feedback & Ratings (`/feedback`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST`| `/courses/:courseId/feedback` | Enrolled Trainee | Submit star rating (1-5) and feedback review on a course. |
| `POST`| `/courses/:courseId/trainers/:trainerId/feedback` | Enrolled Trainee | Rate individual trainer instruction performance. |

### 10. Announcements & Achievements (`/announcements`, `/achievements`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/announcements` | Approved User | List published organization announcements. |
| `POST`| `/announcements` | Admin | Broadcast an announcement to all users. |
| `GET` | `/achievements` | Approved User | List spotlighted institutional achievements. |
| `POST`| `/achievements` | Admin | Spotlight a student or trainer achievement on homepage. |

### 11. Certifications (`/certifications`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/certifications/my` | Trainee | List all awarded digital credentials and certificate IDs. |
| `POST`| `/certifications/issue` | Admin, Trainer | Issue a verified digital certificate upon course completion. |
| `GET` | `/certifications/:id/verify` | Public | Publicly verify credential authenticity and issuer details. |

### 12. Notifications & Direct Messages (`/notifications`, `/messages`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/notifications` | Approved User | Fetch unread notifications tray and event alerts. |
| `PATCH`| `/notifications/:id/read` | Approved User | Mark notification as read. |
| `GET` | `/messages/conversations` | Approved User | List active direct messaging threads. |
| `POST`| `/messages` | Approved User | Send a direct message to another user. |

### 13. Executive Dashboard & Metrics (`/dashboard`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/dashboard` | Approved User | Returns role-specific KPI summary (Enrollments, Courses, Grades, Approvals). |

---

## ⚙️ Environment Configuration

Create a `.env` file in the root directory:

```bash
# Server Port & Environment
PORT=8080
NODE_ENV=development

# PostgreSQL Database URL
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/capacity_connect?schema=public"

# JWT Secret Key for Session Signatures
JWT_SECRET="your-ultra-secure-jwt-secret-key-32-chars-min"

# Cloudflare R2 / AWS S3 Object Storage Credentials
R2_ENDPOINT="https://<your-cloudflare-account-id>.r2.cloudflarestorage.com"
R2_ACCESS_KEY_ID="your-r2-access-key"
R2_SECRET_ACCESS_KEY="your-r2-secret-key"
R2_BUCKET="capacity-connect-media"
R2_PUBLIC_BASE_URL="https://pub-your-bucket-id.r2.dev"

# CORS Configuration (Allowed Frontend Origins)
CORS_ORIGIN="http://localhost:3000"

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=1000

# Initial Admin Credentials for Seeder
ADMIN_EMAIL="admin@capconn.internal"
ADMIN_PASSWORD="AdminSecurePassword123!"

# OpenAI Integration (Optional - for AI Assessment Studio)
OPENAI_API_KEY="sk-..."
OPENAI_MODEL="gpt-4o-mini"
```

---

## 🚀 Getting Started & Local Setup

### Prerequisites
- **Node.js:** `>= 20.0.0`
- **PostgreSQL:** `>= 14.0` (or running via Docker)
- **npm:** `>= 10.0.0`

### Installation & Execution

1. Clone repository and install dependencies:
   ```bash
   git clone https://github.com/I-AM-A-PROGRAMER/capconn
   cd cap-conn-backend
   npm install
   ```

2. Run database migrations:
   ```bash
   npm run db:migrate
   ```

3. Seed database with initial Admin, Subjects, Courses, and Sample MCQs:
   ```bash
   npm run db:seed
   ```

4. Start development server with file-watcher:

   ```bash
   npm run dev
   ```

   API runs at: `http://localhost:8080` (Health check: `http://localhost:8080/health`)

---

## 🗃️ Database Migrations & Seeding

- **Run migrations in dev:** `npm run db:migrate`
- **Deploy migrations in prod:** `npm run db:deploy`
- **Regenerate Prisma Client:** `npm run db:generate`
- **Explore data visually:** `npm run db:studio` (Launches Prisma Studio GUI at `http://localhost:5555`)
- **Execute database seeder:** `npm run db:seed`

---

## 🚢 Production Deployment & DevOps

### 1. PM2 Process Manager (`ecosystem.config.js`)
```bash
npm install -g pm2
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

### 2. Nginx Reverse Proxy (`nginx.conf.example`)
```nginx
server {
    listen 80;
    server_name api.capconn.yourdomain.com;

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
