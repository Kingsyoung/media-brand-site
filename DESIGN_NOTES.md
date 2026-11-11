# DESIGN_NOTES.md

The visual system for the publication. Every value here becomes a CSS variable in one file (`src/styles/tokens.css`) and is mapped into Tailwind's theme. Components reference tokens only. A rebrand edits that one file.

All contrast ratios below were computed with the WCAG 2.x relative luminance formula (script in Phase 0 notes, rerun in CI from Phase 1). AA thresholds: 4.5:1 normal text, 3:1 large text (24px regular or 18.66px bold and up), 3:1 non-text UI (borders of inputs, focus indicators, icons that carry meaning).

## 1. Color tokens

| Token | Hex | Role | Change from brief |
|---|---|---|---|
| `--brand-900` | #064E3B | Footer background, headline emphasis, link and button hover | Gains hover role (see 1.2) |
| `--brand-700` | #047857 | Links, primary buttons, focus ring | None |
| `--brand-600` | #059669 | Large headings and decorative accents only | Loses hover role (see 1.2) |
| `--brand-500` | #10B981 | Decorative rules, decorative icons, reading progress bar | Explicitly not focus rings or control borders |
| `--brand-100` | #D1FAE5 | Tag backgrounds, highlight marks, decorative hairlines | "Subtle borders" limited to decorative dividers |
| `--brand-50` | #ECFDF5 | Section backgrounds, callouts, image fallback field | None |
| `--ink` | #022C22 | Body text, headings | None |
| `--ink-muted` | #4A6A60 | Secondary text: meta, captions, helper text | Derived (see 1.3) |
| `--surface` | #FFFFFF | Page background | None |
| `--line-strong` | #6B8A80 | Input, textarea and checkbox borders | New (see 1.4) |
| `--danger` | #B42318 | Form error text and error borders | New |
| `--danger-bg` | #FEF3F2 | Error message background | New |

Shadow color is a separate RGB triplet token, `--shadow-rgb: 2 44 34` (ink), so shadows tint toward the palette instead of neutral grey.

### 1.1 Contrast table (measured)

| Foreground | Background | Ratio | Normal text | Large text | Non-text 3:1 | Allowed use |
|---|---|---|---|---|---|---|
| ink | surface | 15.15 | Pass | Pass | Pass | Body, headings |
| ink | brand-50 | 14.38 | Pass | Pass | Pass | Callout body |
| ink | brand-100 | 13.36 | Pass | Pass | Pass | Tag text |
| ink-muted | surface | 5.96 | Pass | Pass | Pass | Meta, captions |
| ink-muted | brand-50 | 5.66 | Pass | Pass | Pass | Meta inside callouts |
| ink-muted | brand-100 | 5.26 | Pass | Pass | Pass | Secondary text on tags |
| brand-700 | surface | 5.48 | Pass | Pass | Pass | Links, focus ring |
| brand-700 | brand-50 | 5.21 | Pass | Pass | Pass | Links in callouts |
| brand-700 | brand-100 | 4.84 | Pass | Pass | Pass | Link inside a tag |
| surface | brand-700 | 5.48 | Pass | Pass | Pass | Primary button label |
| brand-900 | surface | 9.72 | Pass | Pass | Pass | Hovered link, emphasis |
| brand-900 | brand-50 | 9.23 | Pass | Pass | Pass | Fallback cover title |
| brand-900 | brand-100 | 8.57 | Pass | Pass | Pass | Selected tag |
| surface | brand-900 | 9.72 | Pass | Pass | Pass | Footer text, hovered button label |
| brand-100 | brand-900 | 8.57 | Pass | Pass | Pass | Footer secondary text |
| brand-600 | surface | 3.77 | **Fail** | Pass | Pass | Large headings only |
| brand-600 | brand-50 | 3.58 | **Fail** | Pass | Pass | Large headings only |
| surface | brand-600 | 3.77 | **Fail** | Pass | Pass | Never as a button fill with normal text |
| brand-500 | surface | 2.54 | **Fail** | **Fail** | **Fail** | Decorative only |
| brand-500 | brand-900 | 3.83 | **Fail** | Pass | Pass | Decorative rule on footer |
| line-strong | surface | 3.77 | n/a | n/a | Pass | Control borders |
| danger | surface | 6.57 | Pass | Pass | Pass | Error text |
| danger | danger-bg | 6.05 | Pass | Pass | Pass | Error message |
| brand-100 | surface | 1.13 | **Fail** | **Fail** | **Fail** | Decorative hairlines only |

