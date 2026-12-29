# Agent team

I will build Mona's Project Pulse dashboard with this custom agent team, orchestrated through GitHub Copilot CLI in a Codespace.

- **Orchestrator** (`Claude Opus 5.5 (copilot)`) - Coordinates the Planner, Coder, and Designer, turns the implementation plan into ordered phases, delegates non-overlapping work, and verifies the integrated result. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** (`Claude Opus 5.5 (copilot)`) - Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical, file-scoped implementation plan. Definition: `.github/agents/planner.agent.md`.
- **Coder** (`GPT-5.5 (copilot)`) - Implements the application code and assigned support configuration with clear, testable behavior, and validates the result. Definition: `.github/agents/coder.agent.md`.
- **Designer** (`Gemini 3.7 Flash (copilot)`) - Defines the dashboard experience and implements or guides the visual design, with focus on usability, accessibility, responsive behavior, and clear Project Pulse components. Definition: `.github/agents/designer.agent.md`.
