---
name: anti-ai-slop-ui
description: Design, build, and refine web apps, landing pages, dashboards, and interactive tools so they feel rich, intentional, and crafted by a skilled human design team rather than generic AI output. Provides flexible recommendations on art direction, dimensional color and surface craft, typography, layout variety, tactile motion, ergonomics, accessibility, and RTL/Hebrew polish. Activate whenever the user asks to elevate UI craft, avoid AI slop, refine visual design, or build a polished interface. Don't use for backend-only work, pure CLI tools, or tasks with no UI.
---
# Craft-First UI/UX Design (Anti-AI-Slop)

A flexible studio guide for designing interfaces that feel rich, distinctive, and crafted by an experienced human designer or multidisciplinary design team — rather than an autopilot template averaged from training data.

> **Core philosophy — Taste over rigid rules:** Everything in this skill is a recommendation, not a hard ban. No color, gradient, blur, pill shape, typography pairing, or pattern is off-limits just because AI models often overuse it. Purple, dark neon, terracotta + cream, glassmorphism, serif flourishes, or emojis can all look extraordinary when chosen deliberately for the brand, mood, and domain. The real goal is avoiding **two** failure modes:
> 1. **Autopilot AI glitz** — reaching for flashy defaults without design intent.
> 2. **Sterile "anti-slop" austerity** — stripping away color, depth, texture, and character out of fear of looking AI-generated, leaving a cold or bare wireframe.

---

## 1. Autopilot Habits Worth Questioning (Not Hard Bans)

Before reaching for any pattern below, pause and ask: *"Does this genuinely serve this product's world and user intent, or am I adding it on reflex?"* If it truly fits, commit to it with craft; otherwise, explore a fresher direction.

### Loud Autopilot Defaults
- **Unmotivated purple/indigo gradients**, glowing neon rims, rainbow gradient text fills, or floating bokeh blobs on dark charcoal backgrounds.
- **Reflexive glassmorphism** (`backdrop-filter: blur(...)`) on static cards sitting over flat solid backgrounds where a crisp layered surface reads cleaner.
- **OS emojis as primary UI chrome** (locks, trash cans, gears, arrows) — tends to look uneven across platforms compared to a unified vector icon set (though emojis can work great inside playful content, reactions, or informal branding).
- **Card-around-everything & double framing** — boxing every single section in identical rounded cards or nesting shadowed frames inside shadowed frames.
- **Crowded topbars** — stuffing a dozen actions or raw technical jargon ("Export JSON") onto one wrapping bar instead of organizing primary vs. secondary actions.
- **Uniform pill spam** (`border-radius: 999px` on every badge, chip, and callout, or pulsing status dots above headings) with no shape hierarchy.
- **Generic rounded-square logo icon** next to the app name and **hollow marketing copy** ("Elevate your workflow", "Seamless", invented round metrics, generic testimonials).
- **Low-contrast muted grays** that make secondary text or metadata hard to read.

### "Trying-to-Look-Tasteful" Autopilot Defaults
- **Defaulting to warm cream + terracotta** (`#FAF9F6` + `#C86D51`) or **near-black + acid green** regardless of the product's actual domain.
- **Broadsheet cosplay** — tracked all-caps monospace eyebrows above every block, decorative `01 / 02 / 03` numbering, or `A · B · C` metadata everywhere when it adds no meaning.
- **Formulaic italic serif accent word** dropped into an otherwise plain sans headline.
- **Stock SaaS dashboard clone** — generic KPI strip (`+20.1% from last month`), tacked-on AI insight banner, or bare "No items yet" boxes.
- **One-note flat palettes** where every surface, border, and control collapses into the same sterile gray ramp.

---

## 2. Designing Like a Human Studio (Richness & Character)

Think like a small design team collaborating across **Art Direction, Visual/Brand Craft, Interaction Design, UX Writing, and Accessibility**.

### A. Start With Art Direction, Not Wireframes
Before writing styles, jot down a brief **Design Direction** (4–6 lines):
1. **World & Visual References**: What physical or cultural world does this product belong to? (e.g., tactile studio hardware, print editorial magazine, botanical apothecary, architectural workspace, cinema/music deck, modern hospitality, high-density trading/data workbench, playful creative toy).
2. **Color Story & Mood**: Overall temperature (warm, cool, moody, sunlit, crisp), surface hierarchy, and how accent colors create focus and delight.
3. **Typographic Voice**: Font pairing and scale contrast that match the brand's personality and language.
4. **1–2 Signature Details**: Memorable, domain-authentic craft touches (e.g., live ruler ticks in a graphic tool, editorial pull-quotes and marginalia, tactile rotary/segmented controls, custom SVG diagrams, subtle ambient light reacting to content, bespoke empty-state artwork).

