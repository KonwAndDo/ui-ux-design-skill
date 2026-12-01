# Design Critique, Real-Screenshot Verification, Accessibility, and Production Audit

Load this reference when reviewing an existing UI, verifying rendered screenshots, auditing code quality, or checking accessibility before delivery.

## 1. Three-Tier Ship Gates

Classify every defect by gate tier so critical issues never slip through while intentional creative decisions remain possible:

- **Tier 1 — The Floor (Never Ship Broken)**: WCAG AA contrast failures, missing keyboard/focus access, broken mobile layout or horizontal overflow, ungrounded/fabricated metrics or testimonials, broken interactive wiring, or ignored `prefers-reduced-motion`. Must be fixed before handoff.
- **Tier 2 — Reflex Gates (AI-Default Traps)**: Generic purple/beige templates, nested card-in-card layouts, decorative eyebrow kickers, emoji icons, or `scale(0)` / `ease-in` animations. Fix by default; may only be overruled if a written product/brand rationale is recorded.
- **Tier 3 — Finish Checks (Craft Polish)**: Optical radius concentricity, `text-wrap: balance`, `tabular-nums`, hover-vs-rest contrast delta, and microcopy tightening. Polish thoroughly without stalling delivery.

## 2. Hero-First, Real-Screenshot, and Fresh-Context Verification Loop

Never rely on code review alone—rendered pixels expose hierarchy, density, and alignment issues invisible in source code:

1. **Hero-First Cold Check (New Builds)**: Build and visually inspect the first viewport (`1440x900` and `390x844`) before constructing lower sections. Fix composition, typography scale, and contrast at the top first.
2. **Multi-Breakpoint Screenshot Pass**: When a browser/preview tool is available, capture and inspect real screenshots across mobile (`320px` / `390px`), tablet (`768px`), and desktop (`1024px` / `1440px`), including interactive states (hover, focus, open modal/drawer, empty/error states).
3. **Fresh-Context Review**: Critique the rendered page as an independent reviewer with zero attachment to how hard a section was to build. Check whether the primary intent is unmistakable within 2 seconds.
4. **Final Subtraction Pass**: Before sign-off, ask for every visible block, badge, divider, and line of copy: *"Does this help the user understand, decide, or complete the task?"* Remove everything that does not.

## 3. Five-Dimension Design Critique Framework

When asked to review a mockup, screenshot, Figma frame, or live interface, structure the critique around five sequential lenses:

1. **2-Second First Impression**: What is the page about, what is the primary action, and does the visual mood fit the Surface Mode and Business Domain?
2. **Usability**: Are user flows obvious, interactive affordances clear, forms friction-free, and all 6 states (empty/loading/error/success/undo/destructive) handled?
3. **Visual Hierarchy**: Does the eye move smoothly from primary focal point to secondary details without competing accents or clutter?
4. **Consistency**: Do spacing, radii, typography, icon stroke weights, and microcopy follow a single coherent system (`DESIGN.md` / tokens)?
5. **Accessibility**: Do contrast, touch targets, semantics, and keyboard/screen-reader paths hold up?

### Critique and Triage Rules

- **Lead with What Works Well (Protect What Works)**: Explicitly identify 2-3 strengths to preserve before listing issues.
- **Rate Slop Honestly**: Classify the screen as `Heavy Slop`, `Light Slop` (Polish Mode), or `No Slop` (stop after 2-3 small numeric suggestions) before recommending a redesign.
- **Match Stage to Depth**: Give directional/flow feedback on early concepts; give pixel, token, and edge-case feedback on near-final builds.
- **Pair Every Issue with Principle + Fix**: Name the exact location, cite the underlying UX/visual principle, and propose a concrete alternative.
- **Severity Labels**:
  - `P0 / Critical`: Blocks task completion, breaks accessibility, or causes severe layout failure.
  - `P1 / Major`: Hurts usability, clarity, or visual trust noticeably.
  - `P2 / Moderate`: Inconsistent polish, suboptimal hierarchy, or minor friction.
  - `P3 / Minor`: Micro-refinement opportunity.

## 4. Decision-Ready Review Record (Before Implementation)

For multi-state workflows, dashboards, or product redesigns, include a concise review record before code freezes:

- **Accepted Flow and States**: Primary user path (`queue -> detail -> action -> outcome`), empty/loading/error/undo/destructive states, and reversible actions.
- **Unresolved Assumptions / Open Risks**: Explicit list of unconfirmed business rules or edge cases kept separate from hard requirements.
- **Acceptance Checks**: Verifiable pass/fail criteria for QA and visual verification.

## 5. WCAG 2.1 AA (POUR) and APCA Accessibility Audit

Automated scanners catch only ~30% of accessibility defects. Always audit all four POUR pillars plus manual checks:

- **Perceivable**:
  - `1.1.1`: Meaningful `alt` text for informative images; empty `alt=""` for decorative visuals; `aria-hidden="true"` on decorative icons; `aria-label` on icon-only buttons.
  - `1.3.1`: Semantic HTML (`<header>`, `<nav>`, `<main>`, `<button>`, `<label for>`, hierarchical `<h1>–<h6>`) before reaching for ARIA; include a skip-to-main-content link on multi-section pages.
  - `1.4.3` & `1.4.11`: Text contrast `>= 4.5:1` (large text `>= 3:1`), UI controls and focus indicators `>= 3:1` (or APCA `Lc >= 60` for body). Never convey state by color alone.
- **Operable**:
  - `2.1.1`: Complete keyboard navigation (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Esc`, arrow keys in composite widgets). No keyboard traps.
  - `2.4.3` & `2.4.7`: Logical DOM focus order, `:focus-within` for compound controls, and unmistakable `:focus-visible` indicator not hidden by sticky headers (`scroll-margin-top`).
  - `2.5.5`: Touch targets `>= 44x44px` on mobile (`>= 24px` on desktop) with `>= 8px` gap. Drag/swipe gestures must have click/keyboard equivalents.
- **Understandable**:
  - `3.2.1`: Focusing an element must not trigger unexpected navigation or context change.
  - `3.3.1` & `3.3.2`: Clear visible labels (not placeholder-only inputs) and specific error descriptions linked via `aria-describedby`.
- **Robust**:
  - `4.1.2`: Every custom widget exposes accurate Name, Role, and Value; async status updates (toasts, validation) use `aria-live="polite"`.
- **Manual Stress Checks**:
  - Verify layout at `200%` browser zoom with zero clipped text or horizontal scroll.
  - Verify long names, unbroken URLs, multi-line badges/chips, and localized strings wrap or truncate safely (`min-w-0` on flex children).

## 6. Production UI Engineering Checklist

Run this fast pass on UI code before handoff:

- **Layout, Safe Areas & Overflow**: Zero horizontal overflow at `320px`, `390px`, `768px`, `1024px`, `1440px`; 4px spacing grid; flush left/right edges; `env(safe-area-inset-*)` on full-bleed mobile layouts; explicit `width`/`height` or `aspect-ratio` on media to keep CLS `< 0.1`.
- **Typography, Icons & Tokens**: No hardcoded stray Hex values bypassing tokens; single icon set at uniform size/stroke; `tabular-nums` on numerical tables; `text-wrap: balance/pretty`; distinct table row states (header, in-use, selected, focus); proper ellipsis `…`, curly quotes, and non-breaking spaces for units; CJK text free of fake italics and negative tracking.
- **Images, Motion & Performance**: Above-fold hero images use `fetchpriority="high"`, below-fold use `loading="lazy"`; no `transition: all`; no `scale(0)` entrances; CSS `prefers-reduced-motion` and GSAP `gsap.matchMedia()` handled; GSAP scoped with `useGSAP()`/`gsap.context().revert()` with zero CSS `transition-*` on GSAP targets; no synchronous layout reads inside render loops; `<video autoplay muted loop playsinline>` instead of heavy GIFs.
- **Forms, Hydration & Native Controls**: Mobile inputs `>= 16px`; paste allowed; submit enabled until click; `autocomplete`/`inputmode`/`spellcheck="false"` where appropriate; controlled inputs have `onChange` (or use `defaultValue`); SSR/client date rendering guarded against hydration mismatch; `Intl` formatting for dates/numbers; dark mode sets `color-scheme: dark` and explicit `<select>` colors; unsaved-changes prompt on destructive exit.

## 7. High-Signal Audit Output Formats

### Code Audit Format (Default for File Reviews)

Group findings by file, keep each line crisp and actionable, and mark clean files with `pass`:

```text
src/components/Navbar.tsx:42 [P0] icon button missing aria-label
src/components/Card.tsx:18 [P1] nested card + 1px border with wide shadow (pick one elevation signal)
src/styles/tokens.css:12 [P2] accent text contrast 2.8:1 on light surface (needs >= 4.5:1)
src/components/Footer.tsx - pass
```

### Motion / Interaction Refactor Format

When auditing or upgrading micro-interactions, summarize changes in a single scannable table:

```markdown
| Before | After | Why |
| :--- | :--- | :--- |
| `transition: all 0.3s ease-in` | `transition: transform 180ms cubic-bezier(0.23, 1, 0.32, 1)` | Avoids layout thrash and sluggish start |
| `scale(0)` popover open | `scale(0.95)` + `opacity: 0` from trigger origin | Anchors spatially and feels physically grounded |
```
