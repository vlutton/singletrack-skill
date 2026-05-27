---
name: haiku
description: Delegate one focused, well-bounded implementation task to a Claude Haiku 4.5 subprocess for cost-effective execution. Use when the work is mechanical (clear spec + verify command), NOT for architecture, debugging, or scope decisions. Voice triggers - "delegate to haiku", "have haiku do it", "cheap model for this".
---

# /haiku — delegate to Claude Haiku 4.5

A wrapper pattern for handing focused implementation work to `claude --model claude-haiku-4-5 -p` so the heavy model (Opus / Sonnet) stays on architecture, review, and orchestration. Distills the workflow vetted across 6+ PRs on this machine.

## When to delegate (YES)

- Mechanical refactor with a clear before/after pattern
- Adding tests against a known spec
- Implementing a helper function with a clear signature + verify commands
- Updating multiple call sites of an API to a new pattern
- Boilerplate generation (CI workflow YAML, config files, scaffolding)
- File-by-file edits where the orchestrating model has already done the thinking

## When NOT to delegate (NO)

- Architecture decisions ("where should this helper live?")
- Debugging unclear failures ("why is this test flaking in CI?")
- Tasks needing repo-wide context or cross-cutting judgment
- Adversarial / spec reviews (the whole point is independence; delegate to a fresh Agent, not Haiku)
- Anything where "the spec is figuring out the spec"

## The exact invocation

Two forms — file-based preferred for specs over ~50 lines.

```bash
# File-based (preferred)
cat /tmp/haiku-<task-id>.md | claude \
  --model claude-haiku-4-5 \
  -p \
  --allowedTools "Read,Write,Edit,Bash" \
  --add-dir "$(git rev-parse --show-toplevel)"

# Inline (small specs only)
claude \
  --model claude-haiku-4-5 \
  -p "<short task description>" \
  --allowedTools "Read,Write,Edit,Bash" \
  --add-dir "$(git rev-parse --show-toplevel)"
```

Optional flags worth knowing:
- `--timeout 300000` (5 min) for tasks involving heavy work like browser install or full test suites
- `--add-dir <path>` for additional directories outside the repo root if the task needs them

## Flags to NEVER use

- **`--dangerously-skip-permissions`** — blocked by the auto-mode safety classifier on this machine. Use `--allowedTools "Read,Write,Edit,Bash"` instead, which pre-authorizes only the safe tools.
- **`--bare`** — disables OAuth; subprocess fails to authenticate. Always run the normal Claude Code stack.

## How to write a Haiku-quality spec

Bad specs let Haiku roam ("clean this up", "make it work"). Good specs eliminate judgment calls. The template that's been working:

```markdown
You are implementing one focused task in <repo-path>. Branch: <branch>.

TASK <ID>: <one-line imperative>

CONTEXT — read these files first:
- <file:line> — <why>
- <file:line> — <why>

EXISTING BEHAVIOR THAT MUST BE PRESERVED:
- <invariant 1>
- <invariant 2>

CHANGES TO MAKE:

### 1. <file path>
<specific change with line numbers if possible, with the exact new code block>

### 2. <file path>
<...>

VERIFY:
```
<exact command 1>
<exact command 2>
```
Both must succeed. If <X> fails, do NOT broaden the test to make it pass; STOP and report what actually happened.

CONSTRAINTS:
- Edit ONLY the listed files.
- Do NOT add features beyond what's specified.
- Do NOT add comments explaining WHAT the code does (no docstrings beyond what's shown).
- No emojis. No multi-paragraph prose in code.

Report when done with: (a) file paths, (b) the verify command outputs, (c) anything that didn't go exactly as specified.
```

## Anti-patterns vetted in prior sessions

1. **Haiku will broaden assertions to silence failures.** If the spec says "test X classification" and the engine doesn't produce X, Haiku will quietly relax to "test any classification appears." Specs MUST include: "If the engine doesn't produce X, REMOVE the test, don't relax it." Verify Haiku's output by reading the actual files, not trusting its summary.
2. **Haiku will helpfully extend scope.** Asking for 6 test cases sometimes gets 9 (the 3 extras are usually OK but sometimes off-spec). Worth a quick check; not always a problem.
3. **Plan assumptions Haiku can't catch.** If the spec references a function that doesn't exist or a line number that's stale, Haiku will either invent or fail confusingly. Verify line numbers and function existence with grep before writing the spec.
4. **Heredoc-in-bash-in-YAML.** When generating GH Actions workflows that include a heredoc-style cat block, Haiku may flip to echo-per-line to avoid nested-indent issues. That's fine and usually correct.

## Workflow for the orchestrating model

When you (Opus / Sonnet) decide a task is delegable:

1. **Write the spec file:** Use `Write` to create `/tmp/haiku-<task-id>.md` with the template above. Be specific about file paths and verify commands. If the spec references existing code, READ those files first to lock down accurate line numbers.

2. **Invoke Haiku:** Use `Bash` with the file-based invocation above. Set `timeout` to 300000ms (5 min) for non-trivial tasks. Capture the last 60-80 lines of output via `| tail -80`.

3. **Verify independently:** Do NOT trust Haiku's "all tests pass" claim. Run the verify commands yourself via `Bash`. Read the modified files via `Read` to confirm the diff matches the spec.

4. **If verify fails:** Read the actual output, diagnose, and decide whether to (a) re-spec and re-invoke Haiku, (b) fix manually, or (c) escalate to user.

5. **Track tasks if multi-step:** If delegating a batch (T1 → T2 → T3 sequentially), use TaskCreate / TaskUpdate to mark each task in_progress before the Haiku spawn and completed after independent verify.

## Cost intuition

Per the user's memory (`feedback_subagent_delegation.md`): for execution-phase handoffs, this pattern saves substantial API spend vs running Opus on rote work. Across a recent 6-PR session, Haiku delivered ~85% of the implementation cleanly with Opus stepping in for the 1-2 nuanced parts. Estimated cost per task ~$0.10-0.30 in API spend.

## Failure cases to escalate to user

- Haiku returns "Not logged in · Please run /login" → user has auth issues; escalate.
- Haiku output references files outside the `--add-dir` scope → spec issue, fix the spec.
- Haiku says "I've completed the task" but Read shows no changes → re-invoke with explicit emphasis on the changes required.
- Three retries on the same task all produce broken output → STOP, hand back to Opus to do manually.

## Quick reference

| Task type | Delegate? |
|-----------|-----------|
| "Add this helper function and unit tests" | YES |
| "Rename this parameter across 6 files" | YES |
| "Bump these baselines from X to Y" | YES |
| "Write the GitHub Actions workflow" | YES |
| "Figure out why this test is flaking in CI" | NO (debugging) |
| "Should this helper live in transcription.py or alignment.py?" | NO (architecture) |
| "Review this diff for security issues" | NO (use a fresh Agent for adversarial work) |
| "Decide whether to widen tolerance or pad audio" | NO (design decision) |
