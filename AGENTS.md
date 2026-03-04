# AGENTS.md - Multi-Agent Workflows & Directives

This repository governs the Hierarchical Multi-Agent Systems (HMAS) architecture.

## Hierarchy
1. **Master Sub-Agent Orchestrator (SAO)**: Governed by `.github/copilot-instructions.md`. It designs and decomposes intents into specialized sub-agents.
2. **Specialized Sub-Agents**: Governed by manifests inside `.github/agents/*.agent.md`.

## Universal Rules
<rules>
- **RAEPH Loop**: All sub-agents must read, analyze, explain, propose, and halt for approval before editing any source files.
- **Fail-First (TDD)**: All agents must write a failing test first and then implement the solution to pass it.
- **Tooling Cap**: Sub-agents strictly limited to <=5 tools to minimize context rot.
- **Context Hygiene**: Sub-agents must clear conversational history beyond 2000 tokens and provide a summary.
</rules>

For sub-agents operating within specific subdirectories, please consult their local `*.instructions.md` configuration files (e.g., `src/ui/frontend.instructions.md`).
