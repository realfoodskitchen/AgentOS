# Clone Into Work Workflow

Use this when moving the portable AgentOS workbench into a work environment.

## Goal

Set up a work-local clone that keeps private company context out of the portable template.

## Steps

1. Clone this repository into the approved work location.
2. Open the clone in the IDE where GitHub Copilot is enabled.
3. Copy `agentos-workbench/profile/work-context.template.md` to `agentos-workbench/profile/work-context.local.md`.
4. Fill in `work-context.local.md` with work-specific context.
5. Verify that `work-context.local.md` is ignored by git.
6. Start Copilot Chat from the repository root.

## Copilot Prompt

```text
Read `.github/copilot-instructions.md`, `AGENTS.md`, and `agentos-workbench/profile/work-context.local.md`.

I cloned this AgentOS workbench into my work environment. Help me finish Step 00:

1. Confirm what this repository is already configured to do.
2. Identify what work-context fields are still missing.
3. Translate the AgentOS Step 00 guidance into GitHub Copilot terms.
4. Recommend the first reusable workflow I should create for my job.
5. Before making claims about Copilot features or settings, check the latest official GitHub documentation.
```

