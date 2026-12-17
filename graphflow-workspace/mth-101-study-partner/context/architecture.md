# MTH 101 Study Partner — Architecture

This document defines structural boundaries, data ownership, workspace/authorization rules, shared-resource contention zones, and critical invariants. Exact package notes live in `context/library-docs.md`; feature-specific designs belong in `context/blueprints/`.

---

## 1. Selected Stack

| Layer | Choice |
|---|---|
| Language | TypeScript |
| Framework | Next.js (App Router) |
| UI & Styling | TailwindCSS + shadcn/ui |
| Database | IndexedDB (Dexie.js) |
| Authentication | None (local single‑user) |
| Hosting / Deployment | Static PWA deployable to any web host |

## 2. Architectural Style & Directory Ownership

**Style:** Modular monolith (client‑side only)

Single‑page PWA with modular client‑side layers.

**Preferred Module Layout:**
- `src/app/ (Next.js routes)`
- `src/components/ (UI components)`
- `src/lib/ (Dexie db, utilities)`
- `src/data/ (static notes & question banks)`
- `public/ (static assets, service worker)`

> **Starting Convention (Verify Before Scaffolding):** Treat suggested folder paths, entrypoints, and config filenames as starting guidance rather than rigid literals. Before scaffolding Phase 1 or wiring a new integration, verify the current official conventions of **Next.js (App Router)** (router/layout structure, config files, and SDK setup). If the official ecosystem has moved to a newer standard, adopt the current official convention and update `context/architecture.md` in the same task.

Business rules, state transitions, and authorization checks belong in domain/feature services—never primarily inside UI components or raw transport handlers.

## 3. Workspace, Identity & Authorization Model

Local single‑user workspace; no authentication required.

- Never treat hidden buttons, client-side route guards, or client role flags as security enforcement.
- Where multi-user, organization, or role-scoped data exists, scope every read and write explicitly on the server (`authenticated user_id` alone does not grant cross-tenant or cross-role access).

## 4. System Boundaries
### Client UI
- **Responsibility:** Render screens and capture interactions
- **Owns Data:** User preferences, Transient UI state
- **Forbidden Dependencies:** Remote APIs

### Local Storage
- **Responsibility:** Persist notes, exams, energy, streaks
- **Owns Data:** All app data
- **Forbidden Dependencies:** Network requests

## 5. Core Data Model & Ownership
### UserProfile
- **Purpose:** Stores energy balance, streaks, settings
- **Key Fields:** `id`
- **Ownership & Access Rule:** Owned by Local Storage

### Subject
- **Purpose:** Metadata for each of the three subjects
- **Key Fields:** `slug`
- **Ownership & Access Rule:** Owned by Local Storage

### Note
- **Purpose:** Lecture content linked to a subject
- **Key Fields:** `subjectSlug`, `topicId`
- **Ownership & Access Rule:** Owned by Local Storage

### Question
- **Purpose:** Exam question with options and answer key
- **Key Fields:** `id`
- **Ownership & Access Rule:** Owned by Local Storage

### ExamResult
- **Purpose:** Result of a completed exam
- **Key Fields:** `examId`, `timestamp`
- **Ownership & Access Rule:** Owned by Local Storage

### EnergyTransaction
- **Purpose:** Record of energy earned or spent
- **Key Fields:** `txId`, `timestamp`
- **Ownership & Access Rule:** Owned by Local Storage

### StreakRecord
- **Purpose:** Daily usage record for streak calculation
- **Key Fields:** `date`
- **Ownership & Access Rule:** Owned by Local Storage

### DailyReport
- **Purpose:** Aggregated statistics for a calendar day
- **Key Fields:** `date`
- **Ownership & Access Rule:** Owned by Local Storage

### Quote
- **Purpose:** Motivational quote displayed on home
- **Key Fields:** `index`
- **Ownership & Access Rule:** Static, read‑only

## 6. Security & Data Integrity Invariants
- No external network requests after initial load.
- All data remains in IndexedDB; never uploaded.
- Service worker caches only static assets.

## 7. External Provider Boundaries
- Core stack providers only in v1. Any future external provider (billing, email, SMS, AI) must sit behind a project-owned service adapter.

## 8. Shared-Resource & Parallel Contention Hotspots
When `/graph` schedules parallel tasks, two workers must **never** concurrently modify these shared resources without settling interfaces first or sequencing execution:
- src/lib/dexie.ts
- src/lib/energy.ts
- src/components/ExamEngine.tsx
