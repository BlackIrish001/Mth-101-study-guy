# MTH 101 Study Partner — Library & Provider Guidance

Answers what external libraries and providers **MTH 101 Study Partner** uses, and what rules apply when integrating or adding dependencies.

---

## 1. Approved Stack Packages

| Package | Role in Project | Documentation Reference |
|---|---|---|
| `next` | React framework with routing | https://nextjs.org/docs |
| `react` | UI library | https://react.dev |
| `react-dom` | DOM rendering for React | https://react.dev/reference/react-dom |
| `dexie` | IndexedDB wrapper | https://dexie.org/docs |
| `tailwindcss` | Utility‑first CSS | https://tailwindcss.com/docs |
| `shadcn-ui` | Accessible component library | https://ui.shadcn.com/docs |
| `victory` | Offline charting library | https://formidable.com/open-source/victory/docs |
| `zod` | Runtime schema validation at every API and form boundary | https://zod.dev |

> **Verify Before Installing (Self-Healing Rule):** Treat the package names above as **suggested starting packages**, not unverified literals. Before installing any package for the first time (Phase 1 scaffold or any new integration), check the live package registry or official documentation to confirm the exact current official package name, install command, and recommended setup. If a package was renamed, deprecated, or replaced by a newer official SDK, install the current official package and update this table in `context/library-docs.md` in the same task. Do not swap core vendor/stack choices (e.g., database, auth, or hosting provider) without an explicit user decision.

## 2. Provider Adapter Boundaries
- Keep database, auth, and any third-party SDK calls behind clean service modules so swapping a provider never forces a domain or UI rewrite.

## 3. Companion Agent Skills

| Skill | Install Command | Purpose |
|---|---|---|
| **Graphify** | `npx skills add safishamsi/graphify` | Zero-credit AST knowledge graph |
| **Ponytail** | `npx skills add DietrichGebert/ponytail` | Feature behavior memory |

## 4. Dependency Policy (Before Adding Any Package)
1. Check whether the language standard library or an already-installed package solves the problem cleanly.
2. Confirm the dependency is genuinely necessary (never add packages for trivial 10-line helpers).
3. Verify compatibility with **Next.js (App Router)** and current stable release docs.
4. Surface new production dependencies in the `/architect` blueprint for approval before installing.

## 5. Version & Documentation Accuracy Policy
- Do **not** copy outdated API signatures, config flags, legacy filenames, or package versions from old tutorials or unverified model memory.
- When an implementation depends on external SDK behavior or framework conventions, verify against the installed package types/docs or current official documentation first.
- Whenever you discover an outdated package name, config filename, or framework convention in `context/library-docs.md`, `context/architecture.md`, or `context/build-plan.md`, heal the owning `context/` file in the same wave so future agent turns stay current.
