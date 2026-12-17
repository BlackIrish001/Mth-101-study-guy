# MTH 101 Study Partner — UI Rules

Mandatory composition, custom-control, loading-choreography, motion, and responsive rules for **MTH 101 Study Partner**. Sits above `ponytail` and external design skills in authority so approved UI foundations (shadcn/ui) stay consistent.

---

## 1. Screen Clarity & Reading Order
Every screen must immediately answer four questions:
1. *Where am I?* (clear workspace context without redundant breadcrumb clutter)
2. *What matters here?* (unmistakable visual hierarchy)
3. *What is the primary action?* (one clear primary CTA per view; secondary actions subordinated)
4. *What happens next?* (immediate `<16ms` visual feedback on every tap or click)

## 2. Anti-AI-Slop & Quiet Chrome Craft
Keep navigation, surfaces, borders, and copy quiet so real product content carries the screen:
- **4px Spacing Grid & Nested Radius Math:** Keep margins, paddings, and gaps on a 4px rhythm (no random one-off values like `mt-[13px]`). Compute nested radii cleanly (`innerRadius = outerRadius - padding`, minimum `4px`).
- **Quiet Surfaces & Hairlines:** Use stepped neutrals with subtle hairline borders (6–10% opacity) and **one** restrained brand accent. Never use hue gradients on surfaces, gradient text, glowing borders/cards, or decorative color blobs.
- **Icons & Crisp Copy:** Use one consistent line-icon set (one stroke weight, inheriting text color)—never raw emojis as UI icons. Use sentence-case labels (avoid wide-tracked ALL-CAPS everywhere), `tabular-nums` on numbers, and no exclamation marks, greeting headlines (`"Welcome back! 👋"`), or `"New ✨"` hype badges.

## 3. Custom Design-System Controls (Zero Browser/OS Defaults)
Build every interactive control to match `context/ui-tokens.md`:
- Replace native `<select>` / `<option>` dropdowns with custom accessible popover/sheet select components supporting keyboard `Escape`, outside-click close, and active checkmarks.
- Replace raw browser checkboxes, radios, `type="search"` clear widgets, and `window.alert()`/`confirm()` dialogs with themed design-system components.
- Set `color-scheme` per theme and style slim, unobtrusive scrollbars matching `--border`.

## 4. Loading Choreography, Skeletons & Interaction Physics
- **Persistent App Shell:** Keep already-mounted top headers and bottom navigation bars solid across route switches—**only** skeletonize the dynamic content region that is actually loading.
- **Layout-Accurate Shimmer Skeletons:** Match each route's real card/list/editor geometry so transitions happen with zero layout shift.
- **Animation Frequency & Physics:**
  - Never animate 100x/day keyboard-initiated actions (e.g., command palettes); keep interactive UI transitions **under `300ms`** (`100–160ms` for button press, `150–250ms` for dropdowns/popovers).
  - Use strong custom **`ease-out`** (`cubic-bezier(0.23, 1, 0.32, 1)`) for entrances/dropdowns—**never `ease-in`** (which feels sluggish).
  - **Never animate from `scale(0)`**—start entrances from `scale(0.95)` + `opacity: 0`. Make popovers origin-aware (`transform-origin` at trigger; modals stay centered).
  - Give pressable controls immediate feedback (`:active { transform: scale(0.97); }`). Specify exact transition properties (`transition-[transform,opacity]`, `transition-colors`)—never `transition-all`, never animate `width`/`height`, and honor `prefers-reduced-motion: reduce`.

## 5. Required Interactive States
- Keyboard navigation enabled
- Focus outlines visible
- Touch targets ≥ 44px

Every data-driven view or form must implement:
- `loading` (layout-matched shimmer skeletons or inline pending indicators)
- `empty` (plain-language explanation + single primary CTA)
- `populated` (clean truncation/wrapping for long titles, emails, and paths)
- `validation / error` (field-level actionable guidance + safe retry)
- `permission-limited` (graceful read-only or hidden controls backed by server-side auth)

## 6. Platform-True Responsive Ergonomics & Accessibility
- sm:640px
- md:768px
- lg:1024px
- **Native Mobile CSS Floor (Web & Mobile):**
  - Gate hover styles behind `@media (hover: hover) and (pointer: fine)` so touchscreens never get stuck hover states.
  - Set `-webkit-tap-highlight-color: transparent`, `touch-action: manipulation`, and `user-select: none` on interactive controls (never on body content).
  - Use `100dvh` for app shells/drawers and `100svh` for heroes; apply `viewport-fit=cover` + `env(safe-area-inset-*)`, `overscroll-behavior: none` on root, and `overscroll-behavior: contain` on scroll sheets.
  - Use fixed bottom navigation bars or bottom sheets (`>= 44px` touch targets, `>= 16px` mobile inputs to prevent iOS Safari zoom) rather than squeezing multi-item desktop navbars.
- ARIA labels for charts
- Contrast ≥ AA
- Screen‑reader friendly math markup

## 7. Reference Inspiration & Refinement Lifecycle
1. When the user provides inspiration URLs or brand references, run `/design-system` to write the **5-Line Product Direction** and codify tokens, custom controls, skeleton choreography, and motion physics before scaling screens.
2. Check `context/ui-registry.md` before creating a new shared UI primitive.
3. Build functional features first (`/architect` → `/graph` → `/review`), use `/ui-refine` for dedicated 5-pass polish, and record proven reusable patterns via `/imprint`.
