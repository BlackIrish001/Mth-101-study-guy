# Feature 3: General Examination

**Surface:** Web Application
**Trigger:** Student chooses general exam
**Expected Outcome:** Mixed‑subject exam graded and stored

## Sub-features & Journey Steps
1. Select 100 questions across subjects
2. Rotate 34/33 distribution
3. Shuffle
4. Run exam flow

## Seed & Preconditions (Isolated State)
- Start from a clean, isolated test account/seed state (never mutate human dev data) and trigger: *Student chooses general exam*.

## How `/verify` Tests This Journey (Real Booted Runtime)
- **No Unit-Test Shortcut:** `/review` already ran `pnpm test` unit tests. Drive **General Examination** through the **real booted runtime / headless E2E harness** defined in `.agents/skills/verify/SKILL.md` (creating the reusable journey script first if one does not exist yet).
- Assert observable end-to-end outcomes, reload/re-query persistence, and zero runtime/console/server errors:
  - [ ] Subject distribution follows 34/33 rule
  - [ ] No duplicate questions

## Edge Cases & Gotchas (Never Weaken Checks to Force Green)
- Uneven subject pool
- Randomizer bias