### B. Dimensional Color & Surface Craft
- **Prefer tinted neutrals over dead grays**: Infuse neutral backgrounds, borders, and ink with subtle hue temperature (warm stone, parchment, cool slate, deep midnight ink, olive charcoal) so the whole UI feels cohesive and atmospheric.
- **Build tonal surface layering**: Define 3–4 calibrated surface steps (canvas / base / raised / inset or recessed) so hierarchy is readable before adding heavy borders or drop shadows.
- **Be generous with tasteful color**: Beyond one safe accent, consider pairing a confident primary brand color with a curated secondary/editorial accent, soft tinted washes for subtle grouping or category coding, and dedicated semantic status hues (success, warning, error). Bold, saturated, or rich palettes are welcome when balanced with breathing room and reliable contrast.
- **Add subtle tactility and depth**:
  - Use multi-layer shadows (a tight grounding shadow + a soft ambient bloom) paired with delicate hairline borders or inner specular highlights (`inset 0 1px 0 ...`) so surfaces feel physically seated.
  - Consider subtle atmosphere where it enhances mood: ultra-fine paper/film noise grain (`2–4%` opacity), anchored directional ambient lighting, crisp architectural dividers, or intentional translucent surfaces (`backdrop-filter`) specifically where live imagery, maps, or canvas content passes underneath.

### C. Compositional Variety & Visual Storytelling
- **Break out of monotonous card grids**: Mix asymmetric layouts, full-bleed color/media bands, clean hairline-grouped lists/tables, spacious editorial hero sections, and focused dense tool areas. Let whitespace, alignment, and typography group related information rather than wrapping every block in a bordered card.
- **Enrich the canvas with bespoke visual material**: Use custom inline SVG diagrams, domain schematics, editorial spot illustrations, crisp sparklines/mini-charts, interactive live previews, or cohesive generated artwork/photography rather than bare placeholder boxes.
- **Design intentional density**: Give marketing, editorial, and onboarding views generous breathing room; give power-user tools and workspaces crisp, compact precision.

### D. Expressive Typography & Authentic Copy
- **Choose typefaces with personality**: Pair a well-suited display or primary sans/serif with a clean monospace strictly where precision helps (code, coordinates, dimensions, keycaps, tabular IDs). For Hebrew interfaces, reach for well-crafted Hebrew web fonts (such as Heebo, Assistant, Rubik, IBM Plex Sans Hebrew, Frank Ruhl Libre, or Secular One) tailored to the tone rather than bland defaults.
- **Build clear rhythmic contrast**: Confident display headings (tuned tracking and tight line-height), comfortable body copy (`15–17px` with generous `1.55–1.7` line-height), and crisp metadata. Use `font-variant-numeric: tabular-nums` on numbers, metrics, timers, prices, and coordinates so figures align cleanly.
- **Write like a human who knows the product**: Use concrete domain terminology, believable realistic sample data, and clear, helpful micro-copy instead of generic SaaS clichés.

### E. Tactile Micro-Interactions & Purposeful Motion
- **Make interactions feel responsive and alive**: Craft distinct hover, press/active, selected, and keyboard-focus states with crisp transitions (`130–220ms`, smooth easing such as `cubic-bezier(0.22, 1, 0.36, 1)`).
- **Use motion to clarify causality**: Sliding active-tab indicators, popovers emerging from their trigger, smooth state transitions, subtle press feedback, and restrained signature animations feel far more human than generic scroll-triggered fade-up theater on every paragraph.
- **Always respect user preferences**: Include `@media (prefers-reduced-motion: reduce)` to tone down or disable non-essential movement.

---

## 3. Practical Craft & Ergonomics Recommendations

### Design Tokens & Clean CSS Architecture
- Centralize colors, typography scale, spacing rhythm (e.g., `4px` base), radii (varied intentionally by role — sharper chips/tags, balanced controls, softer modals/panels), elevation shadows, and z-index layers into tokens (e.g., CSS custom properties in a dedicated tokens file or theme layer) so visual adjustments stay consistent everywhere.
- Include `[hidden] { display: none !important; }` in your base styles so flex/grid component classes never accidentally override the HTML `hidden` attribute.
- When serving static assets locally during iteration, bust stale CSS/JS caches cleanly if needed.

