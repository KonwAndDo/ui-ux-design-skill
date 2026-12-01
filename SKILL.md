---
name: ui-ux-design-master
description: Comprehensive UI/UX design, design direction exploration, design system architecture, visual craft, CJK/Latin typography, motion engineering, complete UI states, and screenshot-backed design audit skill synthesizing top open-source design standards. Use whenever the user asks to design or redesign a web app, landing page, dashboard, mobile UI, or component library; compare multiple visual directions; unslop or polish an AI-generated interface; establish a design system (`PRODUCT.md` / `DESIGN.md`) or W3C DTCG design tokens; improve typography, color, layout, micro-interactions, or empty/loading/error states; or run a UX critique, WCAG accessibility review, or production UI engineering audit. 适用于界面设计、UI/UX 设计、多方向探索对比、去 AI 味红线改版、设计系统、Design Token、中英混排与视觉动效打磨、完整交互状态设计、设计评审及无障碍审计。
---

# UI/UX Design Master

A unified, production-grade design skill combining surface/domain routing, concrete design north-star & aesthetic anchors, 3-direction comparison, decision-ready product handoff, anti-AI-template calibration, ordered 9-pass redline polishing, safe legacy renovation, OKLCH and W3C DTCG tokens, CJK/Latin typography, CSS + GSAP tiered motion engineering, full UI state coverage, and real-screenshot fresh-context auditing.

## When to Use

- Designing a new web page, product interface, dashboard, portfolio, or component system from scratch
- Exploring and comparing 3 genuinely distinct visual directions side by side before committing
- Unslopping, polishing, or safely renovating an existing UI without breaking business logic
- Defining or extracting a reusable design system (`PRODUCT.md` / `DESIGN.md`) and W3C DTCG / CSS custom property tokens
- Tuning typography (including CJK/Latin mixed scripts), color contrast, spacing rhythm, microcopy, full interactive states, or motion
- Conducting a structured Design Critique, real-screenshot verification, WCAG 2.1 AA / APCA accessibility review, or code-level UI audit

## Progressive Reference Loading

Keep context lean by loading only the reference file needed for the current stage:

- Read `references/direction-and-systems.md` when establishing a visual north star, choosing an aesthetic anchor, building a 3-direction comparison, executing precision design verbs, renovating a legacy UI, or scaling across multiple pages.
- Read `references/visual-craft-and-tokens.md` before finalizing spacing, colors, icons, typography (including CJK), real visuals/content rules, microcopy, or W3C DTCG design tokens.
- Read `references/motion-and-interactions.md` before writing transitions, animations, forms, overlays, gestures, or complete UI states (empty, loading, error, success, undo, destructive).
- Read `references/critique-and-audit.md` when running Hero-first or real-screenshot verification, fresh-context reviews, subtraction passes, accessibility checks, or pre-delivery code audits.

## Step 1: Pre-Flight Context, Surface Routing, and Slop Triage

Before touching colors, fonts, or code, inspect the existing repo (framework, fonts, tokens, `PRODUCT.md`, `DESIGN.md`) and lock routing decisions so ambition and scope match the product.

### 1.1 Choose the Surface Mode (Per Page, Not Per Product)

- **Persuade** (marketing, landing, launch pages): Bold hierarchy, narrative pacing, high visual distinctiveness.
- **Operate** (SaaS apps, dashboards, admin tools): Scan efficiency, quiet chrome, predictable density, fast task completion. Screen one starts with content and controls, not a marketing hero.
- **Read** (docs, articles, editorial): Reading comfort, 45-75ch Latin measure (30-42 CJK chars), calm contrast, zero visual noise.
- **Experience** (portfolios, showcases, galleries): The work is the hero; interface chrome recedes.

### 1.2 Classify the Business Domain

