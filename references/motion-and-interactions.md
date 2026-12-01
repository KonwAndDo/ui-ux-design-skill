# Motion Engineering (CSS + GSAP), Interaction Craft, and Complete UI States

Load this reference when implementing animations, transitions, GSAP timelines, hover/active states, overlays, gestures, forms, or interactive state machines.

## 1. Frequency-Based Motion Matrix

Decide whether to animate based on how often the user triggers the interaction:

- **100+ times/day** (keyboard shortcuts, command palettes, rapid list selection, typing): **Zero animation**. Instant response beats polish every time.
- **Dozens of times/day** (tab switches, hover states, filter toggles, sorting): **Minimal or instant** (`100-150ms` micro-transitions only).
- **Occasional** (modals, drawers, popovers, toasts, accordion reveals): **Standard purposeful motion** (`150-250ms` enter, faster exit).
- **Rare / Narrative** (first-run onboarding, major state completion, hero entrance): **Single orchestrated moment** (`<= 1-2` focal moments per page).

## 2. Execution Engine Routing: Pure CSS vs. GSAP

Do not force one engine across every interaction. Route by complexity so simple controls stay zero-overhead and signature moments reach full craft:

- **Use Pure CSS** for simple two-state micro-interactions (`:hover`, `:active`, `:focus-visible`, lightweight switches/fades, simple loaders) and routine `Operate` / `Read` state transitions.
- **Use GSAP (Default Choreography Engine)** for multi-element timelines (`gsap.timeline()`), orchestrated hero/stagger entrances, scroll-driven progress or pinning (`ScrollTrigger`), seamless layout morphs (`Flip`), typography reveals (`SplitText`), SVG path drawing/morphing (`DrawSVG` / `MorphSVG`), and physics dragging (`Draggable` / `Inertia`)—especially on `Persuade` and `Experience` surfaces.

### Four Mandatory GSAP Guardrails

1. **Reduced Motion via `gsap.matchMedia()`**: Always wrap GSAP animations in `gsap.matchMedia()` checking `(prefers-reduced-motion: reduce)`—CSS media queries do not disable GSAP's inline style updates.
2. **Lifecycle Cleanup (`useGSAP()` / `gsap.context()`)**: In React, use `@gsap/react`'s `useGSAP()`; in Vue/Svelte/vanilla SPAs, scope all tweens and `ScrollTrigger` instances inside `gsap.context()` and call `ctx.revert()` on unmount to prevent memory leaks and StrictMode double-triggers.
3. **Zero CSS-Transition Collision**: Never leave CSS `transition` (including Tailwind `transition-*` utilities) on an element animated by GSAP—CSS transitions intercept GSAP's per-frame writes and cause severe jank.
4. **GPU Properties & Unified Easings**: Animate only GPU-friendly properties (`x`, `y`, `scale`, `rotation`, `opacity`, `clipPath`), default UI entrances to `power3.out` or `expo.out` (exit faster than enter), and call `ScrollTrigger.refresh()` after dynamic layout or font loads.

## 3. Physics Curves and Timing Rules

- **Never use `ease-in` for UI entrances**: Slow starts make interfaces feel sluggish and unresponsive.
- **Replace weak built-in CSS easings** with intentional curves (or GSAP equivalents):
  - **Strong `ease-out`** (entrances, popovers, dropdowns): CSS `cubic-bezier(0.23, 1, 0.32, 1)` / GSAP `power3.out` or `expo.out`
  - **In-screen movement** (sliding indicators, layout shifts): CSS `cubic-bezier(0.77, 0, 0.175, 1)` / GSAP `power3.inOut`
  - **Sheet / Drawer motion** (iOS-style deceleration): CSS `cubic-bezier(0.32, 0.72, 0, 1)` / GSAP `power4.out`
- **Duration Ceilings**:
  - Keep standard UI animations strictly `< 300ms`: button press `100-160ms`, tooltip `125-200ms`, dropdown/popover `150-250ms`.
  - **Exit faster than enter** (e.g., `240ms` enter, `180ms` exit) so dismissing feels crisp.
  - **Asymmetric safety timing**: For destructive hold-to-confirm actions, use a deliberate linear press (e.g., `1.5-2s`) and a fast `200ms ease-out` spring-back on release.
  - Any looping ambient animation must be `2.5-4s` and include a pause control if longer than `5s`.
- **Reduced Motion**: Always honor `@media (prefers-reduced-motion: reduce)` in CSS and `gsap.matchMedia()` in GSAP by replacing spatial motion with instant opacity fades or static state changes.

## 4. Micro-Interaction Craft Details

- **Tactile Press Feedback**: Give clickable buttons a subtle CSS press response: `:active { transform: scale(0.97); }`.
- **Never Enter from `scale(0)`**: Start modals, popovers, and tooltips from `scale(0.95)` + `opacity: 0` so they feel physically present rather than popping out of nowhere.
- **Anchor Popovers to Trigger Origin**: Set `transform-origin` dynamically to the trigger point for dropdowns and popovers. Only centered dialogs/modals scale from center.
- **Instant Sibling Tooltips**: Delay the first tooltip in a toolbar (`~300ms`), then switch sibling tooltips with `0ms` delay while the user scans across the group.
- **Smooth Cross-Fades**: Pair text or icon cross-fades with a subtle `filter: blur(2px)` transition to prevent harsh ghosting overlap.
- **Clip-Path Transitions**: Use `clip-path: inset(...)` for silky tab highlight wipes and progress fills without layout reflow.
- **Interruptible CSS Over Keyframes**: For simple stateful CSS UI, prefer `transition` and `@starting-style` over `@keyframes` so rapid user toggling reverses smoothly mid-flight; for multi-step reversible choreography, use a GSAP timeline.
- **Device-Aware Hover**: Wrap hover animations in `@media (hover: hover) and (pointer: fine)` so touch devices do not suffer sticky hover states.

