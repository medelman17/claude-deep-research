# Exemplar Manifest

## Prompt Exemplars (7)
Used by the prompt generator to calibrate research question depth and deliverable specificity.

| File | Spike Type | Key Patterns |
|------|-----------|--------------|
| `prompts/trigger-dev-v4-integration.md` | Technology integration | 9 questions, 6 deliverables, CQRS integration |
| `prompts/data-model-prisma.md` | Data model design | 8 questions, 7 deliverables, schema validation |
| `prompts/llm-pipeline-design.md` | Algorithm/pipeline | 11 questions, 8 deliverables, structured output |
| `prompts/meta-synthesis-design.md` | Meta/synthesis | 6 research areas, 5 deliverables, cross-doc reconciliation |
| `prompts/nextjs-config-ui.md` | UI architecture | 10 questions, 8 deliverables, component trees |
| `prompts/mcp-api-design.md` | API design | 10 questions, 7 deliverables, tool naming |
| `prompts/mcp-server-framework.md` | Framework evaluation | 3 candidates, 6 criteria, scorecard |

## Output Exemplars (9)
Quality reference for the researcher agent.

## Evaluation Exemplars (1)
Scoring calibration reference for the evaluator agent.

- `evals/llm-pipeline-evaluation.md` — B+ grade, 7-dimension scoring, question-by-question coverage

## Revision Prompt Exemplars (3)
Quality reference for revision brief generation.

- `revisions/llm-pipeline-revision-prompt.md` — LIGHT mode
- `revisions/data-model-revision-prompt.md` — STANDARD mode
- `revisions/web-ui-revision-prompt.md` — STANDARD mode
