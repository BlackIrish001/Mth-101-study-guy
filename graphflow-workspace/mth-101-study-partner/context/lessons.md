# MTH 101 Study Partner — Confirmed Engineering Lessons

> **Living Ledger — Starts Empty on Day 0 (Managed by `/graph`, `/diagnose`, `/review` & `/remember rule`)**
>
> Captures reusable, evidence-backed lessons discovered when fixing real defects, failed verification loops, or repeated user corrections—backing the **Compounding Trust Ratchet** so **MTH 101 Study Partner** gets mechanically more reliable over time.

---

## Rules for Recording Lessons
1. **Encode in Structure First:** Whenever a mistake can be prevented mechanically (type/schema constraint, lint rule, shared wrapper primitive, or automated test), implement the structural guard **first** and cite it below. Use prose alone only when human judgment is genuinely required.
2. **Evidence Required:** Record lessons only from real defects, failed `/review` checks, environment gotchas, or explicit user corrections—keep speculative advice and chat transcripts out.
3. **Promote Global Rules to Owning Files:** Update `context/architecture.md`, `context/code-standards.md`, or `context/ui-rules.md` when a lesson changes permanent standards, and prune entries whose underlying code no longer exists.

## Entry Format

```markdown
### [Short Lesson Title]
- **Rule:** [Concrete positive rule or check to enforce]
- **Evidence:** [Exact bug, regression, or user correction that triggered this]
- **Structural Guard:** [Type, schema, lint rule, wrapper, or test file enforcing this—or "Judgment-only"]
- **Applies To:** [Specific files, routes, components, or provider integrations]
```

---

## Recorded Lessons

_No lessons recorded yet (Day 0 — pre-implementation)._
