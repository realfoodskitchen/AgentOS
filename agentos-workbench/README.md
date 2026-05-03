# AgentOS Workbench

This workbench is the starting point for building your AgentOS with GitHub Copilot.

The intended flow is:

1. Build the portable AgentOS framework here.
2. Clone it into your work environment.
3. Add private work context only in the work clone.

## What This Is

Step 00 asks you to create a persistent AI companion that understands:

1. Your tool choice.
2. That you are building an Agentic OS layer by layer.
3. What you do for work.

For your setup, that companion lives in this repository through:

- `.github/copilot-instructions.md`
- `AGENTS.md`
- `agentos-workbench/profile/work-context.template.md`
- `agentos-workbench/profile/work-context.local.md` in your work clone
- reusable workflow files under `agentos-workbench/workflows/`

## Start Here

1. Build and refine reusable instructions in this repo.
2. Clone the repo into your work environment.
3. Copy `agentos-workbench/profile/work-context.template.md` to `agentos-workbench/profile/work-context.local.md` in the work clone.
4. Fill `work-context.local.md` with your real work context.
5. Open GitHub Copilot Chat in the work clone.
6. Ask Copilot:

```text
Read this repository's AgentOS instructions and my local work context. Then walk me through Step 00 for building my AgentOS with GitHub Copilot. Tell me what is already set up, what I still need to fill in, and one simple task I can try now.
```

## Local Work Context

`work-context.local.md` is ignored by git. Use it for details that should stay on your work machine:

- company names
- customer names
- internal URLs
- team process details
- private constraints
- tool access notes

The committed template should stay generic.

## Try It In This Repo

If you want to practice before cloning into work:

1. Open GitHub Copilot Chat in this repository.
2. Ask Copilot:

```text
Read this repository's AgentOS instructions. Treat this as my portable template repo, not my work clone. Help me improve the framework for future work use.
```

## First Practice Task

Use this prompt once your work context is filled in:

```text
I'm building my AgentOS at work using GitHub Copilot. Based on this repository, help me create my first reusable workflow for a common work task. Ask me only the questions you need, then propose the file we should add under agentos-workbench/workflows/.
```

## Rule Of Thumb

Put durable guidance in files. Use chat for the current conversation.

If you want Copilot to remember something across future projects, save it in this workbench.
