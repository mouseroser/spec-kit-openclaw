# Verification Checklist

## 1) Environment

Run:

```bash
specify version
specify check
```

Expected:
- `specify version` returns CLI + template metadata
- `specify check` reports required tools available

## 2) Project Initialization

If the target repo has no `.specify/`, initialize once:

```bash
specify init --here --ai codex --no-git --ignore-agent-tools --force
```

Then verify:
- `.specify/` exists
- `.codex/prompts/` exists
- `.codex/prompts/speckit.specify.md` exists
- `.codex/prompts/speckit.plan.md` exists
- `.codex/prompts/speckit.tasks.md` exists
- `.codex/prompts/speckit.analyze.md` exists

## 3) Step 1.5 Gate Artifacts

For feature `<feature>`, verify:
- `specs/<feature>/spec.md`
- `specs/<feature>/plan.md`
- `specs/<feature>/tasks.md`
- `specs/<feature>/research.md` (or the project-standard analyze artifact)

## 4) Gate Verdict

- `PASS`: all required artifacts exist and are non-empty.
- `NEEDS_FIX`: any artifact missing/empty or generated out of order.

## 5) Common Fixes

- Missing `.specify/` -> run initialization in the project root.
- Missing `.codex/prompts/speckit.*.md` -> rerun initialization.
- Missing `specs/<feature>/...` files -> rerun `/speckit.*` sequence in order.
