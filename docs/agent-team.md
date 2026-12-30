# Agent Team for Mona's Project Pulse Dashboard

The custom agent team uses four roles that work together to build a polished, runnable Project Pulse dashboard:

- **Orchestrator**: Coordinates the end-to-end workflow, requests planning first, splits work into phases, delegates by file scope, and integrates outcomes.
- **Planner**: Researches repository context and produces an implementation plan with ordered steps, dependencies, parallelization guidance, edge cases, and validation expectations.
- **Designer**: Owns UI/UX quality for the dashboard experience, including information hierarchy, accessibility, responsive behavior, and visual clarity (for example dashboard/project-card styling patterns).
- **Coder**: Implements code changes with explicit, testable behavior, follows repository patterns, and supports runnable setup when assigned (including Project Pulse launch configuration details).

## How They Collaborate

1. Orchestrator asks Planner for a concrete strategy.
2. Orchestrator converts the plan into phases with explicit file ownership.
3. Designer and Coder execute delegated tasks in parallel only when file scopes do not overlap.
4. Orchestrator sequences overlapping or dependent work, validates integration, and reports final outcomes.

## Shared Guardrails

- Keep responsibilities scoped to assigned files.
- Surface uncertainty and blockers early.
- Prioritize deterministic, learner-friendly outcomes.
- Do not perform git commit/push operations; the learner controls git actions.
