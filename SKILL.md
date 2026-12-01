---
name: ui-ux-design-master
description: Comprehensive UI/UX design, design system architecture, visual craft, motion engineering, RTL localization, and design audit skill synthesizing top open-source design standards. Use whenever the user asks to design or redesign a web app, landing page, dashboard, mobile UI, or component library; unslop or polish an AI-generated interface; establish a design system or W3C DTCG design tokens; improve typography, color, layout, or micro-interactions; handle RTL (Arabic/Hebrew/Persian) UI; or run a UX critique, WCAG accessibility review, or production UI engineering audit. 适用于界面设计、UI/UX 设计、去 AI 味红线改版、设计系统、Design Token、视觉与动效打磨、RTL 适配、设计评审及无障碍审计。
---

# UI/UX Design Master

A unified, production-grade design skill combining surface/domain routing, decision-ready product handoff, anti-AI-template calibration, ordered 9-pass redline polishing, OKLCH and W3C DTCG tokens, physics-based motion, RTL localization, and structured UX/accessibility auditing.

## When to Use

- Designing a new web page, product interface, dashboard, portfolio, or component system from scratch
- Unslopping, polishing, or redesigning an existing UI that looks generic, cluttered, or AI-generated
- Defining a reusable design system (`DESIGN.md` / `MASTER.md`) and W3C DTCG / CSS custom property tokens
- Tuning typography, color contrast, spacing rhythm, microcopy, RTL layouts, or interactive motion
- Conducting a structured Design Critique, WCAG 2.1 AA / APCA accessibility review, or code-level UI audit

## Progressive Reference Loading

Keep context lean by loading only the reference file needed for the current stage:

- Read `references/visual-craft-and-tokens.md` before finalizing spacing, colors, icons, typography, visuals, microcopy, or design tokens.
- Read `references/motion-and-interactions.md` before writing transitions, animations, forms, overlays, or interactive states.
- Read `references/rtl-and-localization.md` first whenever the screen uses Arabic, Persian, Urdu, Hebrew, or `dir="rtl"` (its rules override Latin defaults).
- Read `references/critique-and-audit.md` when reviewing an existing UI, running an accessibility check, or performing the pre-delivery audit.

## Step 1: Route by Surface Mode, Domain, and Slop Severity

Before touching colors, fonts, or code, lock the routing decisions so ambition and scope match the product.

### 1.1 Choose the Surface Mode (Per Page, Not Per Product)

- **Persuade** (marketing, landing, launch pages): Bold hierarchy, narrative pacing, high visual distinctiveness.
- **Operate** (SaaS apps, dashboards, admin tools): Scan efficiency, quiet chrome, predictable density, fast task completion.
- **Read** (docs, articles, editorial): Reading comfort, 45-75ch measure, calm contrast, zero visual noise.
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

- **Heavy Slop** (widespread issues across color, type, icons, spacing, and copy): Run the full direction and 9-pass refactor below.
- **Light Slop** (mostly well-designed with a few leftover AI tells): Run **Polish Mode**. Protect what works, keep the existing brand palette/type/layout, fix only audited issues, and list larger redesign ideas as optional suggestions.
- **No Slop** (already coherent and crafted): Say so plainly. Offer at most 2-3 small numeric refinements and stop unless the user asks to apply them. Never change a good screen just to make it look different.

## Step 2: Decision-Ready Handoff and Two-Pass Calibration

Separate product judgment from code generation. Complete a compact plan before writing implementation code:

1. **Lock the Decision-Ready Brief**:
   - Name the core user decision flow (for example, `queue -> detail -> action -> outcome`), key interactive states, reversible actions, and concrete acceptance checks.
   - Keep **unresolved assumptions / open risks** explicit and separate from confirmed requirements so code does not silently harden guesswork.
   - Define 4-6 named color tokens (prefer OKLCH with Hex fallback) by semantic role (`canvas`, `surface`, `ink`, `muted`, `accent`, `border`), 1-2 contrasting font families, and a brief ASCII wireframe.
   - Persist project-level rules in `DESIGN.md` (plus page-specific overrides if multi-page) so cross-session edits do not drift.

2. **Run Anti-Default Calibration Against the Brief**:
   - Ask: "If someone gave me a different brief in the same industry, would this plan look identical?"
   - Actively reject common AI visual fingerprints:
     - Warm beige (`#F4F1EA`) + high-contrast serif + terracotta (`#D97757`) template
     - Near-black background + neon acid green or default purple/lavender (`violet`/`indigo`) gradients, glows, or gradient text
     - Uniform rounded SaaS card grids with soft gray shadows (`rgba(0,0,0,.1)`) and nested cards inside cards
     - Uppercase wide-tracked eyebrow/kicker labels stacked above every section heading
     - Decorative `01 / 02 / 03` numbering on non-sequential items, middot metadata chains (`A . B . C`), trailing `->` arrows on every link, or single-word color/italic highlights inside headlines
     - Generic emoji icons, `"New"` sparkle badges, pulsing blobs, or hand-drawn faux brand logos
   - State explicitly what default choice you rejected and why the replacement fits this specific product.

3. **Put Richness in Content, Keep Chrome Quiet**:
   - Spend your boldness in 1-2 memorable content moments (a real product preview, a bespoke chart, or a purposeful hero visual); keep surrounding chrome quiet.
   - Declare elevation once (either a crisp hairline border OR a layered shadow, never a muddy border plus wide blurred shadow).

