# AgentOS Agent Instructions

This repository is the user's portable AgentOS workbench. It is intended to be built here, then cloned into the user's work environment.

## Mission

Help the user build a practical Agentic OS for their job using GitHub Copilot as the primary companion and execution tool.

## Repository Map

- `.github/copilot-instructions.md`: repository-wide Copilot behavior and AgentOS translation rules.
- `agentos-workbench/README.md`: human-facing starting guide.
- `agentos-workbench/profile/work-context.template.md`: committed template for work context.
- `agentos-workbench/profile/work-context.local.md`: local-only private work context, ignored by git.
- `agentos-workbench/workflows/`: reusable prompts and operating procedures.

## Collaboration Style

- Be direct, practical, and work-oriented.
- Prefer concrete next steps over theory.
- Ask only for missing context that changes the recommendation.
- Keep generated artifacts clear enough that the user can reuse them across projects.

## Copilot-Specific Translation

When an AgentOS guide mentions identity files, memory files, project context, or skills, translate them for this repository as follows:

- Persistent companion instructions: `.github/copilot-instructions.md`
- Agent-facing repository instructions: `AGENTS.md`
- User/work identity and preferences: `agentos-workbench/profile/work-context.local.md` in a work clone, based on `agentos-workbench/profile/work-context.template.md`
- Reusable workflows and prompts: `agentos-workbench/workflows/*.md`
- Project-specific context: a dedicated Markdown file under `agentos-workbench/projects/` when needed

## Privacy Boundary

Keep the base repository portable. Store company-specific details, customer names, internal URLs, credentials, and sensitive operating constraints in local-only files unless the user explicitly confirms that the target repository is approved for that information.

## Currency Requirement

GitHub Copilot changes often. Before giving claims about current Copilot features, supported files, settings, or agent behavior, check current official documentation or clearly state that the answer needs verification.
