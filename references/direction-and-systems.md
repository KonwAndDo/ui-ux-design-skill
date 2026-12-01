# Direction Exploration, Design Verbs, and System Governance

Load this reference when establishing a visual direction, exploring multiple candidates, executing single-axis design verbs, renovating an existing codebase, or scaling a design system across multiple pages.

## 1. Concrete Design North Star and Aesthetic Anchors

Avoid vague adjectives like "modern", "clean", "sleek", or "premium". Translate product context into a tangible **Design North Star** (one sentence anchored in a physical material, setting, or adjacent craft—for example, "archival print catalog on matte cotton stock" or "precision cockpit instrumentation on anodized slate") before choosing tokens.

Lock the chosen direction to an **Aesthetic Anchor** so CSS tokens do not drift back to generic defaults mid-build:

| Anchor | Surface & Palette | Typography | Border, Texture & Elevation | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Swiss Editorial** | Pure white or crisp warm paper, high-contrast ink, 1 signal accent (vermilion / cobalt) | Neo-grotesque sans (Helvetica / Söhne / PingFang SC) + tabular numerals | Visible hairline grid rules, flat surfaces, zero blur | Editorial, portfolios, B2B SaaS, docs |
| **High-Craft Utility** | Tinted neutral graphite ramp, 3 crisp text tiers, 1 restrained functional accent | Clean geometric/humanist sans + monospace for IDs/shortcuts | 1px tinted hairlines, compact 4px rhythm, quiet chrome | Dashboards, linear-style tools, admin apps |
| **Industrial Mono** | Deep charcoal/slate canvas, high-legibility off-white ink, 1 semantic signal color | Monospace (`IBM Plex Mono` / `JetBrains Mono`) paired with crisp sans | Sharp 2-4px radii, structural rules, zero decorative glows | Dev tools, CLIs, hardware, observability |
| **Tactile Organic** | Earthy matte tones (sage, clay, stone, ochre—never default beige/terracotta template) | Humanist serif display + warm sans body | Soft 12-16px radii, subtle surface contrast, authentic photography | Consumer wellness, food, hospitality, studios |
| **Warm Commercial** | Bright airy paper/stone ground, deep ink, brand-owned accent | Editorial serif or expressive grotesque headlines + calm readable body | Authentic full-bleed photography, flat tactile cards, generous whitespace | Retail, cafes, clinics, service businesses |
| **Brutalist / Raw** | High-contrast primaries or raw monochrome | Bold grotesque / system fonts | Crisp hard-offset borders (`2px solid`), zero soft shadows | Creative agencies, zines, experimental launches |

## 2. Three-Direction Side-by-Side Comparison Protocol

When the user asks to explore directions (or when starting a high-stakes brand/landing redesign):

1. **Enforce True Divergence**: Across the 3 candidates, any two directions may share **at most 1 trait** across four axes: **Layout composition**, **Typography pairing**, **Color system**, and **Key visual treatment**.
2. **Squint Test**: Mentally (or visually via screenshots) blur the 3 candidates side by side. If two share the same light/dark block silhouette and card rhythm, rework one layout completely before presenting.
3. **Single Comparison Artifact**: Present candidates in one unified comparison page (tabs or side-by-side switcher) with a brief rationale per direction. When redesigning an existing screen, place the current live version first as the baseline.
4. **Lock Before Expanding**: Wait for the user to pick or hybridize a direction before building secondary pages or deep sub-components.

## 3. Precision Design Verbs Playbook

When iterating on an existing screen along a single axis, execute only the requested verb without breaking unrelated layout or tokens:

- **`bolder`**: Increase focal contrast, scale the primary headline or hero visual up by 1-2 steps, tighten whitespace around supporting chrome so the main subject dominates, and sharpen accent commitment (still max 1 accent).
- **`quieter`**: Lower visual noise by downgrading secondary buttons to ghost/text styles, replacing heavy shadows with 1px tinted hairlines, collapsing redundant badges, and increasing breathing room.
- **`distill`**: Run an aggressive subtraction pass—remove decorative containers, repeated labels, redundant helper sentences, and secondary widgets that do not directly serve the screen's single primary intent.
- **`typeset`**: Fix hierarchy and optical polish only—calibrate type scale ratios, line-height, measure (45-75ch Latin / 30-42 CJK), `text-wrap: balance/pretty`, `tabular-nums`, and vertical heading-to-body spacing rhythm.
- **`colorize`**: Replace flat neutral grays with a single hue-tinted neutral ramp, verify WCAG AA / APCA contrast across all text/UI roles, and rebalance dark/light surface lightness steps in OKLCH.
- **`layout`**: Fix spatial rhythm on the 4px grid, flatten nesting to <= 2 levels, align icon/label/value columns, remove dead viewport bands, and ensure flush outer edges across breakpoints.
- **`animate`**: Apply the frequency-based motion matrix—remove sluggish animations on high-frequency controls, upgrade easings to strong `ease-out`, anchor popovers to trigger origins, and add `prefers-reduced-motion`.
- **`clarify`**: Rewrite UI copy for active voice, concrete verbs, exact button-to-toast alignment, actionable inline error recovery, and clear empty-state next steps.
- **`harden`**: Stress-test and patch edge cases—long unbroken names, 0/1/50+ item states, 200% zoom, mobile 320px overflow, keyboard traps, hydration mismatches, and destructive action safeguards.

## 4. Legacy Renovation and Multi-Page System Governance

### Project Memory Files (`PRODUCT.md` and `DESIGN.md`)

- **Inspect First**: For existing repos, extract current brand palette, typography, spacing conventions, and component patterns before changing code.
- **`PRODUCT.md`**: Records target users, core jobs-to-be-done, tone of voice, and hard product constraints.
- **`DESIGN.md`**: Records the Design North Star, Aesthetic Anchor, semantic tokens, component rules, and explicit anti-patterns. If existing files contain conflicting style rules, surface and merge conflicts explicitly rather than silently picking one.

### Three-Step Non-Breaking Legacy Renovation

When refreshing an existing production app, proceed in three controlled phases and **never break business logic, API bindings, or confirmed user flows**:

1. **Phase 1 — Tidy Noise**: Align spacing to 4px, unify icons, fix contrast and microcopy, remove nested cards and stray borders—keep existing layout and routes intact.
2. **Phase 2 — Upgrade Layout & Hierarchy**: Strengthen visual hierarchy, consolidate repeated controls, fix responsive breakpoints, and elevate the primary workspace or hero focal point.
3. **Phase 3 — Rework Flow**: Reduce clicks, streamline multi-step forms, add missing states (empty/loading/error/undo), and sync filters/tabs to the URL. Keep confirmed sections untouched between rounds.

### Scaling from One Page to a Multi-Page Product

1. **Draw a Page Map**: Group all routes by Surface Mode and Page Type (e.g., Landing, List/Table, Detail/Workspace, Settings/Form).
2. **One Reference Page Per Type**: Perfect one canonical reference page per type first and lock its patterns in `DESIGN.md`.
3. **Cross-Page Consistency Check**: Verify shared navigation chrome, header heights, button proportions, token usage, and state patterns stay identical across every route.
