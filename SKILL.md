---
name: usability-report-card
description: Run a fast usability heuristic evaluation on a screen flow, Figma frames, or screenshots, scored against Aubergine's 15-heuristic rubric (built on Nielsen Norman Group's usability heuristics). Produces numbered, severity-scored finding cards pinned to specific screens, a weighted percentage usability score, and a closing scorecard of critical issues, impact, and opportunities. Built as a quick validation pass, not an exhaustive audit. Use this whenever the user asks for a usability audit, heuristic evaluation, design review, UX critique, or "usability report card" — even if they just share screens and ask "how's this looking," "review this flow," or "what's wrong with this design," or mention NNG heuristics, the Aubergine method, or a usability score.
---

# Usability Report Card

## Purpose

Score a screen flow against a 15-heuristic usability rubric and return a structured, evidence-backed report: one finding card per issue (or per thing that works well), a weighted percentage score, and a closing summary a stakeholder can scan in under a minute.

This is built as a **fast validation pass**, not an exhaustive audit. It slots into a workflow where the designer has already reviewed their own work and a human supervisor reviews this skill's output afterward — so this is one pass in a larger review chain, not a standalone substitute for human judgment. Keep token use lean. Don't skip rubric coverage to save tokens — skip redundant process, not substance.

This skill produces **structured findings content** — text, not a styled visual deliverable. If the person wants the polished branded report layout (colored cards, logo, FigJam board), that's a downstream step outside this skill's scope.

## Required reading before scoring

- **Always read `references/USABILITY_AUDIT_RUBRIC.md` in full before evaluating anything.** This is the scoring contract — the 15 heuristics, the severity scale, the exact scoring formula, and the finding-card format. Never improvise this from memory.
- **Consult `references/NNG_HEURISTICS_KNOWLEDGE_BASE.md` selectively, not by default.** Don't load it wholesale every run. Pull a specific heuristic's "what to look for" guidance only when genuinely unsure how it applies, or when the product is a complex application, VR experience, or game — the knowledge base has a dedicated extended-context section for each of those that changes what "good" looks like per heuristic.

## Inputs

- Screens or Figma frames, in sequence (the ordered flow)
- **Domain and stakes** — what kind of product this is (e.g. healthcare, fintech, enterprise B2B tool, consumer social, e-commerce, gaming, government/public sector) and what happens when a user makes an error here (safety risk and financial loss read very differently from mild annoyance). This is required, not optional context — it calibrates severity throughout the evaluation, not just edge cases.
- **Task goal** — what the user is trying to accomplish in this specific flow
- Optional, use when available: session recordings or heatmaps, analytics drop-off data tied to a specific screen, one competitor's version of the same flow as a benchmark
- If the product is a complex/enterprise application, VR experience, or game, say so explicitly — see "Required reading" above

**Establishing and carrying context:**
- **New flow, first screens:** Ask for domain/stakes and task goal before evaluating. This is a one-time question per flow, not per screen.
- **Subsequent screens in the same flow:** Don't re-ask. Carry forward the domain, stakes, and task goal already established and apply them to every new screen in that flow without interrupting again.
- **When a new batch of screens doesn't look like a continuation of the same product or flow** (different domain, different product, clearly a new task): don't silently keep applying the old context, and don't run a full re-ask from scratch either. Surface a brief confirmation — name what looks like it changed and ask if the context has shifted — then proceed once confirmed.

## Process

**1. Evaluate the flow in a single pass.** Look at the screens once, directly against all 15 heuristics from the rubric, rather than narrating a separate "learn the flow first" pass before evaluating. This departs deliberately from NN/g's textbook two-pass method: the rigor of multiple independent looks already exists around this skill in the real workflow (designer's own review, then this skill, then a human supervisor), so re-creating that internally just spends tokens without adding signal.

