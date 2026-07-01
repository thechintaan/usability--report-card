# Claude Design Brief — Usability Report Card

## What you are making

A visual usability report in Aubergine's house style. The report covers one product screen or flow. It has three types of pages:

1. **Per-screen finding pages** — the screenshot centered on the page, numbered annotation badges pinned to each finding on the image, and a column of finding cards on the left.
2. **Summary / score page** — a large usability percentage score, three-column scorecard (Critical issues · Impact · Opportunities).
3. *(Optional)* **Heuristics reference page** — the 15 heuristics used as the evaluation lens.

Use the attached reference screenshots (from Aubergine's own reports) as the visual target. Use the attached `FINDINGS.json` file as the content to populate the report with.

---

## Visual style (match the reference screenshots precisely)

**Color palette**
- Background (all pages): `#FFFFFF` / `#F8F8F7`
- Score page background: `#E8614D` (coral-red) or match the reference exactly
- Critical severity: `#CF3636` (red dot, card left-border, column header accent)
- Minor concern: `#D97706` (amber)
- Works well: `#16A34A` (green)
- Scorecard column backgrounds: very light tints of the above — near-white with a faint hue
- Aubergine brand: near-black with slight warmth — `#1A1917` for text

**Typography**
- Display / headings: clean geometric sans (match reference — appears to be a modern grotesque)
- Body: same family, regular weight, high legibility
- Score percentage: very large, bold — the biggest typographic element on the score page
- Heuristic tags: small, pill-shaped, subtle background

**Finding cards**
Each card has:
- A 3px colored left border (severity color)
- A small colored dot (same severity color) top-left
- `#N` number in small monospace
- **Element name** in bold (e.g. "Quantity Stepper")
- Plain-language title in regular weight beneath it
- One or more heuristic tag pills (small, rounded, subtle)
- `Issue` label + body text (omit for Works Well cards)
- `Impact` label + body text

Cards sit in a left or right column. The screenshot occupies the opposing column, with numbered circular annotation badges sitting over it — same color as the card's severity.

**Annotation badges on screenshots**
- Circular, 28–32px diameter
- Filled with severity color, white number
- White 2px border
- Subtle drop shadow
- Positioned at the exact UI element they reference

**Score page**
- Full-bleed coral/red background
- Usability score percentage in very large white type (the hero element)
- "Usability Score*" label beside or beneath it
- Three white cards below in a row:
  - Critical issues (red accent line)
  - Impact (amber accent line)
  - Opportunities (green accent line)
- Each card has a short bulleted list

**Sidebar / branding**
- Aubergine logo + "× [Project Name]" rotated 90°, positioned on the left edge
- Subtle, doesn't compete with content

---

## Content source

All copy, findings, scores, and scorecard content comes from the attached `FINDINGS.json`. Do not invent findings or scores — use exactly what is in the JSON.

Key fields to map:
- `meta.product` → project name in sidebar and header
- `meta.screen` → page title
- `score.percentage` → the big number on the score page
- `findings[]` → one card per finding, in `id` order
- `scorecard.critical_issues` → Critical column bullets
- `scorecard.impact_themes` → Impact column bullets
- `scorecard.opportunities` → Opportunities column bullets

---

## Pages to produce

**Page 1 — Score summary**
Use `score.percentage`, `scorecard.*`. Full coral background, large score, three-column card grid below.

**Page 2 onwards — Per-screen findings**
Group findings by screen if multiple screens are present (use `meta.screen`). On each finding page: screenshot on one side (upload the actual screenshot if provided), finding cards on the other, annotation badges overlaid on the screenshot at approximate positions.

If no screenshot is uploaded for a particular screen, leave a clearly labeled placeholder box in its position rather than omitting the layout.

---

## Do not do

- Do not use generic card UI or Material Design defaults — match the Aubergine reference style exactly
- Do not invent additional findings, heuristics, or scores not present in the JSON
- Do not use lorem ipsum — all text must come from the JSON
- Do not use a dark background except for the score page
