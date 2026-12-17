# Feature 5: Streak Tracking

**Surface:** Web Application
**Trigger:** App opened on a new calendar day
**Expected Outcome:** Current and longest streak displayed

## Sub-features & Journey Steps
1. Check last active day
2. Increment or reset streak
3. Persist streak record

## Seed & Preconditions (Isolated State)
- Start from a clean, isolated test account/seed state (never mutate human dev data) and trigger: *App opened on a new calendar day*.

## How `/verify` Tests This Journey (Real Booted Runtime)
- **No Unit-Test Shortcut:** `/review` already ran `pnpm test` unit tests. Drive **Streak Tracking** through the **real booted runtime / headless E2E harness** defined in `.agents/skills/verify/SKILL.md` (creating the reusable journey script first if one does not exist yet).
- Assert observable end-to-end outcomes, reload/re-query persistence, and zero runtime/console/server errors:
  - [ ] Streak increments only on active days
  - [ ] Longest streak never decreases

## Edge Cases & Gotchas (Never Weaken Checks to Force Green)
- Device clock change
- Midnight close without activity
