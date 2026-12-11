# AIWorkFlows — the WAT framework

A lightweight pattern for building **reliable** AI agents by separating concerns:
probabilistic AI handles *reasoning*, deterministic code handles *execution*.

## WAT: Workflows · Agents · Tools

- **Workflows** — Markdown SOPs in `workflows/`. Each defines an objective, required
  inputs, which tools to use, expected outputs, and how to handle edge cases.
- **Agents** — the decision-maker. Reads the relevant workflow, runs tools in the
  right order, handles failures, and asks clarifying questions.
- **Tools** — scripts that do the actual work (API calls, data transforms, file/DB ops).

The split keeps the unpredictable part (reasoning) away from the part that must be
exact (execution) — which is what makes the system dependable.

## Workflows included
- `work_item_triage.md`
- `codebase_audit.md`
- `solution_design.md`
- `dotnet_implementation.md`
- `tdd_cycle.md`
- `self_review.md`

## Secrets
API keys belong in a local `.env` (git-ignored) — never hardcoded.
