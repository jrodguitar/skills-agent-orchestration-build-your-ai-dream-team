# Agent team

I will build Mona's Project Pulse dashboard using GitHub Copilot CLI in a Codespace to orchestrate this repository's custom agent team.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks the dashboard request into phases, delegates to the specialist agents, preserves explicit file boundaries, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and relevant technologies, identifies requirements and edge cases, and produces a practical implementation plan. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, visual hierarchy, accessibility, responsive behavior, and Project Pulse styling. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements and validates the assigned application code and support configuration, including the runnable dashboard setup. | `.github/agents/coder.agent.md` |
