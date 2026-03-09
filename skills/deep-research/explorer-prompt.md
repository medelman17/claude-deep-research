# Explorer Dispatch Template

Dispatch a **research-explorer** agent with this prompt:

---

Explore this codebase and build a project context snapshot relevant to the following research topic:

**Topic:** {TOPIC}

**Additional constraints provided by the user (if any):** {CONSTRAINTS}

Follow your system prompt instructions. Read documentation, package manifests, git history, and topic-relevant source files. Return the structured context snapshot format defined in your instructions.

Filter aggressively — only include context that touches this specific research topic. If the project has prior research (check memory files and docs/research/), include relevant entries.
