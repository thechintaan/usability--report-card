# Aubergine Report Card — Visual Style Reference

Extracted from Aubergine's existing usability report outputs. Use this alongside the reference screenshot images to ensure Claude Design matches the house style exactly rather than inventing its own.

---

## Color tokens

| Token | Hex | Used for |
|---|---|---|
| Score page bg | `#E8614D` | Full-bleed background on the score/summary page |
| Critical | `#CF3636` | Red dot · card left-border · column accent |
| Minor | `#D97706` | Amber dot · card left-border · column accent |
| Works well | `#16A34A` | Green dot · card left-border · column accent |
| Critical soft | `#FEF2F2` | Light tint behind Critical scorecard column |
| Minor soft | `#FFFBEB` | Light tint behind Impact scorecard column |
| Well soft | `#F0FDF4` | Light tint behind Opportunities scorecard column |
| Text primary | `#1A1917` | All body copy |
| Text soft | `#5C5B57` | Secondary copy, labels |
| Text faint | `#9A9994` | Tags, metadata |
| Border | `#E8E8E5` | Card borders, column dividers |
| Card bg | `#FFFFFF` | All finding cards |
| Page bg | `#F8F8F7` | Page background outside cards |

---

## Finding card anatomy

```
┌─ 3px solid [severity color] ──────────────────────────────┐
│  ● #N  Element Name                                        │
│  Plain-language issue title in regular weight              │
│  [Heuristic Tag]  [Heuristic Tag]                         │
│                                                            │
│  Issue                                                     │
│  One or two sentences describing the problem,             │
│  screen-specific and plain language.                       │
│  ─────────────────────────────────────────────────────    │
│  Impact                                                    │
│  One or two sentences on the consequence for the user.    │
└────────────────────────────────────────────────────────────┘
```

- Left border: 3px solid, severity color
- Severity dot: 8px circle, severity color, top-left beside the number
- Element name: bold, 14–15px
- Title: regular weight, 13px, text-soft color
- Heuristic tags: small pill shape, ~11px, faint background, 1px border
- `Issue` / `Impact` labels: ALL CAPS, 10–11px, letter-spaced, text-faint color
- Body text: 12–13px, text-soft color, 1.5 line height
- Works Well cards: no Issue section — just Impact (positive framing)
- Separator between Issue and Impact: 1px horizontal rule, border color

---

## Annotation badges (on screenshots)

- Circle, 28–32px diameter
- Fill: severity color (critical red / minor amber / well green)
- Number: white, monospace, 11–12px
- Border: 2px solid white
- Shadow: `0 2px 8px rgba(0,0,0,0.25)`
- Positioned at the center of the UI element they reference
- Multiple findings on one region: use combined labels (e.g. "1,2") or stack with a slight offset

---

## Score / summary page

- Full-bleed background: score page coral `#E8614D`
- Page label: "USABILITY ASSESSMENT SUMMARY / SCORE" in small caps, white, top-left
- Score percentage: very large (120–160px), white, bold — the dominant element
- "Usability Score*" label: large, white, beside or beneath the number
- Asterisk footnote: "*Based on Aubergine's 15-heuristic rubric" at bottom
- Three white cards in a row below the score:

```
┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│  Critical issues    │  │  Impact             │  │  Opportunities      │
│  ─── red accent ─── │  │  ─── amber accent ──│  │  ─── green accent ──│
│                     │  │                     │  │                     │
│  · Heuristic A      │  │  · Consequence 1    │  │  · Fix action 1     │
│  · Heuristic B      │  │  · Consequence 2    │  │  · Fix action 2     │
│  · Heuristic C      │  │                     │  │  · Fix action 3     │
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘
```

- Each column has a colored 3–4px top accent line (not the full border)
- Bullet items: 13–14px, text-primary color

---

## Per-screen finding pages

- Page label top-left: "HOMEPAGE" / "CHECKOUT" etc. in small caps
- Severity legend top-left: `● Works well  ● Minor concern  ● Critical issue` in the three severity colors
- Screenshot: centered in the right ~65% of the page, at a comfortable scale
- Finding cards: left column, stacked vertically, each card numbered sequentially
- Annotation badges: overlaid on the screenshot image at the corresponding element

---

## Sidebar branding

- Left edge of every page: Aubergine wordmark + "× [Project Name]" rotated 90° counter-clockwise
- Text: ~12px, text-faint color
- Positioned at the vertical center of the left margin

---

## Layout grid

- Page size: 1440 × 900px (widescreen slide format) or A4 landscape
- Margins: 48px all sides
- Finding column: ~380–420px wide on the left
- Screenshot area: remainder (right side), centered within its column
- Card gap: 16px between cards
- Scorecard column gap: 24px between the three columns

---

## What not to do

- Do not use Material Design card shadows or Google-style elevation
- Do not use a dark sidebar or dark-mode palette
- Do not add decorative elements not present in the reference
- Do not use rounded page corners or gradient backgrounds (except the score page)
- Do not use emoji in the report — severity is communicated through color and shape only
