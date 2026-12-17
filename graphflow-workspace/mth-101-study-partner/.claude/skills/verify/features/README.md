# MTH 101 Study Partner — Real-App Feature Verification Map

Automatically kept in sync whenever you run `/verify`. Each file defines a real user-facing journey, how to prove it against the **real booted runtime**, and edge-case gotchas.

## How `/verify` Runs
- **Default (Fast Terminal Runtime Proof):** Drives the **real booted app / headless E2E runner** via terminal commands (Playwright CLI, Maestro CLI, real HTTP/IPC/binary scripts) for full runtime proof at near-zero AI credit cost.
- **Visual Walkthrough (On Request):** If you say *"open it in the browser/window so I can watch"*, `/verify` launches the live web application for visual inspection.

## Mapped Features
- [`01-read-notes.md`](./01-read-notes.md) — **Read Notes**
- [`02-subject-examination.md`](./02-subject-examination.md) — **Subject Examination**
- [`03-general-examination.md`](./03-general-examination.md) — **General Examination**
- [`04-energy-accumulation.md`](./04-energy-accumulation.md) — **Energy Accumulation**
- [`05-streak-tracking.md`](./05-streak-tracking.md) — **Streak Tracking**
- [`06-daily-report-generation.md`](./06-daily-report-generation.md) — **Daily Report Generation**
