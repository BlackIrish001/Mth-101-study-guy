# Feature 2: Subject Examination

**Surface:** Web Application
**Trigger:** Student starts a subject exam
**Expected Outcome:** Exam is auto‑graded and results stored

## Sub-features & Journey Steps
1. Select 50 random questions
2. Shuffle options
3. Present one at a time
4. Record answers
5. Timer expires or manual submit

## Seed & Preconditions (Isolated State)
- Start from a clean, isolated test account/seed state (never mutate human dev data) and trigger: *Student starts a subject exam*.

## How `/verify` Tests This Journey (Real Booted Runtime)
- **No Unit-Test Shortcut:** `/review` already ran `pnpm test` unit tests. Drive **Subject Examination** through the **real booted runtime / headless E2E harness** defined in `.agents/skills/verify/SKILL.md` (creating the reusable journey script first if one does not exist yet).
- Assert observable end-to-end outcomes, reload/re-query persistence, and zero runtime/console/server errors:
  - [ ] Exactly 50 questions shown
  - [ ] Score matches answer key
  - [ ] Energy transaction recorded

## Edge Cases & Gotchas (Never Weaken Checks to Force Green)
- Timer loss on background
- Duplicate submission
