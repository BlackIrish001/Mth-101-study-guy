# MTH 101 Study Partner — Project Overview

> **Offline‑first mobile‑friendly study companion for MTH 101**

This document owns durable product meaning, roles, business rules, observable workflows, edge cases, and scope boundaries. It scales dynamically to preserve every requirement in your specification. Full verbatim product wording, granular field lists, pricing, and locked discovery Q&A live in `context/source-spec.md` (consult selectively during `/architect` blueprinting or milestone `/review` rather than every routine turn). Feature-level implementation tasks belong in approved blueprints under `context/blueprints/`.

---

## 1. Product Purpose
A PWA that lets students read notes, take exams, track performance, earn energy, and view streaks without any internet connection.

## 2. Problem Statement
Students need a reliable, fully offline study tool for a single mathematics course.

## 3. Target Users & Roles
### Student
Learner of MTH 101 seeking self‑paced study.

**Primary Goals:**
- Read notes
- Take exams
- Track progress
- Earn energy

## 4. Core Product Workflows & Observable Acceptance Contracts
### 1. Read Notes
- **Trigger:** User selects a subject and topic
- **Steps:**
  1. Load notes from IndexedDB
  2. Render math‑friendly UI
  3. Track reading time
- **Expected Outcome:** Student views content and reading time is recorded
- **Observable Edge & Failure Cases:**
  - Missing note data
  - Corrupt IndexedDB entry
- **Testable Acceptance Checks:**
  - [ ] Notes display correctly
  - [ ] Reading time persisted after close

### 2. Subject Examination
- **Trigger:** Student starts a subject exam
- **Steps:**
  1. Select 50 random questions
  2. Shuffle options
  3. Present one at a time
  4. Record answers
  5. Timer expires or manual submit
- **Expected Outcome:** Exam is auto‑graded and results stored
- **Observable Edge & Failure Cases:**
  - Timer loss on background
  - Duplicate submission
- **Testable Acceptance Checks:**
  - [ ] Exactly 50 questions shown
  - [ ] Score matches answer key
  - [ ] Energy transaction recorded

### 3. General Examination
- **Trigger:** Student chooses general exam
- **Steps:**
  1. Select 100 questions across subjects
  2. Rotate 34/33 distribution
  3. Shuffle
  4. Run exam flow
- **Expected Outcome:** Mixed‑subject exam graded and stored
- **Observable Edge & Failure Cases:**
  - Uneven subject pool
  - Randomizer bias
- **Testable Acceptance Checks:**
  - [ ] Subject distribution follows 34/33 rule
  - [ ] No duplicate questions

### 4. Energy Accumulation
- **Trigger:** Active usage or exam completion
- **Steps:**
  1. Track foreground minutes
  2. Add 0.1 point per minute
  3. Add exam reward per formula
  4. Persist transaction
- **Expected Outcome:** Student's energy balance updates
- **Observable Edge & Failure Cases:**
  - App closed mid‑minute
  - Multiple exam submissions
- **Testable Acceptance Checks:**
  - [ ] Energy matches calculated value
  - [ ] No duplicate rewards

### 5. Streak Tracking
- **Trigger:** App opened on a new calendar day
- **Steps:**
  1. Check last active day
  2. Increment or reset streak
  3. Persist streak record
- **Expected Outcome:** Current and longest streak displayed
- **Observable Edge & Failure Cases:**
  - Device clock change
  - Midnight close without activity
- **Testable Acceptance Checks:**
  - [ ] Streak increments only on active days
  - [ ] Longest streak never decreases

### 6. Daily Report Generation
- **Trigger:** End of local day (midnight)
- **Steps:**
  1. Aggregate daily activity
  2. Compute rankings
  3. Store report
  4. Show on next open
- **Expected Outcome:** Student sees a summary of the day
- **Observable Edge & Failure Cases:**
  - No activity recorded
  - Report generation failure
- **Testable Acceptance Checks:**
  - [ ] Report contains all 10 items
  - [ ] Rankings resolve ties deterministically

## 5. Domain & Business Rules
- All data stays on device; no network calls after installation.
- Dexie.js IndexedDB is the sole persistence layer.
- Energy earned = (5 + bonus) / attempt number.
- Active usage counts only foreground minutes.
- Streak resets on any calendar day without activity.
- Quotes rotate daily and never repeat the immediate previous quote.

## 6. Explicit Assumptions & Open Questions (Confirm Before Locking In)
- Device provides reliable local storage quota.
- User's system clock remains accurate.
- Math notation rendering works with built‑in CSS/HTML.
- No need for multi‑user accounts.

## 7. Scope Boundaries

### In Scope (v1)
- PWA scaffolding with service worker
- IndexedDB via Dexie.js
- Shadcn/ui + Tailwind styling
- Subject pages with notes
- Subject and general exams
- Automatic grading and explanations
- Energy system with time‑based and exam rewards
- Streak tracking and calendar view
- Daily report with rankings
- Performance dashboard with Victory charts
- Motivational quote rotation

### Explicit Non-Goals (Out of Scope for v1)
- Online sync or cloud backup
- Social features or leaderboards
- Subscription or payment handling
- Support for other courses

> Do not invent product features outside the approved scope above without an explicit user decision.
