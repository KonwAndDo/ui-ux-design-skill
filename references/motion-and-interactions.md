# Motion Engineering and Interaction Craft

Load this reference when implementing animations, transitions, hover/active states, overlays, gestures, or forms.

## 1. Frequency-Based Motion Matrix

Decide whether to animate based on how often the user triggers the interaction:

- **100+ times/day** (keyboard shortcuts, command palettes, rapid list selection, typing): **Zero animation**. Instant response beats polish every time.
- **Dozens of times/day** (tab switches, hover states, filter toggles, sorting): **Minimal or instant** (`100-150ms` micro-transitions only).
- **Occasional** (modals, drawers, popovers, toasts, accordion reveals): **Standard purposeful motion** (`150-250ms` enter, faster exit).
- **Rare / Narrative** (first-run onboarding, major state completion, hero entrance): **Single orchestrated moment** (`<= 1-2` focal moments per page).

## 2. Physics Curves and Timing Rules

- **Never use `ease-in` for UI entrances**: Slow starts make interfaces feel sluggish and unresponsive.
- **Replace weak built-in CSS easings** with intentional cubic-bezier curves:
  - **Strong `ease-out`** (entrances, popovers, dropdowns): `cubic-bezier(0.23, 1, 0.32, 1)`
  - **In-screen movement** (sliding indicators, layout shifts): `cubic-bezier(0.77, 0, 0.175, 1)`
  - **Sheet / Drawer motion** (iOS-style deceleration): `cubic-bezier(0.32, 0.72, 0, 1)`
- **Duration Ceilings**:
  - Keep standard UI animations strictly `< 300ms`: button press `100-160ms`, tooltip `125-200ms`, dropdown/popover `150-250ms`.
  - **Exit faster than enter** (e.g., `240ms` enter, `180ms` exit) so dismissing feels crisp.
  - **Asymmetric safety timing**: For destructive hold-to-confirm actions, use a deliberate linear press (e.g., `1.5-2s`) and a fast `200ms ease-out` spring-back on release.
  - Any looping ambient animation must be `2.5-4s` and include a pause control if longer than `5s`.
- **Reduced Motion**: Always honor `@media (prefers-reduced-motion: reduce)` by replacing spatial motion with instant opacity fades or static state changes.

## 3. Micro-Interaction Craft Details

- **Tactile Press Feedback**: Give clickable buttons a subtle press response: `:active { transform: scale(0.97); }`.
- **Never Enter from `scale(0)`**: Start modals, popovers, and tooltips from `scale(0.95)` + `opacity: 0` so they feel physically present rather than popping out of nowhere.
- **Anchor Popovers to Trigger Origin**: Set `transform-origin` dynamically to the trigger point for dropdowns and popovers. Only centered dialogs/modals scale from center.
- **Instant Sibling Tooltips**: Delay the first tooltip in a toolbar (`~300ms`), then switch sibling tooltips with `0ms` delay while the user scans across the group.
- **Smooth Cross-Fades**: Pair text or icon cross-fades with a subtle `filter: blur(2px)` transition to prevent harsh ghosting overlap.
- **Clip-Path Transitions**: Use `clip-path: inset(...)` for silky tab highlight wipes and progress fills without layout reflow.
- **Interruptible CSS Over Keyframes**: Prefer CSS `transition` and `@starting-style` over `@keyframes` for stateful UI so rapid user toggling reverses smoothly mid-flight.
- **Device-Aware Hover**: Wrap hover animations in `@media (hover: hover) and (pointer: fine)` so touch devices do not suffer sticky hover states.

## 4. Performance and Gesture Hygiene

- **GPU-Only Properties**: Animate only `transform`, `opacity`, and `clip-path`. Never write `transition: all`.
- **Canvas and Glyph Effects**: If rendering custom canvas/glyph visuals, read pixels once on load (never call `getImageData` inside an animation loop), step ambient updates at `8-12fps`, cap canvas `devicePixelRatio` at `2`, and pause when off-screen.
- **SVG Transforms**: Wrap animated SVG parts in `<g>` with `transform-box: fill-box; transform-origin: center;`.
- **Avoid Root CSS Var Thrashing During Drag**: During pointer dragging, update `transform` directly on the dragged element rather than mutating parent CSS variables that force subtree style recalculation.
- **Velocity-Aware Dismissal**: Dismiss swipeable drawers/sheets based on gesture velocity (`velocity > 0.11`) as well as distance threshold, with rubber-band damping past bounds.
- **Forbidden Anti-Patterns**: No scroll-jacking, no staggered fade-up reveal on every card as you scroll, no 3D tilt-on-hover cards, no auto-advancing carousels, and no WebGL overuse (cap at 4 contexts on technical sites, 0 on commercial/place sites).

## 5. Forms, Focus, and Overlays

- **Prevent iOS Auto-Zoom**: Set mobile `<input>`, `<textarea>`, and `<select>` font-size to `>= 16px`.
- **Never Block Paste or Typing**: Do not attach `onPaste` `preventDefault` or strip characters mid-keystroke. Validate cleanly and explain errors inline.
- **Keep Submit Enabled**: Do not pre-disable submit buttons on incomplete forms. Allow submission, display clear inline validation, and move focus to the first invalid field.
- **Loading Indicator Anti-Flicker**: Delay spinners/skeletons by `150-300ms` so fast responses never flash; once shown, keep visible for at least `300-500ms`.
- **Overlay Scroll Containment**: Apply `overscroll-behavior: contain` to modals, drawers, and scrollable sidebars so background pages do not scroll behind them.
- **Real Navigation Elements**: Always use `<a href>` / `<Link>` for navigation so Cmd/Ctrl-click, middle-click, and right-click context menus work natively.
- **URL as State**: Sync active tabs, search queries, filters, and pagination to URL parameters so views are shareable and survive refresh.
- **Focus Visibility**: Use `:focus-visible` (never remove outlines without a high-contrast replacement, e.g., `2px solid` with `2px` offset) and ensure sticky headers use `scroll-margin-top` so focused anchors are never obscured.
