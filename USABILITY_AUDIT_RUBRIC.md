# Usability Audit Rubric — Aubergine Method

Adapted from Aubergine's heuristic evaluation framework, itself based on Nielsen Norman Group's usability heuristics, rewritten in first-person voice and expanded from 10 to 14 dimensions — plus Recognition Rather Than Recall restored as a 15th, kept in NN/g's original wording (see note under the heuristics table).

---

## Severity scale

Every finding is scored on three states, not a 1–10 scale per finding:

| State | Color | Score | Meaning |
|---|---|---|---|
| Works well | Green | 10 | The heuristic is satisfied. No friction observed for this element/flow. |
| Minor concern | Amber | 5 | The heuristic is partially undermined — causes friction or confusion, but doesn't block the task. |
| Critical issue | Red | 0 | The heuristic is clearly violated — blocks the task, causes errors, or creates serious confusion. |

---

## Scoring formula

Each **heuristic tag on each finding** is one scored instance — a finding tagged with two heuristics produces two scored instances, both inheriting that finding's severity.

```
Total Score = sum of all scored instances (10 / 5 / 0 each)
Maximum Possible Score = (number of scored instances) × 10
Percentage = (Total Score ÷ Maximum Possible Score) × 100
```

**Worked example** (3 findings, 5 scored instances):

| Finding | Severity | Tags | Instances scored |
|---|---|---|---|
| Information Structure | Works well | Aesthetic integrity | 10 |
| Missing Information | Minor concern | Journey & Workflow, Flexibility and efficiency of use | 5, 5 |
| Hidden Information | Critical issue | Flexibility and efficiency of use, Goal accomplishment & satisfaction | 0, 0 |

Total Score = 10+5+5+0+0 = 20. Maximum = 5×10 = 50. **Percentage = 40%.**

The denominator is the count of scored instances actually observed in that audit — not fixed to 14. An audit with more findings, or more multi-tagged findings, has a larger denominator; this is expected and not normalized away.

---

## The 15 heuristics

Each of the first 14 is written in first-person — the voice the model should reason from when evaluating: *"would I, the user, experience this as true?"* Heuristic #15 (Recognition Rather Than Recall) was restored from NN/g after being absent from the original 14, and intentionally keeps NN/g's original third-person wording rather than being rewritten into the first-person style — see note below the table.

| # | Heuristic | Definition |
|---|---|---|
| 1 | **Information architecture** | Organization and hierarchy. When I look for something, am I able to find it at the place where I logically expect it to be? |
| 2 | **Journey and workflow** | The navigation mechanism. While following a set of steps through the process, am I able to independently find my way? |
| 3 | **Match between system and real world** | Speak the established language. Am I able to easily grasp the core structure, concepts, and phrases used in the product? |
| 4 | **Goal accomplishment and satisfaction** | Achievement and trust. When I am working on a task, are my questions and insecurities addressed well? Can I complete my task accurately? |
| 5 | **Visibility of system status** | Clear communication and acknowledgment. If the system is doing something, am I informed, so I don't have to keep guessing? |
| 6 | **Flexibility and efficiency of use** | For experts and novices. Can I accomplish my frequent actions faster? Can I tailor the system to my goals? |
| 7 | **Aesthetic integrity** | Visually pleasing and welcoming. Does the simplicity, beauty, and delight in the product create a lasting impression that makes me want to come back? |
| 8 | **Consistency & standards** | Guidelines add to clarity. Can I observe consistent patterns of words, visuals, and interactions that help me predict the system's behavior? |
| 9 | **Accommodation** | Accessibility, clarity, adaptability. If I am color-blind, or accessing the product on a phone browser, can I easily use it? |
| 10 | **Human limitations** | Design for human capacity. Does the product accommodate my cognitive, visual, and other sensory limits without overwhelming me? |
| 11 | **User control** | Give the power to the user. If I put myself into a situation accidentally (e.g. deleting something), do I have enough controls to handle it? |
| 12 | **Error prevention** | Minimize mistakes. Is the system designed to prevent errors (e.g. a wrong email address) from my side? |
| 13 | **Error resolution** | Ability to resolve. Are error messages easy to understand, and do they offer next steps to overcome the situation? |
| 14 | **User support** | Stand beside the user. Is the product onboarding and guiding me when I'm new? Will it be there when I'm stuck? |
| 15 | **Recognition Rather Than Recall** *(NN/g original wording)* | Minimize the user's memory load by making elements, actions, and options visible. The user should not have to remember information from one part of the interface to another. Information required to use the design should be visible or easily retrievable when needed. |

**Note on #15:** unlike heuristics 1–14, this one is presented in NN/g's original third-person definition rather than rewritten into Aubergine's first-person voice. This was restored after review — it was present in Aubergine's own example scorecard but missing from the 14-heuristic definition set — and kept in its original form deliberately, since it's a restoration rather than an Aubergine-authored heuristic.

---

## Finding card format

Every finding — regardless of severity — is pinned to a specific region of a specific screen via a shared number (e.g. badge "3" on the screenshot matches card "#3"; one badge can map to multiple findings, e.g. "1,2," when two issues live in the same region).

**Works well** cards:
```
[severity dot] #N  <Element name>
<Plain-language positive statement>
<Heuristic tag(s)>

Impact
<Why this works — what it gets right for the user>
```

**Minor concern / Critical issue** cards:
```
[severity dot] #N  <Element name>
<Plain-language issue title>
<Heuristic tag(s)>

Issue
<What's wrong, described in plain language, screen/element-specific>

Impact
<The consequence for the user — confusion, errors, drop-off, lost trust>
```

Title convention (locked): the **element name** (e.g. "Pills," "Quantity Stepper," "Banners") is always shown, paired with a **plain-language issue title** that a non-UX stakeholder can understand without reading the Issue/Impact body — e.g. *Pills → "Subscription and one-time purchase options look identical"*. The heuristic tag(s) stay underneath for traceability and roll-up scoring; they are not the headline.

---

## Closing scorecard (proposed — needs your confirmation)

The report ends with a single percentage plus three synthesized columns. My proposed derivation logic, since this wasn't explicit in the reference deck:

- **Critical issues** — the distinct heuristic categories (not individual findings) that had at least one Critical-severity instance, deduplicated. (E.g. "Consistency & Standards" appears once even if 3 separate Critical findings cited it.)
- **Impact** — a short synthesized list of the recurring *consequences* described across Minor + Critical findings (e.g. "Drop-offs in key flows," "Higher support dependency") — this is the one genuinely abstractive step, summarizing patterns rather than restating findings.
- **Opportunities** — the implied fix in each finding's Impact line, rewritten as a forward-looking action (e.g. "Information overload" → "Simplify input + validation").

**Flagging directly:** I don't have a reference example of this synthesis logic being applied correctly — only the output shape. If Aubergine has a more specific rule for how these three columns get populated (e.g. is "Impact" always exactly 3 bullets, is there a minimum finding count before a heuristic counts as "Critical issues"-worthy), that needs to come from you before this part of the skill is reliable. Everything above the scorecard (severity scale, scoring formula, the 15 heuristics, card format) is locked.