### Unified Iconography & Canvas/Interactive Tools
- For UI controls and navigation, prefer a single cohesive SVG icon set (matching stroke width, corner style, and `viewBox="0 0 24 24"`, with `aria-hidden="true"` on decorative icons).
- When building `<canvas>` or interactive visual tools, align crisp thin lines to half-pixels (`Math.round(pos) + 0.5`), match canvas chrome/labels to the UI's palette and language, and provide intuitive direct-manipulation affordances (grab/resize cursors, selection handles, zoom/pan).

### Information Architecture & Layout Ergonomics
- **Keep headers and toolbars calm**: Group primary actions clearly and tuck secondary utilities into anchored menus or popovers rather than letting bars wrap into button soup.
- **Avoid frustrating nested scrollbars**: Keep outer panes stable and let a single clear content or list region scroll. Swap creation panels cleanly for contextual selection inspectors when an item is selected.
- **Make empty states welcoming and useful**: Skip sterile dashed boxes; combine a subtle domain visual or icon with clear copy and 1-click starter actions so users can reach value right away.
- **Zoom-safe scrolling**: When centering a zoomable or oversized element inside an `overflow: auto` container, prefer `display: flex` with `margin: auto` on the child instead of `align-items: center; justify-content: center` (which can clip the top/start edges when content exceeds the viewport).
- **Keep states honest**: Reflect clean vs. dirty changes, disable actions at valid bounds, and show clear loading/empty/error feedback.

### Accessibility & Multi-Device Polish
- **Contrast**: Aim for WCAG 2.1 AA legibility (`>= 4.5:1` for body text, labels, and metadata; `>= 3:1` for large text, icons, and interactive boundaries).
- **Keyboard & assistive support**: Provide clear `:focus-visible` indicators, trap and restore focus in modals, default focus to Cancel in destructive confirmations, add arrow-key navigation to custom menus (`role="menu"` / `menuitem`), and use descriptive `aria-label` / `aria-pressed` attributes (avoiding raw hex codes as swatch labels).
- **Responsive & touch ergonomics**: Adapt smoothly to narrow viewports (e.g., slide-over drawers or stacked layouts without unintentional horizontal overflow) and offer comfortable touch targets (`>= 36–44px`) on `@media (pointer: coarse)` devices.

---

## 4. RTL & Hebrew Craft (When Building RTL Interfaces)

When working in Hebrew or another RTL language:
- Set `<html lang="he" dir="rtl">` and avoid wide Latin-style `letter-spacing` on Hebrew text (it breaks Hebrew word flow).
- Isolate numbers, dimension pairs (`80×180`), coordinates (`120, 45`), deltas, URLs, and code inside `<bdi>` with `direction: ltr; unicode-bidi: isolate; font-variant-numeric: tabular-nums;` (or Unicode isolate controls `\u2066...\u2069` inside plain strings and `<canvas>` text).
- Keep `<input type="number">` LTR inside unit wrappers with clean inline suffixes (e.g., `ס"מ`) rather than repeating units in every label; use `dir="auto"` (switching to LTR + monospace for pasted JSON/code) on free-text fields.
- Anchor RTL popovers and context menus naturally from their top-right / inline-start edge and clamp strictly inside viewport bounds.
- Use natural Hebrew micro-copy with proper singular/plural helpers (e.g., `"פריט אחד"` rather than `"1 פריטים"`).
- Bind keyboard shortcuts via `e.code` rather than `e.key` so shortcuts work identically whether the keyboard layout is Hebrew or English.

---

## 5. Design-Team Critique Before Shipping

Before calling a UI finished, run a quick review across three lenses:

1. **Art Director Lens (Richness & Originality)**
   - Does the interface feel genuinely designed, rich, and inviting — avoiding both flashy AI slop and sterile minimalist flatness?
   - **Competitor Swap Test**: If you swapped the title and copy, would the layout, palette, typography, and signature details still feel unmistakably crafted for this specific product?
2. **Craft & Code Hygiene Lens**
   - Are colors/spacing/radii consistent with your tokens, with no undefined CSS variables or missing classes?
   - Are hover, press, focus, disabled, empty, and error states all thoughtfully handled, and does JS/build pass cleanly without console errors?
3. **Live Visual QA (Desktop + Mobile)**
   - Whenever a browser or preview is available, inspect both **Desktop** (e.g., `1280×720`) and **Mobile** (e.g., `390×844`) views visually.
   - Check contrast, hierarchy, visual richness, alignment, RTL bidi direction (if relevant), clean scrolling (no unintended double scrollbars or mobile horizontal overflow), and unobstructed floating overlays/toasts.