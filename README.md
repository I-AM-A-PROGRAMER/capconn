# Capacity Connect (CapConn) — Full-Stack Master Architecture & System Documentation

> **A Digital Capacity Building, Competency Mapping & Intelligent Learning Management Platform**  
> Developed for the **Smart India Hackathon (SIH)**  
> **This reppo is the final combined fronend and backend which we made:**
>
> ***OG REPPO*** :&#x20;[cap-conn-frontend](https://github.com/subhrajyoti5/cap-conn-frontend) and [cap-conn-backend](https://github.com/subhrajyoti5/cap-conn-backend).

---

## 📋 Table of Contents

- [1. Executive Summary & Problem Context](#1-executive-summary--problem-context)
- [2. System Architecture & Topology](#2-system-architecture--topology)
- [3. Full-Stack Tech Stack Matrix](#3-full-stack-tech-stack-matrix)
- [4. Role-Based Access Control (RBAC) & Security Pipeline](#4-role-based-access-control-rbac--security-pipeline)
- [5. Core User Workflows & Data Lifecycles](#5-core-user-workflows--data-lifecycles)
  - [A. Trainee Learning & Assessment Flow](#a-trainee-learning--assessment-flow)
  - [B. Trainer Course Authoring & AI Quiz Synthesis](#b-trainer-course-authoring--ai-quiz-synthesis)
  - [C. Admin Governance & Competency Mapping Engine](#c-admin-governance--competency-mapping-engine)
- [6. Cloud Storage & Direct-to-Edge Media Streaming](#6-cloud-storage--direct-to-edge-media-streaming)
- [7. Complete Monorepo Setup & Local Execution](#7-complete-monorepo-setup--local-execution)
- [8. Production Deployment Topology](#8-production-deployment-topology)
- [9. SIH Presentation Slide Deck Index](#9-sih-presentation-slide-deck-index)

---

## 1. Executive Summary & Problem Context

### The Challenge
Organizational training, workforce upskilling, and institutional capacity building often suffer from:
1. **Fragmented Learning Systems:** Lack of a centralized platform bridging trainees, instructors, and executive governance.
2. **Untracked Competency Deficits:** Inefficient discovery of qualified subject-matter experts for specialized workforce upskilling cohorts.
3. **Assessment Preparation Bottlenecks:** Manual, time-consuming questionnaire creation and delayed feedback loops.
4. **High Infrastructure Overhead:** Bandwidth saturation and heavy hosting costs associated with traditional LMS video streaming.

### The Solution: Capacity Connect
**Capacity Connect** is an enterprise-grade digital capacity building ecosystem integrating:
- **3-Tier Role Isolation:** Dedicated portals for **Trainees**, **Trainers**, and **Administrators**.
- **Algorithmic Competency Mapping:** Maps subject taxonomies to organizational competencies to pair qualified instructors with training batches.
- **AI Assessment Synthesis Studio:** Extracts curriculum topics directly from slide decks and lecture notes to generate validated MCQ quizzes.
- **Direct-to-Edge Media Pipelines:** Leverages Cloudflare R2 / AWS S3 presigned URLs, offloading video and study material streaming entirely from application memory.
- **Tamper-Evident Audit Logging:** Immutably records all administrative approvals, grade modifications, and course state transitions.

---

## 2. System Architecture & Topology

```mermaid
flowchart TD
    %% Styling Definitions
    classDef client fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0369a1;
    classDef security fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#92400e;
    classDef backend fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#6b21a8;
    classDef storage fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#15803d;
    classDef external fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#991b1b;

    %% User Interaction Layer
    subgraph ClientLayer["🖥️ Frontend Client (Next.js / React)"]
        U1["👤 Trainee Portal\n(Profile, Courses, MCQs)"]:::client
        U2["👨‍🏫 Trainer Console\n(Library, Assessments, Deadlines)"]:::client
        U3["🛡️ Admin Dashboard\n(Approvals, Mapping, Audit)"]:::client
    end

    %% API Gateway & Security Gateway
    subgraph SecurityGateway["🔒 API Gateway & Auth Barrier"]
        GW["Express API Server (`app.js`)"]:::security
        RL["Rate Limiter & Helmet Middleware"]:::security
        AUTH{"JWT & Role Auth\n`authenticate`\n`requireApprovedUser`"}:::security
    end

    %% Core Application Micro-Services
    subgraph ServiceLayer["⚙️ Core Feature Services (Modular Backend)"]
        S_AUTH["Auth & Profile Service"]:::backend
        S_COURSE["Course & Enrollment Service"]:::backend
        S_ASSESS["Assessment & Evaluation Service"]:::backend
        S_COMP["Competency Mapping Engine"]:::backend
        S_RES["Resource Storage Service"]:::backend
        S_AUDIT["Audit Logger (`createAuditLog`)"]:::backend
    end

    %% Data and Cloud Infrastructure Layer
    subgraph DataLayer["🗄️ Persistence & Cloud Storage Layer"]
        DB[("Prisma ORM\nRelational Database")]:::storage
        R2[("Cloudflare R2 / AWS S3\nPresigned Media Store")]:::storage
        AI["🤖 OpenAI Assessment\nGeneration Engine"]:::external
    end

    %% Connections
    U1 & U2 & U3 --> GW
    GW --> RL --> AUTH
    
    AUTH -->|Trainee / Trainer Access| S_COURSE & S_ASSESS & S_RES & S_AUTH
    AUTH -->|Admin Privilege| S_COMP & S_AUDIT
    
    S_AUTH & S_COURSE & S_ASSESS & S_COMP --> DB
    S_RES -->|Generate Presigned URL| R2
    S_ASSESS -->|Trigger AI Question Gen| AI
    
    S_COURSE & S_ASSESS & S_AUTH -.->|State Mutating Events| S_AUDIT
    S_AUDIT --> DB
```

---

## 3. Full-Stack Tech Stack Matrix

| Architecture Tier | Technologies & Packages | Version | Primary Purpose |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | Next.js (App Router) | `15.5.24` | Hybrid SSR/CSR, route grouping, middleware guards |
| **Frontend UI Core** | React / React DOM | `18.3.1` | Component lifecycle, custom hooks, context providers |
| **Styling & Motion** | Tailwind CSS / Framer Motion | `3.4.17` / `13.1.1` | Responsive utility styling, spring-physics modals |
| **3D Visualization** | Three.js | `0.170.0` | High-performance landing page canvas animations |
| **Iconography** | Lucide React | `1.34.0` | Accessible vector icon set |
| **Backend Runtime** | Node.js / Express.js | `>=20.0.0` / `4.21.2` | High-throughput modular REST API server |
| **Database & ORM** | PostgreSQL / Prisma ORM | `^6.4.1` | Type-safe migrations, ACID transactions, relational models |
| **Authentication** | JWT (`jsonwebtoken`) / BCrypt | `9.0.2` / `5.1.1` | Stateless signed session verification, salted hashing |
| **Cloud Object Store** | AWS S3 SDK / Cloudflare R2 | `3.758.0` | Zero-egress direct upload and streaming pipelines |
| **AI Assessment** | OpenAI SDK (GPT-4 Vision) | `7.5.0` | Automated slide parsing and structured MCQ synthesis |
| **Telemetry & Logs** | Pino / `pino-pretty` | `9.6.0` | Structured JSON application and audit logging |
| **Security Hardening** | Helmet / `express-rate-limit` | `8.0.0` / `7.5.0` | HTTP security headers and IP rate limiting |

---

## 4. Role-Based Access Control (RBAC) & Security Pipeline

Access control is strictly enforced across the entire system using a 4-stage pipeline:

```
Request Entry
   │
   ├─► 1. authenticate: Validates cryptographic signature of `Authorization: Bearer <token>`.
   │
   ├─► 2. requireUser: Resolves user ID against PostgreSQL database.
   │
   ├─► 3. requireApprovedUser: Verifies `user.status === 'APPROVED'`. (Blocks PENDING, REJECTED, SUSPENDED).
   │
   └─► 4. requireRole(...allowedRoles): Verifies that `user.role` matches required access level.
```

### Role Capabilities Summary
- **`TRAINEE`:** Browse courses, stream lectures, attempt timed MCQs, submit assignments, rate courses, view own certificates.
- **`TRAINER`:** Author courses, upload lecture notes/videos, create AI quizzes, view student submissions, grade document assignments.
- **`ADMIN`:** Approve/reject users, elevate roles, create subjects/competencies, match trainers to cohorts, publish announcements, inspect audit logs.

---

## 5. Core User Workflows & Data Lifecycles

### A. Trainee Learning & Assessment Flow
```
Registration (PENDING) ──► Admin Approval (APPROVED) ──► Course Catalog Discovery 
   ──► One-Click Enrollment ──► Stream Cloudflare R2 Video Lectures 
   ──► Attempt Timed MCQ Assessment (Autosaving answers) ──► Immediate Scoring & Feedback
   ──► Course Completion ──► Verifiable Certificate Issuance
```

### B. Trainer Course Authoring & AI Quiz Synthesis
```
Draft Course Creation ──► Upload Lecture Slides to R2 ──► Trigger AI Question Synthesis
   ──► Review & Edit Generated MCQs ──► Set Test Deadlines & Marks ──► Publish Assessment
   ──► Monitor Real-Time Submissions ──► Grade Subjective Submissions with Remarks
```

### C. Admin Governance & Competency Mapping Engine
```
Pending User Queue ──► Verify Profile & One-Click Approve ──► Map Subject Competencies
   ──► Run Algorithmic Trainer Matcher ──► Assign Qualified Trainers to Batches
   ──► Broadcast Organization Announcements ──► Review System Audit Trails
```

---

## 6. Cloud Storage & Direct-to-Edge Media Streaming

To eliminate server bandwidth bottlenecks, media files bypass the Node.js backend entirely:

```
[ Trainer / Trainee ] ──(1. Request Presigned Token)──► [ Express API ]
          │                                                    │
          │                                         (2. Generates S3 Token via SDK)
          │                                                    │
          ▼                                                    ▼
[ Direct Streaming / Upload ] ◄────────────────── [ Cloudflare R2 / AWS S3 ]
```

- **Upload:** Short-lived signed PUT token allows the browser to stream files directly to Cloudflare R2.
- **Download / Streaming:** Short-lived signed GET token allows authorized enrolled trainees to stream video lectures securely.

---

## 7. Complete Monorepo Setup & Local Execution

### Prerequisites
- **Node.js:** `>= 20.0.0`
- **PostgreSQL:** Running locally on port `5432` or via Docker
- **npm / pnpm**

---

### Step 1: Backend Setup
```bash
# Navigate to backend directory
cd cap-conn-backend

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
# Ensure DATABASE_URL and JWT_SECRET are set in .env

# Run Prisma database migrations
npm run db:migrate

# Seed database with default Admin, Subjects, Courses, and Sample MCQs
npm run db:seed

# Start backend server in development mode
npm run dev
# Server running at: http://localhost:8080 (Health check: http://localhost:8080/health)
```

---

### Step 2: Frontend Setup
```bash
# Open a new terminal and navigate to frontend directory
cd cap-conn-frontend

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env.local
# Verify: NEXT_PUBLIC_API_BASE_URL=http://localhost:8080

# Start frontend development server
npm run dev
# Frontend running at: http://localhost:3000
```

---

### Step 3: Default Credentials (from Seeder)
- **Admin Portal:** `admin@capconn.internal` / `AdminSecurePassword123!`
- **Trainer Portal:** `trainer@capconn.internal` / `Password123!`
- **Trainee Portal:** `trainee@capconn.internal` / `Password123!`

---

## 8. Production Deployment Topology

```
                   Internet Traffic (HTTPS)
                              │
                              ▼
                   [ Cloudflare CDN / DNS ]
                              │
             ┌────────────────┴────────────────┐
             ▼                                 ▼
   [ Vercel Edge Network ]           [ Nginx Reverse Proxy ]
     (Next.js Frontend)                (Port 80/443 SSL)
             │                                 │
             │ API Requests                    ▼
             └───────────────────────► [ PM2 Cluster Node.js ]
                                        (Backend REST Server)
                                               │
                                               ├────────► [ Managed PostgreSQL ]
                                               │
                                               └────────► [ Cloudflare R2 Store ]
```
