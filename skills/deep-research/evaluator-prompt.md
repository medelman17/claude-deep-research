# Evaluator Dispatch Template

Dispatch a **research-evaluator** agent with this prompt:

---

Evaluate the following research output against its original prompt. Score across all 7 dimensions, assess each question and deliverable individually, and produce your grade and recommendation.

## Original Research Prompt

{GENERATED_RESEARCH_PROMPT}

## Research Output to Evaluate

The research output has been saved to disk. **Read the file first**, then evaluate it:

**File path:** `{RESEARCH_OUTPUT_PATH}`

Read this file in its entirety before scoring. Do not evaluate based on summaries or assumptions — read the actual document.

## Tech Stack Versions (for source currency checks)

{TECH_STACK}
