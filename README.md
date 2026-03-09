# claude-deep-research

A Claude Code plugin for automated deep technical research.

Provides a `/deep-research` skill that takes a natural language topic, explores
your codebase for context, generates a research prompt, executes the research,
evaluates the output, revises if needed, and saves the result.

## Installation

```
claude plugins add ~/GitHub/medelman17/claude-deep-research
```

## Usage

### As a skill (interactive)

```
/deep-research "Advanced TypeScript patterns useful for our project"
/deep-research "How should we handle rate limiting?" --constraints "must work behind ALB"
```

### As a subagent (programmatic)

```
Agent(subagent_type="deep-researcher", prompt="Research: topic")
```

## How It Works

1. **Explorer** scans your codebase (CLAUDE.md, memory, source files, git log)
2. **Prompt Generator** creates a high-quality research prompt using exemplars
3. **Researcher** executes the research (web search + codebase exploration)
4. **Evaluator** grades the output on 7 dimensions (A-F scale)
5. **Reviser** fixes gaps if needed (max 2 cycles)
6. **Output** saved to `docs/research/` + memory index
