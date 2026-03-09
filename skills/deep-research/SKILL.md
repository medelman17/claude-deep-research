---
name: deep-research
description: Use when you need to research a technical topic deeply — unknown unknowns, fast-moving technology, integration complexity, design decisions, or implementation risk. Also use when another skill or agent needs thorough research on a topic. Triggers on "research", "spike", "investigate", "evaluate options for", "what's the best approach for". Do NOT use for topics where you already know the answer or for well-documented patterns where reading docs is faster.
---

# Deep Research

Fully automated research pipeline: explore codebase → generate prompt → research → evaluate → revise if needed → save.

## Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| topic | yes | — | What to research. Natural language. |
| constraints | no | — | Hard requirements the research must respect. |
| size | no | auto | small / medium / large. Controls depth. |

## State

Initialize these variables at the start of the pipeline:

```
context_snapshot  = null   # Explorer output (Phase 1)
generated_prompt  = null   # Research prompt (Phase 2)
research_output   = null   # Research findings (Phase 3)
evaluation_output = null   # Evaluator scorecard (Phase 4)
revision_attempts = 0      # Counter for Phase 6 entries
final_grade       = null   # Letter grade from last evaluation
recommendation    = null   # Accept / Accept with caveats / Revise / Re-run
```

---

## Phase 1: Explore

Dispatch a **research-explorer** agent using the template at `./explorer-prompt.md`.

Substitutions:
- `{TOPIC}` ← the user's topic parameter
- `{CONSTRAINTS}` ← the user's constraints parameter, or "None provided" if empty

Wait for the agent to return. Store the full output as `context_snapshot`.

Extract from the snapshot and hold in working memory:
- `project_description` — the project name and description
- `architecture` — relevant architecture details
- `relevant_files` — the file list with brief descriptions
- `tech_stack` — technology names and version numbers
- `existing_patterns` — any existing code or patterns related to the topic
- `prior_research` — any prior research entries found in memory/docs

---

## Phase 2: Generate Research Prompt

This is an **INLINE** step. Do NOT dispatch a separate agent.

### Inputs

- Explorer's `context_snapshot` (from Phase 1)
- User's `topic` and `constraints`
- `size` parameter (or auto-detect — see below)

### Step 2a: Read reference materials

Read the meta-guide:
- `../resources/framework/research-prompt-generator.md`

Read all 7 prompt exemplars:
- `../resources/exemplars/prompts/data-model-prisma.md`
- `../resources/exemplars/prompts/llm-pipeline-design.md`
- `../resources/exemplars/prompts/mcp-api-design.md`
- `../resources/exemplars/prompts/mcp-server-framework.md`
- `../resources/exemplars/prompts/meta-synthesis-design.md`
- `../resources/exemplars/prompts/nextjs-config-ui.md`
- `../resources/exemplars/prompts/trigger-dev-v4-integration.md`

### Step 2b: Select exemplars

Select the **2-3 most structurally similar** exemplars to the current topic. There are no fixed categories — judge by structural similarity: Does the topic involve choosing between alternatives (like the framework exemplar)? Designing a data model (like the Prisma exemplar)? Building a pipeline (like the LLM pipeline exemplar)? Integrating a specific technology (like the Trigger.dev exemplar)?

Use the selected exemplars as quality and structure references for the prompt you generate.

### Step 2c: Determine spike size

If `size` was not provided, auto-detect:

| Signal | Size | Research Questions | Deliverables |
|--------|------|-------------------|-------------|
| One technology + narrow question | small | 6 questions | 3-4 deliverables |
| Integration or "how should we" question | medium | 8 questions | 5-6 deliverables |
| Alternatives evaluation, migration, system-wide concern | large | 10-12 questions | 6-8 deliverables |

### Step 2d: Generate the research prompt

Follow the meta-guide's template structure. Produce a prompt at the quality level of the selected exemplars, grounded in the explorer's context snapshot.

Required sections:

1. **Title** — `# Research Task: {VERB} {TOPIC} for "{PROJECT_NAME}"`

2. **Context** — Use the explorer's `project_description` and `architecture`. State what the spike is about and why it matters. Include critical constraints.

3. **System Architecture** — Use the explorer's `relevant_files` and `architecture`. Show directory trees, data flow diagrams, or component diagrams — ONLY the parts relevant to this topic. Show the seams where integration risks hide.

