# MTH 101 Study Partner — UI Tokens

Foundational visual primitives for **MTH 101 Study Partner**. Reference this single token source across screens so colors, contrast ratios, radii, and type scales stay unified.

> **Visual Identity Status:** `Starter Defaults (Unconfirmed)` — The colors and fonts below are clean starting defaults. Before building the first real UI screens, `/architect` will prompt you once to either run `/design-system` (with 1–3 inspiration links, screenshots, or brand colors) or confirm these starter defaults and switch this status to `Confirmed`.

```text
context/ui-tokens.md   → visual primitives & dual-theme contrast
context/ui-rules.md    → zero-native-control rules, skeleton choreography & motion
context/ui-registry.md → reusable patterns proven in implementation
```

---

## 1. Design Direction & Dual-Theme Contrast
Clean, math‑friendly, high contrast, accessible

- **Neutral-First Rule:** Keep operational surfaces clean and stepped (`slate`), using the primary brand accent (`#0f766e`) selectively for primary CTAs, active navigation, focus rings, and key status highlights.
- **High-Contrast Light & Dark Modes:** If supporting both dark and light themes, step the canvas background clearly apart from elevated card and popover surfaces, double border/input opacity in light mode, and maintain WCAG AA+ contrast on secondary/muted copy.
- **Component Foundation:** shadcn/ui

## 2. Color & Surface Tokens
- **Primary Brand Accent:** #0f766e
- **Neutral Surface Scale:** slate
- **Semantic / Status Accents:** #14b8a6

## 3. Typography & Operational Scale
- **Primary UI Sans:** Inter
- **Monospace (IDs, code, metrics, shortcuts):** JetBrains Mono

| Role | Size | Weight | Line Height |
|---|---:|---:|---:|
| Caption / Metadata | 12px | 400–500 | 16px |
| Compact Operational UI | 14px | 400–500 | 20px |
| Body | 16px | 400 | 24px |
| Section Subheading | 18px | 600 | 26px |
| Page Heading | 24–28px | 600–700 | 1.2 |
| Marketing / Hero Display | 36–52px | 700 | 1.08 |

## 4. Radius & Spacing Rhythm
- **Border Radius Scale:** 0.5rem
- Establish visual grouping with whitespace and alignment first before adding nested card borders.