- **Technical / Interactive** (`software`, `gaming`, `tech` hardware): Dark heroes, subtle shaders, and interactive UI demos are permitted when purposeful. For software, show real working HTML UI states rather than generic fake metric cards.
- **Physical / Commercial** (`product`, `service`, `place` such as cafes, hotels, clinics, studios): Avoid dark cyberpunk themes, glowing gradients, and WebGL gimmicks. Lead with authentic photography, flat tactile surfaces, and editorial typography.

### 1.3 Set the Three Design Dials (1 to 10)

- **Variance** (1 = classic structured grid, 10 = expressive asymmetric or bento layout)
- **Motion** (1 = instant/minimal micro-feedback, 10 = choreographed entrance and spatial transitions)
- **Density** (1 = generous 24-96px editorial breathing room, 10 = compact 8-32px high-density data workspace)

### 1.4 Triage Existing Screens Before Editing (Anti-Over-Redesign)

When improving an existing UI, separate **Audit (diagnosis)** from **Refine (controlled change)** and honestly rate the screen first:

- **Heavy Slop** (widespread issues across color, type, icons, spacing, and copy): Run the full direction, safe renovation, and 9-pass refactor below.
- **Light Slop** (mostly well-designed with a few leftover AI tells): Run **Polish Mode**. Protect what works, keep the existing brand palette/type/layout, fix only audited issues, and list larger redesign ideas as optional suggestions.
- **No Slop** (already coherent and crafted): Say so plainly. Offer at most 2-3 small numeric refinements and stop unless the user asks to apply them. Never change a good screen just to make it look different.

### 1.5 Pre-Flight Material Check (Never Fabricate Reality)

- Ask once for missing real assets: product screenshots, authentic photography, real metrics, or verified testimonials.
- Never invent fake customer quotes, bogus revenue numbers, fake logos, or fabricated case studies to fill sections. If real imagery is unavailable, leave a clean sized surface block with zero placeholder text and document the missing asset in handoff.

## Step 2: North Star, Direction Exploration, and Decision-Ready Handoff

Separate product judgment from code generation. Complete a compact plan before writing implementation code:

1. **Set a Concrete North Star and Aesthetic Anchor**:
   - Name the product category, study what makes 2-3 strong peers work (and what to break away from), and ground the direction in a tangible material, setting, or adjacent craft (not vague adjectives like "clean" or "modern").
   - Pick or define an **Aesthetic Anchor** (see `references/direction-and-systems.md`) that locks palette, typography, surface texture, and border language so implementation cannot drift back to generic defaults.
   - When the user wants to explore options, build a **3-Direction Side-by-Side Comparison** where any two directions share at most 1 trait across layout, typography, color, and key visual.

2. **Lock the Decision-Ready Brief**:
   - Name the core user decision flow (for example, `queue -> detail -> action -> outcome`), all 6 UI states (`empty`, `loading`, `error`, `success`, `undo`, `destructive`), and concrete acceptance checks.
   - Keep **unresolved assumptions / open risks** explicit and separate from confirmed requirements so code does not silently harden guesswork.
   - Define 4-6 named color tokens (prefer OKLCH with Hex fallback) by semantic role (`canvas`, `surface`, `ink`, `muted`, `accent`, `border`), 1-2 contrasting font families, and a brief wireframe.
   - Persist project context in `PRODUCT.md` and visual rules in `DESIGN.md` (with per-page overrides for multi-page apps) so cross-session edits stay consistent.

3. **Run Anti-Default Calibration Against the Brief**:
   - Ask: "If someone gave me a different brief in the same industry, would this plan look identical?"
   - Actively reject common AI visual fingerprints:
     - Warm beige (`#F4F1EA`) + high-contrast serif + terracotta (`#D97757`) template
     - Near-black background + neon acid green or default purple/lavender (`violet`/`indigo`) gradients, glows, or gradient text
     - Uniform rounded SaaS card grids with soft gray shadows (`rgba(0,0,0,.1)`) and nested cards inside cards
     - Uppercase wide-tracked eyebrow/kicker labels stacked above every section heading
     - Decorative `01 / 02 / 03` numbering on non-sequential items, middot metadata chains (`A · B · C`), trailing `->` arrows on every link, or single-word color/italic highlights inside headlines
     - Generic emoji icons, `"New"` sparkle badges, pulsing blobs, or hand-drawn faux brand logos
   - State explicitly what default choice you rejected and why the replacement fits this specific product.

