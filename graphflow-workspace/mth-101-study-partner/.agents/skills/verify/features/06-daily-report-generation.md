# Feature 6: Daily Report Generation

**Surface:** Web Application
**Trigger:** End of local day (midnight)
**Expected Outcome:** Student sees a summary of the day

## Sub-features & Journey Steps
1. Aggregate daily activity
2. Compute rankings
3. Store report
4. Show on next open

## Seed & Preconditions (Isolated State)
- Start from a clean, isolated test account/seed state (never mutate human dev data) and trigger: *End of local day (midnight)*.

## How `/verify` Tests This Journey (Real Booted Runtime)
- **No Unit-Test Shortcut:** `/review` already ran `pnpm test` unit tests. Drive **Daily Report Generation** through the **real booted runtime / headless E2E harness** defined in `.agents/skills/verify/SKILL.md` (creating the reusable journey script first if one does not exist yet).
- Assert observable end-to-end outcomes, reload/re-query persistence, and zero runtime/console/server errors:
  - [ ] Report contains all 10 items
  - [ ] Rankings resolve ties deterministically

## Edge Cases & Gotchas (Never Weaken Checks to Force Green)
- No activity recorded
- Report generation failure
