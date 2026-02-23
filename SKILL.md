---
name: spec-kit-openclaw
description: OpenClaw + GitHub spec-kit workflow guard for spec-driven delivery. Use when setting up or validating spec-kit in a repository, enforcing Step 1.5 artifacts (spec, plan, tasks, analyze/research) for L2/L3 work, mapping `/speckit.*` prompt commands, or troubleshooting missing `.specify`/`.codex/prompts` files.
---

# Spec Kit Openclaw

## Run The Workflow

1. Verify tool health.
2. Initialize spec-kit only when the repo has no `.specify/`.
3. Execute the prompt chain in order: `/speckit.specify` -> `/speckit.plan` -> `/speckit.tasks` -> `/speckit.analyze`.
4. Validate required artifacts before development starts.
5. Enforce Step 1.5 for L2/L3 tasks; allow L1 to skip with explicit reason.

## Verify Tool Health

Run these checks first:

```bash
specify version
specify check
```

Treat `specify` CLI command scope as expected:
- Supported top-level commands include `init`, `check`, `version`, `extension`
- `plan/tasks/analyze` are prompt workflows (`/speckit.plan`, `/speckit.tasks`, `/speckit.analyze`), not top-level CLI subcommands

## Initialize Safely

Initialize only when the repo is intended to become a spec-kit project and `.specify/` is missing.

```bash
specify init --here --ai codex --no-git --ignore-agent-tools --force
```

After initialization, confirm both paths exist:
- `.specify/`
- `.codex/prompts/speckit.specify.md` (and related prompt files)

## Enforce Step 1.5 Gate

Before coding L2/L3 tasks, require these files:
- `specs/<feature>/spec.md`
- `specs/<feature>/plan.md`
- `specs/<feature>/tasks.md`
- `specs/<feature>/research.md` (or equivalent analyze output)

If any artifact is missing, fail the gate and return a targeted fix list.

Use `references/verification-checklist.md` for exact verification and troubleshooting steps.

## Troubleshoot Fast

- `No such command 'plan'` or `'tasks'` or `'analyze'`: use `/speckit.*` prompts instead of CLI subcommands.
- `Not a spec-kit project (no .specify/ directory)`: initialize in the target repo first.
- Prompt files missing under `.codex/prompts/`: rerun `specify init` in a clean target directory.