4. **Put Richness in Content, Keep Chrome Quiet**:
   - Spend boldness on 1-2 memorable content or interaction moments (a real product preview, a bespoke chart, or a tactile confirmation); keep surrounding chrome quiet.
   - Declare elevation once (either a crisp hairline border OR a layered shadow, never a muddy border plus wide blurred shadow).

## Step 3: Ordered 9-Pass Redline Execution and Precision Design Verbs

For full screen builds or heavy unslopping, build and verify the **Hero / First Viewport** first before expanding the rest of the page, then work layer by layer in strict order so later edits do not break earlier alignment:

1. **Spacing**: Lock all margins, paddings, gaps, and heights onto a 4px grid (2px allowed only inside compact controls). Match heights/gaps across sibling rows and measure sidebars carefully (rows 32-36px tall, 2-4px gap).
2. **Color**: One tinted neutral ramp, three text roles (`primary`, `secondary`, `muted`), one contrast-checked accent. Zero hue gradients, glows, or colored shadows.
3. **Icons**: Replace every UI emoji with one consistent line icon set (16px or 18px, 1.5 stroke), inheriting text role color inside a fixed-width icon box so labels align cleanly.
4. **Copy**: Remove exclamation marks, greeting headlines ("Welcome back!"), trailing periods on short labels, and unverified hype. Match action and confirmation verbs (`Publish` -> `Published`).
5. **Type**: Pick characterful fonts, stick to weights 400-600 for UI, ban uppercase wide-tracked labels, italics in UI chrome (and all CJK italics), and negative tracking on small or CJK text.
6. **Layout**: Compose the first viewport as a complete whole with zero dead empty bands, flush outer edges, and max 2 container nesting levels.
7. **Details**: Ensure concentric nested radii, consistent button heights/radii, and clearly distinct table row states (header, resting, active/in-use, selected, keyboard focus).
8. **Visuals**: Show real product UI or one clear focal scene explainable in one sentence. Never ship placeholder boxes with text inside.
9. **Motion & States**: Apply frequency-aware physics curves, micro-interactions, and all 6 interactive states last.

For targeted single-axis iteration on an existing build, route directly to the playbooks in `references/direction-and-systems.md` for: `bolder`, `quieter`, `distill`, `typeset`, `colorize`, `layout`, `animate`, `clarify`, or `harden`. For existing production apps, follow the 3-step non-breaking renovation flow (tidy noise -> upgrade layout -> rework flow).

## Step 4: Enforce the 10-Level Priority Hierarchy and Three-Tier Gates

When trade-offs arise, resolve conflicts strictly in this priority order (highest first):

