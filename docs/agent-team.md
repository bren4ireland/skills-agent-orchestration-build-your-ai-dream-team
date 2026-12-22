# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate a four-agent team for Mona's Project Pulse dashboard:

- **Orchestrator** — uses **Claude Opus 5.5 (copilot)** to coordinate the team, divide the work into phases, manage dependencies and file ownership, and verify the integrated result. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** — uses **Claude Opus 5.5 (copilot)** to research the repository and requirements, identify risks and edge cases, and produce the implementation plan. Definition: `.github/agents/planner.agent.md`.
- **Coder** — uses **GPT-5.5 (copilot)** to implement the dashboard logic and supporting runnable-app configuration with clear, deterministic, testable code, then validate the changes. Definition: `.github/agents/coder.agent.md`.
- **Designer** — uses **Gemini 3.7 Flash (copilot)** to shape the dashboard's UI/UX, accessibility, information hierarchy, responsive behavior, and visual styling. Definition: `.github/agents/designer.agent.md`.

The team will work together in phases: the Orchestrator asks the Planner to research Project Pulse and create an implementation plan, then assigns non-overlapping design and coding tasks to the Designer and Coder. The Orchestrator coordinates dependencies, integrates their work, and verifies that the finished dashboard is coherent and runnable.
