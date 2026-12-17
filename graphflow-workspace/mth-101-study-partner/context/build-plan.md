# MTH 101 Study Partner — Build Plan

This file records the **intended** delivery sequence across all project milestones. Actual verified progress belongs exclusively in `context/progress-tracker.md`.

> **Important Rule:** Future phase descriptions in this file are **not** line-by-line implementation specifications. Start each phase via `/graph` (which invokes `/architect` to produce an approved blueprint in `context/blueprints/`, coordinates task execution, and runs `/review`).

> **Day-0 Graphify Bootstrap:** Because this repository starts with zero application source files, **Phase 1** must run initial zero-credit Graphify AST indexing (`graphify update .`) right after scaffolding the first source files so `graphify-out/graph.json` exists for all subsequent work.

---

## Delivery Sequence Overview

| Phase | Milestone | Prerequisites | Intended Outcome | Initial Status |
|---|---|---|---|---|
| **1** (`phase-1`) | **Project Scaffold & Offline Foundations** | — | Create PWA skeleton, Dexie DB, service worker, and initial graph index. | Planned |
| **2** (`phase-2`) | **UI Core & Navigation** | `phase-1` | Implement Home, Subjects, Tests, Performance, Profile pages with shadcn/ui. | Planned |
| **3** (`phase-3`) | **Exam Engine & Scoring** | `phase-2` | Build subject/general exam flow, auto‑grading, energy reward calculation. | Planned |
| **4** (`phase-4`) | **Analytics, Streaks & Reporting** | `phase-3` | Add streak tracking, daily report generation, performance dashboards with Victory charts. | Planned |
| **5** (`phase-5`) | **Final Polish & Offline Validation** | `phase-4` | Validate full offline operation, improve accessibility, add linting and type checks. | Planned |

---

## Standard Phase Delivery Checklist

Every phase and feature must satisfy this checklist before passing `/review`:
- [ ] **Domain & Data Truthfulness:** Metrics, statuses, and responses reflect real persisted state—never synthetic placeholders or hardcoded pass values.
- [ ] **Server-Side Authorization:** Every private query and mutation enforces identity and ownership/role scope on the server.
- [ ] **Complete UI States:** Loading, empty, populated, validation, and recoverable error states work cleanly without layout shift.
- [ ] **Responsive & Accessible:** Verified across mobile and desktop viewports with keyboard navigation and semantic labels.
- [ ] **Technical & Graphify Verification:** Required commands in `context/code-standards.md` pass cleanly and `graphify update .` reflects the new code.

---

## Detailed Milestone Scope

### Phase 1 — Project Scaffold & Offline Foundations (`phase-1`)
- **Goal:** Create PWA skeleton, Dexie DB, service worker, and initial graph index.
- **Intended Deliverables:**
  - Next.js app initialized
  - Dexie schema defined
  - service-worker.ts added
  - graphify-out/graph.json generated
- **Phase Acceptance Criteria:**
  - [ ] pnpm dev runs without errors
  - [ ] IndexedDB opens
  - [ ] service worker registers
- **Verification Gate:** pnpm test

### Phase 2 — UI Core & Navigation (`phase-2`)
- **Depends On:** `phase-1`
- **Goal:** Implement Home, Subjects, Tests, Performance, Profile pages with shadcn/ui.
- **Intended Deliverables:**
  - Responsive layout
  - Tailwind config
  - Quote rotation logic
  - Navigation bar
- **Phase Acceptance Criteria:**
  - [ ] All five sections reachable
  - [ ] Quotes change daily
  - [ ] Tailwind styles applied
- **Verification Gate:** pnpm test

### Phase 3 — Exam Engine & Scoring (`phase-3`)
- **Depends On:** `phase-2`
- **Goal:** Build subject/general exam flow, auto‑grading, energy reward calculation.
- **Intended Deliverables:**
  - Question selector
  - Timer component
  - Result page
  - EnergyTransaction records
- **Phase Acceptance Criteria:**
  - [ ] Exam length matches spec
  - [ ] Score matches answer key
  - [ ] Energy follows formula
- **Verification Gate:** pnpm test

### Phase 4 — Analytics, Streaks & Reporting (`phase-4`)
- **Depends On:** `phase-3`
- **Goal:** Add streak tracking, daily report generation, performance dashboards with Victory charts.
- **Intended Deliverables:**
  - Streak UI
  - DailyReport storage
  - Performance line chart
  - Subject comparison chart
- **Phase Acceptance Criteria:**
  - [ ] Streak increments correctly
  - [ ] Report shows 10 items
  - [ ] Charts render with real data
- **Verification Gate:** pnpm test

### Phase 5 — Final Polish & Offline Validation (`phase-5`)
- **Depends On:** `phase-4`
- **Goal:** Validate full offline operation, improve accessibility, add linting and type checks.
- **Intended Deliverables:**
  - Accessibility audit passed
  - pnpm lint clean
  - pnpm tsc no errors
  - PWA manifest verified
- **Phase Acceptance Criteria:**
  - [ ] App works without network
  - [ ] All lint rules pass
  - [ ] TypeScript passes
- **Verification Gate:** pnpm lint && pnpm tsc --noEmit && pnpm test
