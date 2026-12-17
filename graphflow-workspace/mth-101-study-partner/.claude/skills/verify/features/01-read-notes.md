# Feature 1: Read Notes

**Surface:** Web Application
**Trigger:** User selects a subject and topic
**Expected Outcome:** Student views content and reading time is recorded

## Sub-features & Journey Steps
1. Load notes from IndexedDB
2. Render math‑friendly UI
3. Track reading time

## Seed & Preconditions (Isolated State)
- Start from a clean, isolated test account/seed state (never mutate human dev data) and trigger: *User selects a subject and topic*.

## How `/verify` Tests This Journey (Real Booted Runtime)
- **No Unit-Test Shortcut:** `/review` already ran `pnpm test` unit tests. Drive **Read Notes** through the **real booted runtime / headless E2E harness** defined in `.agents/skills/verify/SKILL.md` (creating the reusable journey script first if one does not exist yet).
- Assert observable end-to-end outcomes, reload/re-query persistence, and zero runtime/console/server errors:
  - [ ] Notes display correctly
  - [ ] Reading time persisted after close

## Edge Cases & Gotchas (Never Weaken Checks to Force Green)
- Missing note data
- Corrupt IndexedDB entry
