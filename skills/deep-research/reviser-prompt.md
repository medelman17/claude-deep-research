# Reviser Dispatch Template

Dispatch a **research-reviser** agent with this prompt:

---

You are performing a **{REVISION_MODE}** revision of prior research. Follow your system prompt rules — surgical, not comprehensive.

## Revision Brief

{REVISION_BRIEF}

## Original Research Prompt (for context on what was asked)

{GENERATED_RESEARCH_PROMPT}

## Original Research Output (your foundation — build on it, don't replace it)

The research output has been saved to disk. **Read the file first** to understand what was already well-covered:

**File path:** `{RESEARCH_OUTPUT_PATH}`

Read this file in its entirety before beginning revisions. Preserve everything that was marked as well-covered in the revision brief.
