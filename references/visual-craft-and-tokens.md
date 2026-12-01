# Visual Craft, Typography, CJK Craft, Visuals, and Design Tokens

Load this reference when establishing visual direction, spacing grids, color palettes, icons, typography (Latin and CJK), hero visuals, microcopy, or design tokens.

## 1. Anti-AI-Slop Craft Floor and 4px Grid

Treat the following rules as default hard floors unless an explicit brand guideline overrides them:

- **4px Spacing Scale**: Keep all margins, paddings, gaps, and fixed heights on multiples of 4px (`2px` allowed only for micro-nudges inside compact controls). Remove stray one-off values like `mt-[13px]` or `py-[11px]`.
- **Density-Matched Padding**: Compact panels and sidebars `16px`, cards `20-24px`, page edges `24-32px`. Sidebar nav rows `32-36px` tall with `2-4px` gap; section labels sit closer to their own items than the group above (e.g., `24px` above, `8px` below).
- **Column Alignment**: Icons sit in one vertical column, labels start on one line, and numeric values right-align in one column with `tabular-nums`.
- **No Decorative Eyebrows**: Do not stack uppercase wide-tracked kicker/eyebrow labels above every section heading.
- **No Card-Inside-Card Nesting**: Cap container nesting at 2 levels. Never wrap a grid of cards inside another bordered card.
- **Single Elevation Signal**: Choose either a crisp hairline border OR a layered shadow per surface level. Combining a 1px border with a wide soft gray shadow creates muddy "ghost cards."
- **No Violet/Lavender Default Accent**: Never default to purple, indigo, or violet gradients as a generic tech accent unless the brand explicitly owns purple.
- **No Fake Sequential Numbering**: Do not prefix unordered feature blocks with `01 / 02 / 03`. Use numbers only for genuine ordered steps.
- **No Captions Under Photography**: Avoid explanatory captions under marketing/editorial photos; place credits in a single quiet footer line if required.
- **One Section Per Viewport**: On desktop (`1440x900`), compose the first screen cleanly with no dead empty band and without the next section heading peeking awkwardly at the bottom edge.

## 2. Color System, OKLCH, and Surface Controls

- **Prefer OKLCH**: Define palettes in `oklch(L C H)` (with Hex fallback if needed) so lightness and perceptual contrast stay predictable across hues.
- **Tinted Neutral Ramps**: Use one low-saturation neutral ramp per screen so surfaces never read as colored blocks on their own. For apps/dashboards use neutral graphite; for landing pages tint subtly to match the product world (warm for paper/food/craft; ink for technical/sky/water).
- **Desaturate Extremes**: Lower chroma near very light surfaces (`L > 0.94`) and very dark canvases (`L < 0.20`).
- **Hue-Consistent Hairlines and Shadows**: Derive muted text, hairlines (`primary text at ~8%`), and shadows from the surface's own hue rather than pure neutral gray (`#888` or `rgba(0,0,0,0.1)`).
- **Dual-Layer Shadows and Tactile Buttons**: Combine a tight ambient shadow with a softer directional offset shadow (never zero-offset colored glows). On dark buttons, a subtle top highlight (`inset 0 1px 0 rgba(255,255,255,0.12)`) adds crisp depth without a glow.
- **Button Proportions**: Hero buttons `44-48px` tall, navigation/toolbar buttons `32-36px` tall, horizontal padding `16-20px`, sharing a unified control radius.
- **Contrast Floors**:
  - Normal body text and placeholders: `>= 4.5:1` (WCAG AA) or APCA `Lc >= 60`.
  - Large headings (`>= 24px` or `>= 18.66px` bold) and non-text UI controls/borders: `>= 3:1`.
  - Interactive states (`:hover`, `:focus-visible`, `:active`) must show higher contrast than resting states.
  - Never place low-contrast bright accents (such as light gold or yellow) directly as text on light backgrounds; create a dedicated deep ink variant.
