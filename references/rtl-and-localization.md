# RTL and Localization Craft

Load this reference first whenever a screen is in Arabic, Persian, Urdu, or Hebrew, or uses `dir="rtl"`. Where a rule here differs from Latin defaults, this file wins.

## 1. Layout Direction and Logical CSS

- **Fix Direction Before Polish**: Set explicit `dir="rtl"` and `lang` on the document root. Most RTL failures are LTR layouts with swapped text rather than mirrored spatial hierarchy.
- **Use CSS Logical Properties**: Prefer `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, and `text-align: start` over physical `left`/`right` properties so layouts mirror cleanly.
- **Align to Start, Never Justify UI**: Do not justify short interface text and never stretch Arabic words with tatweel (`ـ`) to fill a line.

## 2. Script-Specific Typography

- **Zero Letter-Spacing on Arabic**: Keep `letter-spacing: 0` on all Arabic, Persian, and Urdu text, including display headlines. Any positive or negative tracking pulls cursive letter joins apart and breaks words.
- **No Fake Italics**: Arabic has no true italic form; browsers slant glyphs artificially. Use weight or color for emphasis instead.
- **No Uppercase Rules**: Arabic has no capital letters. Build label hierarchy through size, weight, and color only.
- **Generous Size and Line-Height**: Arabic reads optically smaller than Latin at equal pixel sizes and carries dots/diacritics above and below the baseline. Use `15-17px` body text (captions `>= 13px`), `1.6-1.8` body line-height, and `1.3-1.4` heading line-height (never tight `1.02-1.08` Latin hero leading).
- **Dedicated Script Families**: Choose real script-native typefaces paired with matching Latin partners rather than falling back to system fonts or defaulting blindly to Cairo/Tajawal:
  - Technical / calm: `IBM Plex Sans Arabic` + `IBM Plex Sans`
  - Neutral / everyday: `Noto Sans Arabic` + `Noto Sans`
  - Warm / modern: `Readex Pro` + `Readex Pro`
  - Persian-first: `Vazirmatn` + `Vazirmatn`
  - Hebrew: `Noto Sans Hebrew`, `Heebo`, or `Rubik`; Urdu reading: `Noto Nastaliq Urdu`

## 3. Directional vs. Universal Icons

- **Mirror Directional Icons**: Flip icons indicating order, navigation, or flow using `[dir="rtl"] .icon-directional { transform: scaleX(-1); }` (or mirrored icon variants): back/forward arrows, breadcrumb chevrons, next/previous buttons, undo/redo, list indent, reply, send, and sidebar toggles.
- **Do Not Mirror Universal Objects**: Keep media controls (play/pause), clocks, checkmarks, search magnifying glasses, phones, downward download arrows, brand logos, and icons containing Latin characters unmirrored.

## 4. Mixed Bidirectional Text and Numbers

- **Isolate Inline LTR Tokens**: Wrap Latin words, version numbers, code snippets, emails, and URLs inside RTL sentences in `<bdi>` or `unicode-bidi: isolate` so punctuation does not jump sides.
- **Protect Signed Numbers**: Wrap signed values such as `+12%` or `-3` in `<bdi dir="ltr">` so the sign stays attached to the number instead of flipping to `12%+`.
- **User-Entered Text and Technical Inputs**: Wrap user-typed names/queries in inline `<bdi>` (avoid `dir="auto"` on table cells or blocks, which breaks column alignment). Keep email, URL, phone, and code `<input>` fields `dir="ltr"` with `text-align: end`.
- **Consistent Digit System**: Pick one numeral system per screen (Western `0-9`, Arabic-Indic `٠-٩`, or Persian `۰-۹`) and format via `Intl.NumberFormat` rather than manual string assembly. Keep `tabular-nums` aligned to the inline-end edge.

## 5. RTL Copy Hygiene

- Use script-appropriate punctuation (`،` comma, `؛` semicolon, `؟` question mark) with no space before and one space after.
- Keep one consistent register (Modern Standard Arabic for most products; dialect only when explicitly on-brand) and eliminate translated English word order or hype adjectives.

## Attribution

RTL and Arabic/Hebrew craft guidelines adapted from `heydamir/unslop` (`references/rtl.md`) by Damir Sokolovsky (`@heydamir`, https://github.com/heydamir/unslop), CC BY 4.0.
