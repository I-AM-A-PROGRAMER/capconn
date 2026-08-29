# Capacity Connect — Frontend Client (`cap-conn-frontend`)

> **Next.js 15 Enterprise Learning Management & Capacity Building Portal**  
> Built for the Smart India Hackathon (SIH) — Role-Isolated Portals for Trainees, Trainers, and Administrators with AI-Assisted Assessment Studio, Direct-to-Edge Media Streaming, and Semantic Competency Mapping.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features by Role](#-key-features-by-role)
  - [1. Trainee Portal](#1-trainee-portal)
  - [2. Trainer Studio](#2-trainer-studio)
  - [3. Admin Command Center](#3-admin-command-center)
  - [4. Shared Services & Communication](#4-shared-services--communication)
- [Technology Stack](#-technology-stack)
- [Architecture & Directory Structure](#-architecture--directory-structure)
- [Authentication & Role-Based Routing](#-authentication--role-based-routing)
- [Environment Configuration](#-environment-configuration)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation & Local Run](#installation--local-run)
  - [Production Build](#production-build)
- [Key UI Modules & Modals](#-key-ui-modules--modals)
- [API Integration Layer](#-api-integration-layer)
- [Deployment Guide](#-deployment-guide)

---

## 🌟 Overview

The **Capacity Connect Frontend** is an ultra-responsive, accessible single-page and server-rendered web application built on **Next.js 15 (App Router)** and **React 18**. It delivers a high-performance, unified interface for organizational capacity building, employee upskilling, and skill-gap governance.

The user experience is strictly partitioned by role:
- **Trainees** access an interactive learning catalog, cloud video lectures, timed MCQ assessments with instant feedback, and digital credentials.
- **Trainers** utilize an Assignment & Resource Studio with automated AI-assisted MCQ synthesis from lecture slide decks and deadline-driven grading consoles.
- **Administrators** govern platform user approvals, course publication moderation, organizational competency mapping, and tamper-proof audit trails.

---

## 🎯 Key Features by Role

### 1. Trainee Portal (`/trainee`)
- **Interactive Course Hub:** Discover published courses, filter by subject competencies, view instructor credentials, and enroll with one click.
- **Resource Player & Viewer:** Stream video lectures and view PDF/DOCX presentations directly via signed Cloudflare R2 tokens or Google Drive inline viewer (`GoogleDriveInlineViewer`).
- **Timed Assessment Studio:** Attempt timed MCQ quizzes with autosaving answer state and submit document-based subjective assignments (`TakeAssessmentModal`, `SubmitDocumentModal`).
- **Real-Time Gradebook & Feedback:** Instant score breakdown for auto-evaluated MCQs, trainer grading remarks, and grievance comment submission.
- **Comprehensive Trainee Portfolio:** Manage verified qualifications, work history, skill tags, and awarded digital certifications.

### 2. Trainer Studio (`/trainer`)
- **Course Lifecycle Studio:** Draft, publish, edit, and organize curriculum modules and multi-trainer course collaborations.
- **AI-Powered Assessment Creator (`CreateAiAssignmentModal`):**
  - Synthesize structured MCQ questions automatically from uploaded curriculum slide decks and document images via vision LLM extraction.
  - Manual question builder with customizable marks, explanations, and option randomizers.
- **Submission & Grading Console (`GradeSubmissionsModal`, `ViewSubmissionsModal`):** Review student submissions, inspect document attachments, assign numerical scores, and return qualitative feedback.
- **Resource Library Manager:** Drag-and-drop file uploads with presigned S3/R2 direct-to-edge storage integration.

### 3. Admin Command Center (`/admin`)
- **User Governance Pipeline (`/admin/users`):** Approve pending registrations (`PENDING` $\to$ `APPROVED`), assign/demote roles (`TRAINEE`, `TRAINER`, `ADMIN`), or suspend accounts.
- **Competency Mapping Engine (`/admin/competencies`):** Map subject taxonomies to organizational competencies and algorithmically match certified trainers to target cohorts.
- **Content Moderation & Broadcasts:** Publish platform-wide announcements, spotlight top-tier achievements, and manage platform course status.
- **Governance Audit Logs & Analytics:** Inspect immutable audit records (`createAuditLog`) covering all role elevations, assessment deletions, and course publications.

### 4. Shared Services & Communication
- **Direct Messaging Hub (`/messages`):** Inter-user communication channels between trainees, trainers, and administrators.
- **Multi-Tier Notification Tray:** Instant alerts on user approval, assessment release, deadline reminders, and course updates.
- **Public Certificate Verification (`/certifications`):** QR-ready credential validation for authenticated and external third-party verification.

---

## 🛠️ Technology Stack

| Domain | Technology / Library | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Framework** | Next.js (App Router) | `15.5.24` | Hybrid SSR/CSR, route grouping, middleware, server actions |
| **UI Core** | React / React DOM | `18.3.1` | Component lifecycle, hooks, context state management |
| **Styling** | Tailwind CSS | `3.4.17` | Utility-first styling, responsive layouts, custom design tokens |
| **Animations** | Framer Motion | `13.1.1` | Smooth transitions, modal spring physics, micro-interactions |
| **3D Graphics** | Three.js | `0.170.0` | Interactive geometric background visuals on landing pages |
| **Iconography** | Lucide React | `1.34.0` | Accessible, tree-shakeable SVG icon system |
| **PostCSS** | Autoprefixer / PostCSS | `8.5.3` | Cross-browser CSS compatibility and optimization |

---

## 📁 Architecture & Directory Structure

```
cap-conn-frontend/
├── app/                              # Next.js App Router root
│   ├── (marketing)/                  # Public landing, features, about, hero
│   │   ├── page.js                   # Landing hero with Three.js background
│   │   └── layout.js                 # Marketing header & footer shell
│   ├── admin/                        # Admin restricted routes
│   │   ├── achievements/             # Achievement spotlight manager
│   │   ├── announcements/            # Broadcast announcement creator
│   │   ├── competencies/             # Competency taxonomy & trainer matcher
│   │   ├── courses/                  # Course moderation & approval
│   │   ├── users/                    # User approval pipeline & role manager
│   │   └── page.js                   # Executive metrics & statistics dashboard
│   ├── trainee/                      # Trainee restricted routes
│   │   ├── assessments/              # Active assessments, tests, and quiz history
│   │   ├── courses/                  # Course catalog, enrolled classes, lessons
│   │   ├── profile/                  # Career profile, skills, work experience
│   │   └── page.js                   # Trainee dashboard & continuous learning track
│   ├── trainer/                      # Trainer restricted routes
│   │   ├── assessments/              # Questionnaire creator, grading & submissions
│   │   ├── courses/                  # Course draft studio & lecture manager
│   │   ├── library/                  # Trainer study materials & slide decks
│   │   ├── profile/                  # Trainer credentials & competency tags
│   │   └── page.js                   # Trainer overview, cohort participation stats
│   ├── certifications/               # Verifiable digital certificate viewer
│   ├── messages/                     # Direct messaging inbox & thread viewer
│   ├── pending/                      # Waiting screen for pending admin approval
│   ├── redirect/                     # Role-based route dispatcher
│   ├── globals.css                   # Tailwind directives & theme definitions
│   ├── layout.js                     # Root HTML layout with context providers
│   ├── error.js                      # Global client error boundary
│   └── not-found.js                  # Accessible 404 page
├── components/                       # Modular React UI components
│   ├── ai-generator-submodal.js      # Contextual AI prompt & topic selector
│   ├── app-shell.js                  # Persistent responsive portal layout
│   ├── assessment-comments.js        # Trainee-trainer comment & grievance thread
│   ├── assignment-studio-modal.js    # Comprehensive quiz & test authoring suite
│   ├── aura-background.js            # Ambient canvas lighting shaders
│   ├── card-carousel.js              # Animated card deck carousel
│   ├── course-feedback-modal.js      # Multi-criteria course & trainer rating modal
│   ├── create-ai-assignment-modal.js # Slide-to-MCQ AI synthesis engine modal
│   ├── edit-assignment-modal.js      # Assessment parameter & question editor
│   ├── google-drive-viewer.js        # Inline Google Docs/Slides embedder
│   ├── grade-submissions-modal.js    # Manual grading & feedback dialogue
│   ├── hero-geometric.js             # Three.js 3D landing visualizer
│   ├── navbar.js                     # Authenticated topbar with profile & notifications
│   ├── sidebar.js                    # Role-aware collapsible navigation sidebar
│   ├── take-assessment-modal.js      # Full-screen timed MCQ test engine
│   └── upload-resource-modal.js      # S3/R2 presigned media upload handler
├── features/                         # Feature-level helper hooks & stores
│   ├── assessments/                  # Assessment state & submission dispatchers
│   ├── auth/                         # JWT token storage & session lifecycle
│   ├── courses/                      # Course data mutations & filters
│   ├── feedback/                     # Feedback submission services
│   ├── messages/                     # Real-time chat state management
│   ├── resources/                    # Presigned URL pipeline helpers
│   ├── subjects/                     # Subject lookup & taxonomy helpers
│   └── users/                        # User approval & role modification API calls
├── lib/                              # Core shared utilities
│   ├── api.js                        # Standardized fetch wrapper with JWT injection
│   └── utils.js                      # Classname merging and string formatters
├── public/                           # Static assets, logos, and illustrations
├── middleware.js                     # Edge route guard & session authentication
├── next.config.js                    # Next.js build configuration
├── tailwind.config.js                # Custom theme tokens, colors, breakpoints
└── package.json                      # Dependencies and scripts
```

---

## 🔒 Authentication & Role-Based Routing

The frontend implements client-side JWT token management combined with edge-level routing validation:

```
                  ┌───────────────────────────────┐
                  │ User Login (/login) via API   │
                  └──────────────┬────────────────┘
                                 │ Returns { token, user: { role, status } }
                                 ▼
                  ┌───────────────────────────────┐
                  │ Store Token in LocalStorage   │
                  │ Dispatch to /redirect         │
                  └──────────────┬────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │ (status == PENDING)   │                       │ (status == APPROVED)
         ▼                       ▼                       ▼
┌──────────────────┐   ┌───────────────────┐   ┌───────────────────┐
│ /pending Waiting │   │ TRAINEE Role:     │   │ TRAINER Role:     │
│ Screen           │   │ -> /trainee       │   │ -> /trainer       │
└──────────────────┘   └───────────────────┘   └───────────────────┘
                                                         │
                                                         ▼
                                               ┌───────────────────┐
                                               │ ADMIN Role:       │
                                               │ -> /admin         │
                                               └───────────────────┘
```

1. **`lib/api.js`:** Attaches `Authorization: Bearer <token>` to all outbound requests. On receiving an HTTP `401 Unauthorized`, it clears local session state and redirects to `/sign-in`.
2. **`middleware.js`:** Protects private route segments (`/trainee/*`, `/trainer/*`, `/admin/*`) from unauthorized access.

---

## ⚙️ Environment Configuration

Create a `.env.local` file in the root directory:

```bash
# Backend REST API Base URL
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080

# (Optional) Public CDN URL for static media
NEXT_PUBLIC_CDN_BASE_URL=https://pub-your-bucket-id.r2.dev
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js:** `>= 20.0.0`
- **npm:** `>= 10.0.0` or **pnpm / yarn**
- Running instance of `cap-conn-backend` (default `http://localhost:8080`)

### Installation & Local Run

1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/I-AM-A-PROGRAMER/capconn
   cd cap-conn-frontend
   npm install
   ```

2. Configure environment variables:
   ```bash
   cp .env.example .env.local
   ```

3. Start the Next.js development server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

To generate an optimized production bundle:
```bash
npm run build
npm run start
```

To run lint checks:
```bash
npm run lint
```

---

## 🧩 Key UI Modules & Modals

### 1. AI Question Generator Modal (`CreateAiAssignmentModal`)
- Accepts uploaded curriculum slides (`.pdf`, `.png`, `.jpg`).
- Dispatches image payloads to backend OpenAI vision endpoint.
- Populates question title, answer options, correct answer indices, and explanatory rationale automatically with instant preview and editing.

### 2. Assignment Studio Modal (`AssignmentStudioModal`)
- Comprehensive test builder supporting both timed **MCQ assessments** and **Document submission** assignments.
- Configurable evaluation mode: **Instant Scoring** (MCQs) vs **Manual Release** (Trainer-graded).

### 3. Presigned Cloud Storage Upload (`UploadResourceModal`)
- Fetches short-lived signed S3/R2 PUT URLs from backend.
- Uploads large video and document files directly to edge storage via XMLHttpRequest/Fetch with upload progress indicators.

---

## 🌐 API Integration Layer

All backend interactions are routed through `lib/api.js`:

```javascript
import { apiFetch } from "@/lib/api";

// Example: Fetch Enrolled Courses
export async function getMyCourses() {
  return await apiFetch("/enrollments/my");
}

// Example: Submit MCQ Assessment
export async function submitAssessment(assessmentId, answers) {
  return await apiFetch(`/assessments/${assessmentId}/submit`, {
    method: "POST",
    body: JSON.stringify({ answers }),
  });
}
```

---

## 🚢 Deployment Guide

### Deploying on Vercel
The repository includes pre-configured `vercel.json`:
1. Import repository into Vercel.
2. Set Environment Variable: `NEXT_PUBLIC_API_BASE_URL` to your production backend URL (e.g., `https://api.capconn.yourdomain.com`).
3. Deploy automatically on push to `main`.

### Deploying with Docker / PM2
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

EXPOSE 3000
CMD ["npm", "run", "start"]
```