4. **Current Design / Starting Point** — Use the explorer's `existing_patterns`. If the project has existing code or prior research related to the topic, present it as the starting point to validate or improve. If nothing exists, state the proposed approach and mark it as "needs validation."

5. **Research Questions** — Layer from foundational to advanced:
   - Start with **current state** questions (what does the technology look like right now?)
   - Move to **integration** questions (how does it work in THIS specific project?)
   - Then **design** questions (given these constraints, what's the best approach?)
   - End with **risk/operations** questions (what can go wrong? testing? migration?)
   - Each top-level question gets 3-6 sub-question bullets
   - Include "why this matters" framing in questions
   - Name alternatives when they exist
   - Include at least one "what could go wrong" question
   - Total question count matches the spike size

6. **Deliverables** — Lettered (A, B, C, ...). Each is a specific artifact: code, schema, diagram, recommendation, checklist, playbook. Prefer working code over descriptions. **ALWAYS** end with an Open Questions deliverable. Total deliverable count matches the spike size.

7. **Important Notes** — Include:
   - Standard guardrails (correctness over speed; flag uncertainty rather than guessing)
   - Technology-specific guardrails derived from `tech_stack` versions (warn about recent changes, point to canonical docs, prevent stale patterns)
   - Project-specific guardrails derived from `constraints` and `existing_patterns`
   - Closing guardrail: "I care more about **getting this right** than getting a quick answer. {TOPIC-SPECIFIC REASON}."

Store the complete prompt as `generated_prompt`.

---

## Phase 3: Research

Dispatch a **research-executor** agent using the template at `./researcher-prompt.md`.

Substitutions:
- `{GENERATED_RESEARCH_PROMPT}` ← the prompt from Phase 2
- `{RELEVANT_FILES}` ← the `relevant_files` list from the explorer's context snapshot, formatted as a bullet list with file paths and brief descriptions

Wait for the agent to return. Store the full output as `research_output`.

### Step 3b: Persist research output to disk

**CRITICAL:** Save `research_output` to disk IMMEDIATELY, before evaluation. This ensures the evaluator and reviser can access the full output even if inline text is truncated during agent dispatch.

Generate a topic slug from the topic (lowercase, hyphens, no special characters, max 50 chars). Create the `docs/research/` directory if it does not exist.

Write `research_output` to `docs/research/YYYY-MM-DD-{topic-slug}-findings.md` in the current project's repository.

Store the file path as `research_output_path`.

**After every merge in Phase 6c**, re-write this file with the updated `research_output`. The file on disk must always reflect the latest version.

---

## Phase 4: Evaluate

Dispatch a **research-evaluator** agent using the template at `./evaluator-prompt.md`.

Substitutions:
- `{GENERATED_RESEARCH_PROMPT}` ← the prompt from Phase 2
- `{RESEARCH_OUTPUT_PATH}` ← the file path from Step 3b (e.g., `docs/research/2026-03-09-topic-findings.md`)
- `{TECH_STACK}` ← the `tech_stack` from the explorer's context snapshot

Wait for the agent to return. Store the full output as `evaluation_output`. Extract `final_grade` and `recommendation` from the evaluator's output.

---

## Phase 5: Decision

Read `recommendation` and `revision_attempts` to decide the next step:

| Recommendation | Condition | Action |
|---------------|-----------|--------|
| Accept | — | Go to Phase 7 |
| Accept with caveats | `revision_attempts` < 2 | Go to Phase 6 (LIGHT mode) |
| Revise | `revision_attempts` < 2 | Go to Phase 6 (STANDARD mode) |
| Accept with caveats | `revision_attempts` >= 2 | Go to Phase 7 (save with final grade as-is) |
| Revise | `revision_attempts` >= 2 | Go to Phase 7 (save with final grade as-is) |
| Re-run | — | Go to Phase 7 (save with warning: "Evaluator recommended re-run; saved after max attempts") |
| F grade | — | Go to Phase 7 (save with warning: "Research failed evaluation; saved for reference only") |

---

## Phase 6: Revise

Increment `revision_attempts` by 1.

### Step 6a: Generate revision brief (INLINE)

Do NOT dispatch a separate agent. Generate the revision brief yourself.

Read the 3 revision exemplars for quality reference:
- `../resources/exemplars/revisions/data-model-revision-prompt.md`
- `../resources/exemplars/revisions/llm-pipeline-revision-prompt.md`
- `../resources/exemplars/revisions/web-ui-revision-prompt.md`

Use the template at `./revision-brief-prompt.md` with these substitutions:
- `{EVALUATION_OUTPUT}` ← the evaluator's full output from Phase 4
- `{REVISION_MODE}` ← "LIGHT" or "STANDARD" (from Phase 5 decision)

Generate a revision brief following the template's instructions:
1. Classify each issue by failure type (UNANSWERED, STALE, HAND-WAVED, CONTRADICTORY, MISSING DELIVERABLE, UNVERIFIED)
2. Write targeted revision sections using the failure type patterns
3. Include a "What Was Well-Covered" section for questions/deliverables scoring >= 4
4. Order by priority — critical implementation-blocking gaps first

Store as `revision_brief`.

### Step 6b: Dispatch reviser

Dispatch a **research-reviser** agent using the template at `./reviser-prompt.md`.

Substitutions:
- `{REVISION_MODE}` ← "LIGHT" or "STANDARD"
- `{REVISION_BRIEF}` ← the brief from Step 6a
- `{GENERATED_RESEARCH_PROMPT}` ← the original prompt from Phase 2
- `{RESEARCH_OUTPUT_PATH}` ← the file path from Step 3b

Wait for the agent to return. Store as `revision_output`.

### Step 6c: Merge revision into research output

Integrate the reviser's output into the existing `research_output`:
- For each section the reviser addressed, replace the corresponding section in `research_output` with the revised version
- Preserve all sections the reviser did not touch (those marked as "well-covered")
- If the reviser added new sections or deliverables, append them in the appropriate location
- Add a revision marker at the end of each revised section: `[Revised in cycle {revision_attempts}]`

Update `research_output` with the merged result.

**Re-persist to disk:** Overwrite the file at `research_output_path` with the updated `research_output`. The evaluator and reviser always read from this file, so it must reflect the latest version.

### Step 6d: Re-evaluate

Go back to **Phase 4** with the updated `research_output`.

---

## Phase 7: Save

### Step 7a: Write final research artifact

The findings are already on disk at `research_output_path` (saved in Step 3b, updated after any merges in Step 6c).

Compose the final artifact by reading the findings file and wrapping it with metadata. Write to `docs/research/YYYY-MM-DD-{topic-slug}.md` in the **current project's repository** (NOT this plugin repo):

```markdown
# Research: {Topic}

## Grade: {final_grade} — {recommendation}

## Generated: {YYYY-MM-DD}

## Revision cycles: {revision_attempts}

---

## Research Prompt

{generated_prompt}

---

## Findings

{research_output}

---

## Evaluation

{evaluation_output}

---

## Revision History

{If revision_attempts > 0, include each revision brief and the evaluator's
output from each cycle, labeled "Cycle 1", "Cycle 2", etc.
If revision_attempts == 0, write "No revisions needed."}
```

Create the `docs/research/` directory if it does not exist.

### Step 7b: Update memory index

Append to `.claude/projects/{current-project}/memory/research-index.md` in the current project's repository. Create the file if it does not exist.

Format:

```markdown
## {Topic} ({YYYY-MM-DD}) — Grade: {final_grade}

- **File:** docs/research/YYYY-MM-DD-{topic-slug}.md
- **Key findings:** {2-3 bullet points summarizing the most important findings}
- **Open questions:** {Brief list of unresolved questions from the research}
- **Revision cycles:** {revision_attempts}
```

### Step 7c: Report to user

Present a concise summary:
- **Grade:** {final_grade} — {recommendation}
- **Key findings:** 2-3 bullets with the most important takeaways
- **Open questions:** Anything unresolved
- **File:** The absolute path to the saved research artifact
- **Revision cycles:** {revision_attempts}

---

## Important Rules

1. **Do NOT skip the evaluation phase.** Every research output must be evaluated before saving, even if it looks good on first read. The evaluator catches failure modes that are invisible during generation.

2. **Do NOT exceed 2 revision cycles.** If the research still has issues after 2 revisions, save it with whatever grade it has. Diminishing returns are real, and infinite loops are worse than imperfect research.

3. **Do NOT parallelize phases.** Each phase depends on the output of the previous phase. Run them strictly in sequence: explore → generate → research → evaluate → (revise → re-evaluate)* → save.

4. **The prompt generator is the most important step.** Phase 2 determines the quality ceiling for everything downstream. A mediocre prompt produces mediocre research regardless of how good the executor is. Spend the effort: read the exemplars carefully, select the right structural models, and generate a prompt that meets the meta-guide's quality signals.