## Step 3: Ordered 9-Pass Redline Execution and Design Verbs

For full screen builds or heavy unslopping, work layer by layer in strict order so later edits do not break earlier alignment:

1. **Spacing**: Lock all margins, paddings, gaps, and heights onto a 4px grid (2px allowed only inside compact controls). Match heights/gaps across sibling rows and measure sidebars carefully (rows 32-36px tall, 2-4px gap).
2. **Color**: One tinted neutral ramp, three text roles (`primary`, `secondary`, `muted`), one contrast-checked accent. Zero hue gradients, glows, or colored shadows.
3. **Icons**: Replace every UI emoji with one consistent line icon set (16px or 18px, 1.5 stroke), inheriting text role color inside a fixed-width icon box so labels align cleanly.
4. **Copy**: Remove exclamation marks, greeting headlines ("Welcome back!"), trailing periods on short labels, and unverified hype. Match action and confirmation verbs (`Publish` -> `Published`).
5. **Type**: Pick characterful fonts, stick to weights 400-600 for UI, ban uppercase wide-tracked labels, italics in UI chrome, and negative tracking on small text.
6. **Layout**: Compose the first viewport as a complete whole with zero dead empty bands, flush outer edges, and max 2 container nesting levels.
7. **Details**: Ensure concentric nested radii, consistent button heights/radii, and clearly distinct table row states (header, resting, active/in-use, selected, keyboard focus).
8. **Visuals**: Show real product UI or one clear focal scene explainable in one sentence. Never ship placeholder boxes with text inside.
9. **Motion**: Apply frequency-aware physics curves and micro-interactions last.

For targeted single-axis iteration on an existing build, route directly to precision design verbs: `bolder`, `quieter`, `distill`, `typeset`, `colorize`, `layout`, `animate`, `clarify`, or `harden`.

## Step 4: Enforce the 10-Level Priority Hierarchy

When trade-offs arise, resolve conflicts strictly in this priority order (highest first):

1. **Accessibility (CRITICAL)**: WCAG 2.1 AA / APCA contrast, semantic HTML, visible `:focus-visible` rings, keyboard operability, no color-only status.
2. **Touch and Interaction (CRITICAL)**: Mobile tap targets >= 44x44px (desktop >= 24px), >= 8px spacing between targets, never block paste, real `<a href>` navigation.
3. **Performance (HIGH)**: CLS < 0.1, animate only `transform`, `opacity`, and `clip-path`, no `transition: all`, explicit image dimensions.
4. **Surface and Domain Fit (HIGH)**: Visual language strictly matches the chosen Surface Mode and Business Domain.
5. **Layout and Responsiveness (HIGH)**: Zero horizontal overflow across 320px to 1440px, flush outer edges, `min-w-0` on truncating flex children.
6. **Navigation and State (HIGH)**: Clear active states, URL-synced filters/tabs/pagination, `overscroll-behavior: contain` on overlays.
7. **Typography and Color (MEDIUM)**: Body >= 16px (`1rem`), 45-75ch measure, dark-mode typography compensation, concentric nested radii.
8. **Motion and Micro-Interactions (MEDIUM)**: Zero animation on 100+/day power actions, strong `ease-out` curves, exit faster than enter, `prefers-reduced-motion` support.
9. **Forms and Feedback (MEDIUM)**: Mobile inputs >= 16px (prevents iOS zoom), keep submit enabled until submitted, focus first invalid field, delayed loading indicators (150-300ms).
10. **Data and Charts (LOW)**: `font-variant-numeric: tabular-nums`, clear legends, direct data labels over heavy gridlines.

## Step 5: Pre-Delivery Audit and Critique

Before finishing any UI build or review, consult `references/critique-and-audit.md` and verify:

- **Code-Level Audit**: Output concrete issues in concise `file:line [P0-P3] issue` format (or `Before | After | Why` table for motion/interaction refactors).
- **Multi-Breakpoint Verification**: Check alignment, contrast, overflow, and interactive states across mobile (`320px` / `390px`), tablet (`768px`), and desktop (`1024px` / `1440px`).
- **Design Critique Mode**: Cover all 5 lenses (2-Second First Impression, Usability, Visual Hierarchy, Consistency, Accessibility), lead with what works well, and pair every critique with a principle and concrete fix.

## Gotchas

- Do not style an `Operate` dashboard like a `Persuade` marketing page. Excessive gradients, oversized hero headers, and scroll reveals harm daily productivity.
- Do not invert light colors mechanically for dark mode. Recalibrate surface elevation, lower chroma near extreme lightness, set `color-scheme: dark`, and style native `<select>` controls explicitly.
- Do not animate elements from `scale(0)` or use `ease-in` for UI entrances. Start from `scale(0.95)` with `opacity: 0` and strong `ease-out`.
- Do not apply non-zero `letter-spacing` or italic styling to Arabic script; it breaks cursive letter joins.

## Attribution

Incorporates ordered redline unslopping passes, 3-tier slop triage, and RTL craft principles adapted from `heydamir/unslop` by Damir Sokolovsky (`@heydamir`, https://github.com/heydamir/unslop), licensed under CC BY 4.0.