- **Dark Mode Composition**:
  - Set `color-scheme: dark` on `<html>` and match `<meta name="theme-color">`.
  - Elevate surfaces by stepping lightness upward rather than heavy black drop shadows.
  - Explicitly set `background-color` and `color` on native `<select>` and `<option>` elements.

## 3. Icons, Hero Visuals, and Real Content Floor

- **Never Fabricate Real Facts**: Do not invent fake customer testimonials, made-up ARR/user counts, fake press logos, or unverified product claims. Ask once for real materials or keep copy grounded in verified product capabilities.
- **Single Line Icon Set**: Replace every emoji used as an icon or label decoration with one consistent vector set (use the project's existing set, otherwise Lucide).
- **Uniform Icon Geometry**: Keep one size (`16px` or `18px`) and one stroke weight (`1.5`) across the interface. Icons inherit their text role color (secondary or muted) and never get arbitrary rainbow colors. Use a fixed-width icon box with `8-10px` gap so adjacent labels align vertically.
- **Purposeful Hero Visuals**: Prefer a real product preview or a single focal visual explainable in one sentence. Dashboards and operational apps rarely need decorative generated scenes.
- **Image Loading & Layout Stability**: Always set explicit `width` and `height` (or `aspect-ratio`) on `<img>` to keep CLS `< 0.1`. Mark critical above-the-fold hero images with `fetchpriority="high"` (or framework `priority`) and below-the-fold images with `loading="lazy"`.
- **Palette Harmonization**: To make photography or generated imagery belong to the palette, apply a subtle CSS Duotone treatment (grayscale image under a `mix-blend-mode: color` accent layer or SVG `feColorMatrix`).
- **Visual Prompt Traps to Avoid**: Never ask image models for film grain, paper grain, or mottled texture (models bake ugly checker patterns; add grain in CSS/SVG if needed). Never mix a one-off engraving/risograph image into a plain modern UI without matching brand typography and palette. Never generate glossy purple/blue abstract blobs.
- **Clean Empty-Slot Fallback**: If a needed hero visual cannot be generated yet, leave a clean surface block at the exact dimensions and border radius with zero placeholder text inside, and place the generation prompt in your handoff report.

## 4. Typography, Optical Polish, and CJK Mixed-Script Craft

- **Font Pairing**: Limit to 1-2 font families with clear contrast. Reserve display serifs for large headlines only, never for small labels or buttons.
- **Scale and Weights**:
  - Body text floor: `16px` (`1rem`), functional micro-labels floor: `11-12px` (for CJK body, `15-16px` is ideal; avoid `< 12px` for dense Chinese glyphs).
  - Keep UI font weights restrained (`400-600`). Avoid italics in UI chrome and avoid negative letter-spacing on small text.
  - Line length (measure): `45-75ch` for Latin (`65-75ch` ideal for reading); `30-42` full-width characters for CJK prose.
  - Display headline ceiling: `6rem`; tighten Latin display tracking moderately (`-0.02em` to `-0.03em`, never tighter than `-0.04em`).
  - Give headings more top margin than bottom margin so they bind visually to the content below.
  - Apply `text-wrap: balance` on headings and `text-wrap: pretty` on body paragraphs to prevent awkward single-word orphans/widows.
- **Dark-Mode 3-Axis Compensation**: Light text on dark backgrounds blooms optically. Slightly increase line-height, relax tracking slightly, and avoid ultra-thin weights.
- **Concentric Border Radii**: For nested rounded elements, enforce `inner-radius = max(0, outer-radius - padding)`. Match corner style to domain (sharp for developer tools, `12-16px` for consumer apps, square/subtle for editorial/places; pills only for small tags/buttons).
- **Typographic Details**:
  - Use real ellipsis (`…`), curly quotes (`“ ”`), and proper minus signs (`−`).
  - Apply `font-variant-numeric: tabular-nums` to tables, metrics, timers, and prices.
  - Use non-breaking spaces (`&nbsp;`) between numbers and units (`10&nbsp;MB`) or keyboard shortcuts (`⌘&nbsp;K`).
  - Add `translate="no"` to brand names, product names, and code identifiers.

### Lightweight CJK / Chinese-Latin Mixed Typography

Apply these adjustments whenever the interface is in Chinese (Simplified/Traditional) or mixes Chinese with Latin/numbers:

- **Generous Line-Height**: CJK glyphs fill a square em-box with no ascenders/descenders. Use `1.65-1.8` line-height for CJK body prose and `1.25-1.4` for CJK headings (never tight `1.05` Latin hero leading).
- **Zero Fake Italics and No Negative Tracking**: CJK fonts rarely have true italics; browser slanting blurs strokes. Use weight (`500-600`), color contrast, or subtle bottom borders for emphasis. Keep CJK `letter-spacing` at `0` (or very slightly positive `+0.01em` to `+0.02em` on large titles); never apply negative tracking to Chinese body text.
- **Clean Latin-First Fallback Stack**: List the Latin UI font before the CJK font so numerals and English terms render sharply while Chinese falls back cleanly (e.g., `"Inter", "PingFang SC", "Hiragino Sans GB", "Noto Sans SC", "Microsoft YaHei", sans-serif`).
- **Punctuation & Spacing Hygiene**: Use consistent full-width Chinese punctuation (`，。：；？！`) inside Chinese sentences—never mix half-width commas/colons arbitrarily. Leave a clean visual gap (natural space or `text-autospace`) between CJK characters and inline Latin words/numbers, and keep numeric columns aligned with `tabular-nums`.

## 5. Three-Tier W3C DTCG (2025.10) Token Architecture

Structure design tokens in three clear layers and export both W3C DTCG `.tokens.json` and `:root` CSS variables:

1. **Primitive Tokens**: Raw palette scales, spacing steps, font families, and radii.
2. **Semantic Tokens**: Purpose-driven aliases (`color.bg.canvas`, `color.bg.surface`, `color.text.primary`, `color.text.muted`, `color.border.subtle`, `color.action.primary`) that swap cleanly across themes.
3. **Component Tokens**: Scoped overrides (`button.primary.bg`, `card.radius`, `focus.ring.color`).

### W3C DTCG Format Rules

- Use `$value`, `$type`, `$description`, and `$deprecated` reserved keys; forbid `{`, `}`, `.`, and leading `$` in token names.
- Always declare explicit `$type` (or inherit from parent group): atomic types (`color`, `dimension` in `px`/`rem`, `fontFamily`, `fontWeight`, `duration`, `cubicBezier`, `number`) and composite types (`typography`, `shadow`, `border`, `transition`, `gradient`).
- Reference aliases with `{group.token}` and verify zero circular references.

## 6. UX Microcopy and Locale Formatting Rules

- **User Perspective and Active Voice**: Write "Save changes" instead of "Submit"; write "Delete project" instead of "Confirm action."
- **Action-to-Feedback Consistency**: Match button labels and resulting status toasts verbatim (`Publish` -> `Published`, `Archive` -> `Archived`). End active loading labels with a real ellipsis (`Saving…`, `保存中…`).
- **Direct Error Recovery**: State what happened and how to fix it in one sentence without robotic apologies ("Password must be at least 12 characters" instead of "Sorry! An error occurred.").
- **Ban Shouty and Filler Copy**: Remove exclamation marks in UI chrome, greeting headlines ("Welcome back, Alex!"), trailing periods on short labels/buttons, and empty AI marketing phrases ("Unlock the power of…", "Seamless synergy", "AI-powered magic").
- **Locale-Safe Formatting**: Format dates, times, numbers, and currency via `Intl.DateTimeFormat` and `Intl.NumberFormat` rather than hardcoded string concatenation. Detect locale via `Accept-Language` / `navigator.languages`, not IP address.
