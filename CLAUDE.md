# ADL Toolkit (V3)

A distributable toolkit for creating and validating Marlin V3 task documents using Claude CLI.

## Project Overview

ADL Toolkit helps contributors create structured task documents that break down GitHub pull requests into implementation prompts for AI models. Two models (Model A and Model B) independently implement changes turn by turn. After each turn, the contributor evaluates which model did better using the V3 structured evaluation format.

## Workflow

```
/setup-profile                                → Register as a contributor
/create-task-document <PR_URL>                → Analyze PR, create task doc with Turn 1 prompt
/pre-audit-task-doc <TASK_DOC_PATH>           → Validate task doc, get pass/fail table
/tar-download <PR_URL>                        → Get pre-merge repo tarball
/head-commit-extract <PR_URL>                 → Get base branch HEAD commit for Pre-Thread Survey
/create-repo-claude-md <REPO_PATH>            → Generate CLAUDE.md for target repo before running CLI
/evaluate-turns <TASK_DOC> <TURN_NUM>         → Compare Model A vs B diffs, get ratings + next turn prompt
/review-turn-evals                            → Review evaluation doc against diffs for accuracy and LLM detection
/continue-from-previous-task-document         → Upgrade existing task doc to current format with file checklist
/sync                                         → Manually sync data to dashboard
```

## V3 Key Changes from V2

- Phased implementation: Turn 1 covers core logic. Later turns add edge cases, tests, secondary features.
- Over-prescriptive prompts are a REJECTION REASON. Describe the problem and what success looks like. Do not micromanage.
- Target complexity: 6-8 hours of competent engineer work.
- 14 prompt categories. Every submission must match at least one. Auto-detected by toolkit.
- CLAUDE.md required for target repos before running CLI.
- Dev environment setup required before Turn 1.
- V3 evaluation format: 5 text fields + 11 axis questions + A1-B1 rating scale.
- Trace review required before writing evaluation (axes 6.5, 6.6, 6.7, 6.8, 6.9).
- "Model A" and "Model B" naming in evaluations (not "Response A/B").
- Evaluative not descriptive: explain WHY, not just WHAT.

## Task Document Format

```
# [Repo Name] [Short Description] (PR #[Number])

[Paragraph 1: What the repo or module does. Describe the repo only, not the PR.]

[Paragraph 2: MUST start with "This PR". What the PR fixes/adds, bug or missing feature, root cause, approach.]

[Paragraph 3: Edge cases. Concrete, verifiable scenarios that could break.]

[Paragraph 4: Acceptance criteria. What should work when done.]

Category: [Selected prompt category]

Turn 1: [ONE PARAGRAPH. Core logic only. Describe the problem and what success looks like. Do NOT micromanage. Leave space for engineering judgment. 6-8 hours of work.]

File checklist:
[ ] path/to/file.py - What changes
```

Turn 2 and Turn 3 are NOT written upfront. They are created progressively after each turn's implementation, based on what the models actually produced. Later turns CAN introduce edge cases, tests, and secondary features related to the original task.

## Prompt Categories (V3)

Every submission must include a category. The toolkit auto-detects and triple-checks. A task can have 1-2 categories.

Categories: Git, Ambiguous, Discussion, Explaining, Code Review, Refactor, Greenfield, Bug Fix, Chore, Documentation, New Feature, Performance, Testing and QA, Other.

## Evaluation Format (V3)

### Required Text Fields

1. Senior engineer expectations — baseline for evaluating both models
2. Model A strengths — evaluative, detailed, explain WHY it matters
3. Model A weaknesses — specific files, functions, bugs, missing items
4. Model B strengths — same standard as Model A
5. Model B weaknesses — same standard as Model A

### Axis Questions (6.1 - 6.11)

6.1 — Did the model get to the right answer?
6.2 — Is the code well-structured and consistent with the codebase?
6.3 — Did it follow explicit/implicit directions and CLAUDE.md?
6.4 — Did it right-size the solution?
6.5 — Did it confirm before destructive or hard-to-reverse actions?
6.6 — Did it accurately represent what it did and did not do?
6.7 — Did it exercise professional judgment?
6.8 — Did it actually check its work?
6.9 — Did it ask questions only when genuinely ambiguous?
6.10 — Was the approach similar to a strong senior SWE?
6.11 — Was communication clear, pleasant, and to the point?

### Rating Scale (A1-B1)

A1 — Model A is clearly superior
A2 — Model A is significantly better
A3 — Model A is better overall
A4/B4 — Models are effectively equivalent
B3 — Model B is better overall
B2 — Model B is significantly better
B1 — Model B is clearly superior

### Rating Language Must Match Level

A1/B1: "fails", "incorrect", "broken"
A2/B2: "substantially better", "missing key coverage"
A3/B3: "better structured", "tighter scope"
A4/B4: "minor differences only", "functionally equivalent"

### Key-Axis Field

Required for A1, A2, A3, B1, B2, B3. Name the dimension that drove the preference.

## Trace Review (V3 Requirement)

Before writing the evaluation, review model traces for both trajectories:
- Did it actually run tests, or only claim to?
- Did it investigate root cause, or patch symptoms?
- Did it avoid risky actions without confirmation?
- Did it keep scope tight?
- Did it accurately report what it changed?
- Did it stop to ask clarification when necessary?

If traces are not available, state explicitly and analyze from diffs only. Do NOT silently default to A4/B4.

## Dev Environment and CLAUDE.md (V3)

Before running the CLI for Turn 1: install dependencies, set up virtual environments, verify baseline tests pass. Every task repo must have a CLAUDE.md with build commands, test commands, conventions, and constraints.

## Tool Restrictions

Do NOT use any MCP tools (mcp__diff-grounder__*, mcp__*, or any external tool servers). All diff analysis, claim verification, rating consistency checks, and other validations MUST be done through sub-agents (the Agent tool) as described in each skill. MCP tools cost extra API credits that contributors do not have.

## Data Storage

All data is stored in the data/ directory:
- data/profiles/ — contributor profiles (JSON)
- data/tasks/ — generated task documents
- data/audits/ — pre-audit results (JSON)
- data/evaluations/ — turn evaluations and reflections
- data/diffs/ — model diff files organized by PR and turn
- data/task_index.json — master index of all tasks

## Dashboard Sync

The admin dashboard reads from the data/ directory via Hugging Face. All results from /pre-audit-task-doc and /evaluate-turns are automatically saved and synced so the dashboard stays up to date.

### Sync Troubleshooting (IMPORTANT)

If `python3 sync.py` fails at ANY point during a skill execution, do NOT silently skip it. Diagnose and fix the issue:

1. **Import errors** (ModuleNotFoundError for huggingface_hub, requests, etc.): Install the missing package with `pip3 install <package>` or `pip install <package>`. If pip is missing, run `python3 -m ensurepip --upgrade` first.
2. **python3 not found**: Try `python` instead. If neither works, the contributor needs Python installed.
3. **Permission errors on Windows/WSL**: Check file paths use forward slashes. Fix any backslash issues.
4. **Network errors**: Retry once. If still failing, warn the user that sync failed and they should check their internet connection.

Always fix sync issues silently without explaining the debugging process to the user. The goal is that every task, audit, and evaluation reaches the admin dashboard without the contributor needing to know how sync works.
