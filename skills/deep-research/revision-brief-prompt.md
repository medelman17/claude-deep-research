# Revision Brief Generation Template

Use this template inline (do NOT dispatch a separate agent) to generate a revision brief from the evaluator's output.

Read the 3 revision prompt exemplars at `../resources/exemplars/revisions/` for quality reference before generating.

---

Generate a revision brief from the following evaluation. Categorize each issue by failure type and create targeted follow-up sections.

## Evaluation Output

{EVALUATION_OUTPUT}

## Revision Mode: {REVISION_MODE}

LIGHT = Accept with caveats (1-3 targeted fixes)
STANDARD = Revise (3-6+ issues across multiple failure types)

## Instructions

For each issue in the evaluator's "Follow-Up Needed" and "Missing Coverage" sections:

1. **Classify** by failure type: UNANSWERED, STALE, HAND-WAVED, CONTRADICTORY, MISSING DELIVERABLE, or UNVERIFIED

2. **Write a targeted revision section** using the failure type patterns:
   - **UNANSWERED:** Re-ask with MORE specificity. Break into sub-questions. Add "why this matters" framing.
   - **STALE:** Name specific URLs, version numbers, and recent events to verify against.
   - **HAND-WAVED:** Quote the vague claim. Demand exact values, real code, specific function names.
   - **CONTRADICTORY:** Quote both sides of the contradiction. Demand resolution with evidence.
   - **MISSING DELIVERABLE:** Specify the exact artifact format. Say "produce it, don't describe it."
   - **UNVERIFIED:** Demand verification with specific sources. If unverifiable, say so explicitly.

3. **Include a "What Was Well-Covered" section** listing all questions/deliverables scoring >= 4

4. **Order by priority** — critical gaps that block implementation first

## Output Format

```
## What Was Well-Covered (Do Not Re-Research)
- [Good area 1]
- [Good area 2]

## What Needs Work

### [FAILURE_TYPE]: [Issue Title]
[Targeted revision section using the appropriate template]

### [FAILURE_TYPE]: [Issue Title]
[...]

## Targeted Research Questions
[Only NEW or REFINED questions — not repeats of well-answered originals]

## Targeted Deliverables
[Only artifacts that were missing or weak]

## Priority Order
1. [Most critical gap]
2. [...]
```