1. **Accessibility (CRITICAL)**: WCAG 2.1 AA / APCA contrast, semantic HTML, visible `:focus-visible` rings, keyboard operability, no color-only status.
2. **Touch and Interaction (CRITICAL)**: Mobile tap targets >= 44x44px (desktop >= 24px), >= 8px spacing between targets, never block paste, real `<a href>` navigation.
3. **Performance (HIGH)**: CLS < 0.1, animate only `transform`, `opacity`, and `clip-path`, no `transition: all`, explicit image dimensions, `fetchpriority="high"` above fold / `loading="lazy"` below fold.
4. **Surface and Domain Fit (HIGH)**: Visual language strictly matches the chosen Surface Mode, Business Domain, and Aesthetic Anchor.
5. **Layout and Responsiveness (HIGH)**: Zero horizontal overflow across 320px to 1440px, flush outer edges, `min-w-0` on truncating flex children, `env(safe-area-inset-*)` on full-bleed mobile views.
6. **Navigation and State (HIGH)**: Clear active states, URL-synced filters/tabs/pagination, complete empty/loading/error/undo/destructive states, `overscroll-behavior: contain` on overlays.
7. **Typography and Color (MEDIUM)**: Body >= 16px (`1rem`), 45-75ch Latin / 30-42 CJK measure, `text-wrap: balance/pretty`, dark-mode typography compensation, concentric nested radii.
8. **Motion and Micro-Interactions (MEDIUM)**: Pure CSS for simple two-state hover/active/focus; GSAP for timelines, ScrollTrigger, Flip, SplitText, and Draggable; zero animation on 100+/day power actions; strong `ease-out` (`power3.out`/`expo.out`); `prefers-reduced-motion` + `gsap.matchMedia()`.
9. **Forms and Feedback (MEDIUM)**: Mobile inputs >= 16px (prevents iOS zoom), keep submit enabled until submitted, focus first invalid field, delayed loading indicators (150-300ms).
10. **Data and Charts (LOW)**: `font-variant-numeric: tabular-nums`, `Intl` formatting, clear legends, direct data labels over heavy gridlines.

Gate every release using the **Three-Tier Ship Gates** (`Floor` = never ship broken; `Reflex` = AI-default trap, overrule only with written rationale; `Finish` = craft polish).

## Step 5: Real-Screenshot Verification, Fresh-Context Audit, and Subtraction Pass

Before finishing any UI build or review, consult `references/critique-and-audit.md` and run the full closeout loop:

- **Real-Screen Visual Check**: Render and inspect real desktop (`1440px` / `1024px`) and mobile (`390px` / `320px`) screenshots whenever a browser/preview environment is available—never trust code inspection alone.
- **Fresh-Context Review & Subtraction Pass**: Audit with fresh eyes (detached from build history) across all 5 critique lenses, then run a final **Subtraction Pass** removing any element that does not help the user understand, decide, or finish.
- **Code-Level Audit**: Output concrete issues in concise `file:line [P0-P3] issue` format (or `Before | After | Why` table for motion/interaction refactors).

## Gotchas

- Do not style an `Operate` dashboard like a `Persuade` marketing page. Excessive gradients, oversized hero headers, and scroll reveals harm daily productivity.
- Do not invert light colors mechanically for dark mode. Recalibrate surface elevation, lower chroma near extreme lightness, set `color-scheme: dark`, and style native `<select>` controls explicitly.
- Do not animate elements from `scale(0)` or use `ease-in` for UI entrances. Start from `scale(0.95)` with `opacity: 0` and strong `ease-out` (`power3.out` / `expo.out`).
- Do not mix CSS `transition` (e.g., Tailwind `transition-*`) on GSAP-animated elements, and always scope GSAP animations with `gsap.matchMedia()` + `useGSAP()` / `gsap.context().revert()`.
- Do not apply italic styling or negative `letter-spacing` to CJK characters; synthetic slanting blurs strokes and tight tracking causes glyphs to collide.
- Do not break existing business logic, state wiring, or previously confirmed UI sections when renovating an existing product.

## Attribution

Synthesizes ordered redline unslopping passes and 3-tier slop triage adapted from `heydamir/unslop` (https://github.com/heydamir/unslop, CC BY 4.0), alongside workflow and engineering patterns inspired by `oil-oil/oil-ui` (https://github.com/oil-oil/oil-ui), `pbakaus/impeccable` (https://github.com/pbakaus/impeccable), `Nutlope/hallmark` (https://github.com/nutlope/hallmark), `vercel-labs/agent-skills` (https://github.com/vercel-labs/agent-skills), `Junaid-PK/frontend-design-skill` (https://github.com/junaid-pk/frontend-design-skill), and `Ilm-Alan/frontend-design` (https://github.com/Ilm-Alan/frontend-design).