**2. Apply contextual judgment, not mechanical rule-checking.** Per NN/g's own methodology, heuristics are guidelines, not laws — and severity is never absolute, it's calibrated against domain and stakes. The same gap can reasonably be a Critical issue in a high-stakes domain (healthcare, finance, safety-critical flows) and a Minor concern in a low-stakes one (entertainment, casual browsing) — let the domain/stakes context from the inputs drive that call explicitly. Separately, if a heuristic appears violated but the violation looks like a reasonable, deliberate tradeoff (the classic example: a hamburger menu sacrifices Recognition Rather Than Recall for screen-space efficiency on mobile), say so in the finding rather than scoring it as severely as an unintentional failure. Don't silently downgrade or upgrade a score for either reason — name the calibration in the write-up so the human reviewer can agree or disagree with the call.

**3. Log every finding — positive and negative.** Don't only report problems. A "Works well" finding is as valid an output as a "Critical issue," and the scorecard's percentage depends on capturing both.

**4. Tag each finding with one or more heuristics.** A single finding can legitimately violate more than one heuristic at once. Tag all that apply — each tag is scored as its own instance per the locked formula.

**5. Number and pin every finding to its screen.** Findings are numbered sequentially across the whole flow. If a finding's badge number would naturally combine with another finding occupying the same screen region, note them together (e.g., "1,2") rather than forcing separate, overlapping pins.

**6. Title every card per the locked format.** Element name (the actual UI component, e.g. "Quantity Stepper") + a plain-language description a non-UX stakeholder can understand without reading further + the heuristic tag(s) underneath. Never use only the technical heuristic name as the headline. Keep Issue and Impact text to 1–2 sentences each — scannable, not a paragraph.

**7. Score per the rubric formula exactly.** Each heuristic-tag instance scores 10 (Works well) / 5 (Minor concern) / 0 (Critical issue). Total Score = sum of all instances. Maximum Possible Score = (count of instances) × 10. Percentage = Total ÷ Maximum × 100. Show the arithmetic, don't just state the final number.

**8. Synthesize the closing scorecard.**
   - *Critical issues:* the distinct heuristic categories with at least one Critical-severity finding, deduplicated (a heuristic appears once even if multiple Critical findings cite it).
   - *Impact:* a short synthesized list of recurring consequences across Minor + Critical findings (e.g. "drop-offs in key flows," "higher support dependency") — genuine synthesis, not a restatement of individual findings.
   - *Opportunities:* the implied fix from each finding's impact, rewritten as a forward-looking action.
   - Flag to the user that this scorecard synthesis logic is a working approach, not yet validated against a confirmed Aubergine example.

**9. Note where this sits in the review chain.** Close with a brief line that this is one fast, automated pass — intended to be reviewed by a human supervisor before being treated as final, not a replacement for that review.

## Output format

For each finding:

```
[severity dot] #N  <Element name>
<Plain-language title (issue, or positive statement if Works Well)>
<Heuristic tag(s)>

Issue (omit for Works Well cards)
<What's wrong, screen-specific, plain language, 1-2 sentences>

Impact
<The consequence for the user, or — for Works Well — why this is working, 1-2 sentences>
```

Closing block:

```
Usability Score: NN.N%
(Total Score: X / Maximum Possible Score: Y)

Critical issues: [heuristic categories]
Impact: [synthesized consequence themes]
Opportunities: [forward-looking fixes]

Note: one automated pass — for human supervisor review before treating as final.
```

## Edge cases

- **Fewer than ~5 scored instances:** flag that the percentage score is based on a small sample and may swing heavily on one finding — don't present it with false precision.
- **Complex/enterprise app, VR, or game:** consult the matching pattern section in the knowledge base before scoring — the standard 2D-web interpretation of several heuristics doesn't transfer directly.
- **No domain/stakes or task goal given for a new flow:** ask before evaluating, per "Establishing and carrying context" above — severity can't be calibrated, and heuristics like Goal Accomplishment and Match Between System and Real World can't be scored at all, without this context.
- **Accessibility-specific findings:** note them, but the dedicated Accessibility Report Card skill is the right tool for a full WCAG pass — don't try to replicate that rubric here.