### 1.2 Why brand-600 lost the hover role
The brief assigns brand-600 to hover states. Links are brand-700 at body size. Hovering to brand-600 drops the link to 3.77:1, below the 4.5:1 required for normal text, and a white button label on a brand-600 fill fails the same way. Hover now goes darker, to brand-900 (9.72:1), paired with an underline-thickness change so the state is not signalled by color alone. Brand-600 is kept for headings at 24px and up, where 3.77:1 passes.

### 1.3 How ink-muted was derived
Mixed ink toward white and chose a value with headroom on every background it will sit on, not the lightest value that technically passes. #4A6A60 clears 5.2:1 on surface, brand-50 and brand-100. The lightest passing mix (#5C7770) drops to 4.28:1 on brand-100, which would fail inside tags.

### 1.4 Why line-strong exists
WCAG 2.2 SC 1.4.11 requires 3:1 for the visible boundary of form controls. Brand-100 borders are 1.13:1 and brand-500 is 2.54:1, so neither can outline an input. `--line-strong` (#6B8A80, a desaturated emerald) gives 3.77:1 and still reads as part of the palette.

### 1.5 Focus ring
2px solid brand-700 outline with a 2px surface-colored offset (`outline-offset: 2px`). 5.48:1 against white, and the offset keeps it visible on brand-700 buttons. On the brand-900 footer the ring switches to surface (9.72:1). Uses `:focus-visible` only, so mouse clicks do not draw rings.

## 2. Typography

### 2.1 Pairing: Merriweather (headlines) and Inter (body and interface)
Coverage drove the choice. The niche is Nigerian health and data, so headlines and body will carry Yoruba, Igbo and Hausa names and words, plus the naira sign. I tested the actual font files with fontTools against this set:

- Yoruba: Ẹ ẹ Ọ ọ Ṣ ṣ, vowels with grave and acute, Ń ń Ǹ ǹ Ḿ ḿ
- Igbo: Ị ị Ụ ụ Ṅ ṅ
- Hausa: Ɓ ɓ Ɗ ɗ Ƙ ƙ Ƴ ƴ ʼ
- Combining grave, acute, macron and dot below (U+0300, U+0301, U+0304, U+0323)
- ₦ ≥ ≤ ± × − ° µ and curly quotes

Results:

| Font | Result |
|---|---|
| Inter | Full coverage |
| Merriweather (2023 variable, opsz) | Full coverage |
| Playfair (v2, opsz) | Full coverage |
| Gentium Book Plus | Full coverage |
| Source Sans 3 | Missing Ƙ ƙ Ƴ ƴ |
| Source Serif 4, Literata, Crimson Pro, Spectral, Public Sans | Missing all Hausa hooked letters |
| Newsreader, IBM Plex Sans | Missing Hausa letters, Ṣ ṣ, Ṅ ṅ |
| Fraunces | Missing Hausa letters, Ṅ ṅ, combining dot below |
| Lora | Missing Hausa letters, Ṣ ṣ, Ṅ ṅ, and ₦ |
| Noto Serif | Missing ≥ ≤ |

A missing glyph renders in a fallback font, so a headline about Ɗan Fodio or Ọ̀ṣun would show mismatched letters. That eliminates most editorial serifs.

**Merriweather** is the headline face. It was drawn for screens, holds up on low-density Android displays, and its optical-size axis tightens and sharpens it at display sizes, so headlines feel considered rather than bookish. Its sturdiness reads as calm authority, which suits health journalism better than high-contrast fashion serifs.

**Inter** is the body and interface face. It has the widest coverage tested, tabular figures for data tables (`font-variant-numeric: tabular-nums`), and stays very legible at 17 to 18px.

Alternative on record: Playfair (v2) for a more dramatic, high-contrast headline voice. It is more expressive and more "magazine", but its thin strokes suffer on cheap screens at mid sizes. If the client wants more drama, it swaps in via one token.

### 2.2 Weights and files
- Inter: 400, 600, plus 400 italic for `<em>` in body text. Italic is a style, not a third weight. Synthetic italics look broken in long-form text.
- Merriweather: 400 and 700. No italic. Pull quotes use 400 roman at large size.
- Total: 5 font files on first visit at most. Phase 1 measures real bytes and decides between static weights and the variable file (the variable file is needed for the opsz axis). Either way the post page stays inside the 500KB budget.

### 2.3 Subsets (non-obvious, verified)
Google Fonts puts ẹ ọ ị ụ (U+1EA0 to U+1EF9) and the combining dot below (U+0323) in the **vietnamese** subset, not latin-ext. Latin-ext covers Ṣ ṣ Ṅ ṅ, the Hausa hooked letters, ₦ and Ǹ Ḿ. next/font must therefore load `['latin', 'latin-ext', 'vietnamese']`. Browsers only download a subset when the page uses one of its characters (via `unicode-range`), so this costs nothing on pages without those letters. ≥ and ≤ (U+2264, U+2265) are in none of these subsets. Phase 1 either finds a subset that includes them or self-hosts a custom subset with next/font/local.

### 2.4 Type scale
Mobile values at 360px, desktop at 1280px and up, interpolated with `clamp()` between. Line heights produce multiples of 8px or 4px where practical.

| Token | Family / weight | Mobile | Desktop | Line height | Tracking | Use |
|---|---|---|---|---|---|---|
| `display` | Merriweather 700, opsz max | 36px | 56px | 1.1 | -0.015em | Featured story headline on home |
| `h1` | Merriweather 700 | 32px | 48px | 1.15 | -0.01em | Post headline, page titles |
| `h2` | Merriweather 700 | 26px | 32px | 1.25 | -0.005em | Section heads in body |
| `h3` | Inter 600 | 20px | 22px | 1.35 | 0 | Sub-sections, card titles (large) |
| `h4` | Inter 600 | 18px | 18px | 1.4 | 0 | Card titles (small), labels |
| `lede` | Inter 400 | 19px | 21px | 1.55 | 0 | Post summary, page intros |
| `body` | Inter 400 | 17px | 18px | 1.65 | 0 | Article body |
| `ui` | Inter 400 / 600 | 16px | 16px | 1.5 | 0 | Buttons, inputs, nav |
| `meta` | Inter 400 | 15px | 15px | 1.5 | 0 | Byline, dates, captions |
| `overline` | Inter 600 | 13px | 13px | 1.4 | 0.08em, uppercase | Pillar tags, section labels |
| `quote` | Merriweather 400 | 24px | 30px | 1.35 | -0.005em | Pull quotes |

Inputs stay at 16px minimum so iOS does not zoom on focus.

Measure: prose is `max-width: 65ch` (about 610px at 18px Inter). Headlines may run wider, up to 20ch more, so long titles break into two or three lines instead of five.

## 3. Spacing (8px grid)

| Token | Value | Typical use |
|---|---|---|
| `space-0` | 0 | |
| `space-0.5` | 4px | Icon to label gap, hairline offsets only |
| `space-1` | 8px | Tight stacks (meta rows) |
| `space-2` | 16px | Mobile gutter, paragraph spacing inside cards |
| `space-3` | 24px | Tablet gutter, card padding |
| `space-4` | 32px | Desktop gutter, block spacing in prose |
| `space-6` | 48px | Between groups inside a section |
| `space-8` | 64px | Section spacing on mobile |
| `space-12` | 96px | Section spacing on desktop |
| `space-16` | 128px | Masthead and footer breathing room on desktop |

Paragraph spacing in prose is 1em of the body size, which lands on the 8px rhythm closely enough at 17 and 18px. Headings in prose take `space-6` above and `space-2` below so they bind to what follows.

## 4. Radius

| Token | Value | Use |
|---|---|---|
| `radius-none` | 0 | Images in prose, rules |
| `radius-sm` | 4px | Inputs, badges, tags, code |
| `radius-md` | 8px | Buttons, cards, callouts, cover images, dialogs |
| `radius-full` | 9999px | Avatars, the progress bar track |

Two working radii only (4 and 8) keep the system consistent.

## 5. Shadows
Used only where an element floats above content.

| Token | Value | Use |
|---|---|---|
| `shadow-none` | none | Default for cards. Cards are separated by space and hairlines, not shadow |
| `shadow-sm` | `0 1px 2px rgb(var(--shadow-rgb) / 0.06)` | Sticky header after scroll, card hover |
| `shadow-md` | `0 1px 2px rgb(var(--shadow-rgb) / 0.04), 0 4px 12px rgb(var(--shadow-rgb) / 0.06)` | Toast, tooltip, dropdown |
| `shadow-lg` | `0 2px 4px rgb(var(--shadow-rgb) / 0.05), 0 12px 32px rgb(var(--shadow-rgb) / 0.10)` | Dialog, mobile menu sheet |

## 6. Borders and rules

| Token | Value | Use |
|---|---|---|
| `border-hairline` | 1px solid `--brand-100` | Dividers between list items and cards (decorative) |
| `border-rule` | 1px solid `--brand-500` | Editorial rules: above section labels, under the masthead |
| `border-rule-strong` | 2px solid `--brand-500` | Left rule on pull quotes and key takeaways |
| `border-control` | 1px solid `--line-strong` | Inputs, textareas, checkboxes |
| `border-control-focus` | 2px solid `--brand-700` | Focused control (plus ring) |
| `border-error` | 1px solid `--danger` | Invalid control |

On screens with device pixel ratio 2 and up, decorative hairlines render at 0.5px via `min-resolution` so they stay fine on high-density phones.

## 7. Breakpoints and layout

| Token | Min width | Layout |
|---|---|---|
| base | 0 (design at 360) | Single column, 16px gutters |
| `sm` | 480px | Larger type steps begin |
| `md` | 768px | 24px gutters, two-column card grid |
| `lg` | 1024px | 32px gutters, sticky TOC appears, three-column grid |
| `xl` | 1280px | Max content width 1200px, centered with fluid side margins |

Tap targets are at least 44 by 44px, including inline icon buttons (padding expands the hit area, not the icon). Every image and embed reserves its box with `aspect-ratio` or explicit dimensions so CLS stays at zero.

## 8. Motion

| Token | Value |
|---|---|
| `duration-fast` | 150ms (hover color, underline) |
| `duration-base` | 200ms (focus, menu open) |
| `duration-slow` | 250ms (section fade-up) |
| `ease-out` | `cubic-bezier(0.2, 0, 0, 1)` |

Section fade-up: 8px translate plus opacity, once, triggered by IntersectionObserver in one tiny shared client component. Content is visible by default and only animates when JS and motion are allowed, so nothing is hidden if JS fails. `prefers-reduced-motion: reduce` disables all transforms and keeps color transitions only. The reading progress bar is a 2px brand-500 line under the sticky header, driven by CSS scroll-driven animation where supported and a passive scroll listener otherwise.

## 9. Imagery
- Cover images: 3:2 everywhere (cards, hero, post header), center-weighted on the focal point set in Payload. One ratio keeps grids calm.
- In-body images: natural ratio, max prose width, caption in `meta` below with source credit.
- OG images: 1200 by 630, generated.
- **Fallback cover (no image):** a brand-50 field with a deterministic "data rule" pattern seeded from a hash of the title: 5 to 9 horizontal hairline bars of varying length in brand-100 and brand-500, like an abstract bar chart, aligned to the 8px grid. The pillar name sits in `overline` at the bottom left in brand-900. It is an inline SVG generated on the server (no image request, no layout shift), so every post looks intentional and the motif ties to "health and data".

## 10. Visual direction

### 10.1 Home, 360px
- **Header (56px tall):** wordmark in Merriweather 700 at 20px on the left, search icon and a "Menu" text button on the right (44px targets). A 1px brand-500 rule runs full width under it. On scroll it gains `shadow-sm` and the rule fades.
- **Masthead:** no hero banner. A single line of `lede` text in ink-muted states what the publication is (the client's tagline, for example "Evidence on health in Nigeria, explained with data."), left aligned, with 32px above and 48px below.
- **Featured story:** the dominant element. The 3:2 cover runs edge to edge inside the gutter with `radius-md`, then the pillar overline in brand-700, then the `display` headline in ink (36px, usually 3 to 4 lines), then a two-line excerpt in `lede`, then byline and reading time in `meta`. Nothing competes with it in the first viewport.
- **Recent posts:** a vertical list of medium PostCards, each a row of text on the left and a 96px square thumbnail on the right, separated by brand-100 hairlines with 24px padding. Titles in `h4`, one meta line. The list reads like a newspaper index rather than a stack of cards.
- **Pillar strip:** a section on brand-50, full bleed, 64px vertical padding. The overline "Explore by topic", then the 3 or 4 pillars as stacked rows: pillar name in Merriweather 26px, a one-sentence description, and an arrow link. A brand-500 rule above each row.
- **Newsletter:** white again. Merriweather `h2` "The weekly briefing", one sentence of value, an email input (full width, 48px tall) and a primary button stacked under it. The consent line in `meta` sits right below.
- **Series highlights:** each series as a numbered block: a large brand-600 numeral (it is large text, so 3.77:1 passes), the series title, and "4 parts" meta.
- **Footer:** brand-900 field, white wordmark, link columns stacked, brand-100 secondary text, a brand-500 rule at the top edge.
- White dominates: only the pillar strip and footer are tinted.

### 10.2 Home, 1280px
- Content max 1200px, 32px gutters. Header is a single row: wordmark left, pillar links center-left in `ui`, search and "Subscribe" (secondary button) right.
- **Featured story** becomes a 12-column split: cover in columns 1 to 7, text in columns 8 to 12, vertically centered, headline at 56px. The excerpt sits under the headline and the byline under that.
- **Recent posts:** a grid of small PostCards (3:2 image, overline, `h3` title, meta) separated by whitespace and a hairline above each row. No boxes, no shadows. The first row uses one large card beside two stacked small ones to avoid the uniform three-up row the brief warns against; later rows are three-up.
- **Pillar strip:** brand-50 band, pillars as a 4-column row of text blocks with brand-500 top rules, no icons.
- **Newsletter:** a two-column band: headline and value sentence on the left, inline input plus button on the right on one line.
- **Series:** horizontal list with big numerals.
- Vertical rhythm: 96px between sections, so the page feels unhurried.

### 10.3 Post, 360px
- Sticky slim header with the 2px reading progress bar on its bottom edge.
- Breadcrumb (`meta`): Home / Pillar.
- Pillar overline in brand-700, then the `h1` headline (32px, ink, left aligned), then the `lede` excerpt in ink-muted.
- **Byline block:** 40px avatar, author name in `ui` 600 with credential after it ("Dr. A. Bello, MBBS, MPH"), then "8 min read, updated 3 Nov 2026" in `meta`. If the post was medically reviewed, a second line names the reviewer.
- Cover image full width inside the gutter, caption below.
- **Summary:** "In brief" overline, 3 bullets on brand-50 with a 2px brand-500 left rule.
- **Table of contents:** a collapsed disclosure ("On this page: 6 sections") with a chevron. It opens inline, not as an overlay.
- **Body:** Prose at 17px/1.65 inside 16px gutters. Links in brand-700 with a 1px underline offset 3px. H2s in Merriweather with 48px above. Pull quotes break to full width with a brand-500 left rule. Tables scroll horizontally inside their own container with a visible edge fade, never the page.
- **Inline subscribe** near 40 percent: a quiet brand-50 card with one sentence and an email field, about 180px tall.
- After the body: key takeaways, then the share bar (four 44px icon buttons with text labels for screen readers), end-of-post subscribe CTA, Preferred Sources block (one sentence plus a text link), corrections in a bordered note if any, references as a numbered list at `meta` size, related posts (3 medium cards), and next in series as a full-width link card.

### 10.4 Post, 1280px
- A 12-column grid. Prose sits in columns 4 to 9 (about 65ch). The headline spans columns 3 to 10 so it can be wider than the text.
- The **TOC** is sticky in columns 1 to 3 (left rail), starting at the body. The current section is marked with a brand-700 2px left marker and ink text, the others in ink-muted.
- The right rail (columns 10 to 12) stays empty on purpose. The empty rail lets pull quotes and figures break out to column 10 or 11.
- The share bar becomes a vertical icon column beside the headline area, not sticky, so it never covers text.
- Cover image spans columns 3 to 10 at 3:2.
- Related posts at the end become a 3-column row.

### 10.5 What it must not look like
No gradients, no glass, no colored card grids, no centered body text, no emoji, no stock "doctor with clipboard" hero. Emerald appears as thin lines, links and one primary button per view. If a screenshot shows emerald on more than roughly 10 to 15 percent of the pixels outside the footer, it is too much.
