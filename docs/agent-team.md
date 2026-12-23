# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard project.

## Orchestrator

- **Name:** Orchestrator
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Designer, and Coder; separates work by file scope, manages dependencies and parallel phases, verifies integration, and reports the final result. It does not implement the dashboard itself.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Name:** Planner
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and relevant documentation, identifies dependencies and edge cases, and produces a practical, file-specific implementation plan for the Orchestrator.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Designer

- **Name:** Designer
- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Creates the dashboard's UI/UX, accessibility, visual hierarchy, responsive layout, project cards, status treatments, and consistent visual patterns.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## Coder

- **Name:** Coder
- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements and fixes the assigned application code and support configuration, follows repository patterns, and validates the runnable dashboard before reporting completion.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)
