# Feature 4: Energy Accumulation

**Surface:** Web Application
**Trigger:** Active usage or exam completion
**Expected Outcome:** Student's energy balance updates

## Sub-features & Journey Steps
1. Track foreground minutes
2. Add 0.1 point per minute
3. Add exam reward per formula
4. Persist transaction

## Seed & Preconditions (Isolated State)
- Start from a clean, isolated test account/seed state (never mutate human dev data) and trigger: *Active usage or exam completion*.

## How `/verify` Tests This Journey (Real Booted Runtime)
- **No Unit-Test Shortcut:** `/review` already ran `pnpm test` unit tests. Drive **Energy Accumulation** through the **real booted runtime / headless E2E harness** defined in `.agents/skills/verify/SKILL.md` (creating the reusable journey script first if one does not exist yet).
- Assert observable end-to-end outcomes, reload/re-query persistence, and zero runtime/console/server errors:
  - [ ] Energy matches calculated value
  - [ ] No duplicate rewards

## Edge Cases & Gotchas (Never Weaken Checks to Force Green)
- App closed mid‑minute
- Multiple exam submissions