## 5. Performance and Gesture Hygiene

- **GPU-Only Properties**: Animate only `transform` (`x`/`y`/`scale`/`rotation`), `opacity`, and `clip-path`. Never write `transition: all`.
- **No Layout Thrashing**: Never read synchronous layout properties (`getBoundingClientRect`, `offsetHeight`, `scrollTop`) inside render paths or interleaved with DOM writes.
- **Canvas and Glyph Effects**: If rendering custom canvas/glyph visuals, read pixels once on load (never call `getImageData` inside an animation loop), step ambient updates at `8-12fps`, cap canvas `devicePixelRatio` at `2`, and pause when off-screen.
- **SVG Transforms**: Wrap animated SVG parts in `<g>` with `transform-box: fill-box; transform-origin: center;`.
- **Clean Dragging & Accessible Gestures**: During pointer dragging, update `transform` directly (or use GSAP `Draggable`), disable text selection (`user-select: none`), and mark dragged ghosts `inert`. Every drag, swipe, or pinch gesture must have a click/tap and keyboard alternative.
- **Velocity-Aware Dismissal**: Dismiss swipeable drawers/sheets based on gesture velocity (`velocity > 0.11`) as well as distance threshold, with rubber-band damping past bounds.
- **Forbidden Anti-Patterns**: No scroll-jacking, no staggered fade-up reveal on every card as you scroll, no 3D tilt-on-hover cards, no auto-advancing carousels, and no WebGL overuse (cap at 4 contexts on technical sites, 0 on commercial/place sites).

## 6. Complete UI State Machine and Progressive Guidance

Every operational screen or async widget must intentionally design all 6 states rather than only the populated happy path:

1. **Empty State**: Never render a blank void or broken table. Explain briefly why it is empty (first-run vs. zero search matches) and offer one concrete next action (`Create first project` or `Clear filters`).
2. **Loading State**: Delay spinners/skeletons by `150-300ms` so fast responses never flash; once shown, keep visible for at least `300-500ms`. Match skeleton geometry to final layout to prevent CLS.
3. **Error State**: Keep user input intact, state what failed and how to recover inline (or provide a direct `Retry` action), and avoid wiping the whole screen on a partial fetch failure.
4. **Success State**: Confirm completion proportionally—inline status update for routine saves, brief non-blocking toast (`aria-live="polite"`) matching the action verb for major mutations.
5. **Undo / Reversible State**: Prefer an immediate undo window (`Item archived · Undo`) over nagging confirmation modals for low-risk reversible actions.
6. **Destructive State**: Irreversible actions (delete workspace, revoke key, charge payment) require an explicit confirmation dialog naming the target object or a hold-to-confirm safeguard—never execute silently on one click.

- **Progressive Onboarding**: Guide users contextually inside the workspace (empty states, inline checklists, sample data toggle) rather than trapping them in forced multi-step modal product tours.
- **Messy Real-World Data Resilience**: Design every list, table, card, and badge to survive `0` items, `1` item, `50+` items, very long unbroken names/URLs (`min-w-0`, `truncate`, `line-clamp-*`, `break-words`), and multi-line wrapped labels.

## 7. Forms, Focus, and Overlays

- **Prevent iOS Auto-Zoom**: Set mobile `<input>`, `<textarea>`, and `<select>` font-size to `>= 16px`.
- **Input Semantics**: Provide accurate `type` (`email`, `tel`, `url`, `number`), `inputmode`, `autocomplete`, and `name`. Set `spellcheck="false"` on emails, usernames, and codes. Use `autoFocus` sparingly (desktop single primary input only; avoid on mobile).
- **Single Hit-Target Controls**: Wrap checkboxes and radio buttons with their `<label>` (or link via `for`/`id`) so label and control share one continuous hit target with zero dead zones.
- **Never Block Paste or Typing**: Do not attach `onPaste` `preventDefault` or strip characters mid-keystroke. Validate cleanly and explain errors inline.
- **Keep Submit Enabled**: Do not pre-disable submit buttons on incomplete forms. Allow submission, display clear inline validation, and move focus to the first invalid field.
- **Overlay Scroll Containment**: Apply `overscroll-behavior: contain` to modals, drawers, and scrollable sidebars so background pages do not scroll behind them.
- **Real Navigation Elements**: Always use `<a href>` / `<Link>` for navigation so Cmd/Ctrl-click, middle-click, and right-click context menus work natively.
- **URL as State**: Sync active tabs, search queries, filters, and pagination to URL parameters so views are shareable and survive refresh.
- **Focus Visibility**: Use `:focus-visible` (never remove outlines without a high-contrast replacement, e.g., `2px solid` with `2px` offset), use `:focus-within` for compound inputs, and ensure sticky headers use `scroll-margin-top` so focused anchors are never obscured.
