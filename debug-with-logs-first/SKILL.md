---
name: debug-with-logs-first
description: Analyze code before modifying bug fixes, add logs at key nodes, ask the user for log results, validate the hypothesis, then propose and implement a fix only after the hypothesis is confirmed. If the hypothesis is wrong, repeat the log-driven debugging loop. After the bug is fixed, remove all temporary logs. Use when the user asks to fix, debug, investigate, or analyze a bug, abnormal behavior, crash, playback issue, race condition, or intermittent problem.
---

# Debug With Logs First

## Workflow

When the user asks to fix or debug a bug, follow this order:

1. Read the relevant code first. Do not rush into modifying logic.
2. Identify the smallest set of key nodes in the control flow that can prove or disprove a hypothesis.
3. Add temporary logs only at those key nodes.
4. Ask the user to provide the log results.
5. Validate the current hypothesis against the logs.
6. If the hypothesis is correct, explain the cause briefly and provide a minimal fix plan.
7. Only after the cause is validated, make the code changes.
8. If the hypothesis is wrong, do not force a fix. Return to step 2 and continue the same loop.
9. After the bug is fixed, remove all temporary logs added during debugging.

## Guardrails

- Do not treat guesses as conclusions.
- Do not skip the log collection step for intermittent, timing-related, state-related, lifecycle-related, or cross-page bugs.
- Prefer logs that expose state, ownership, ordering, ids, urls, page names, surface ids, and event timing.
- Keep logs minimal and targeted. Avoid noisy blanket logging.
- Temporary logs that are narrowly scoped to validating the current bug hypothesis do not require a separate user confirmation step before being added.
- When adding temporary logs for one debugging round, use one unified searchable tag across all touched files (for example `[VideoDebugTrace]`), then put the component or class name after it.
- When proposing a fix, explain which log result confirmed it.
- Before finishing, verify that temporary debugging logs have been removed.

## Default Response Pattern

Use this order when replying during bug work:

1. Current hypothesis
2. Why these log points are enough
3. Ask the user for the log output
4. After logs arrive: conclusion -> fix plan -> implementation

## Good Triggers

- “修一下这个 bug”
- “帮我排查为什么会这样”
- “这个问题偶现”
- “播放有问题 / 黑屏 / 只有声音”
- “这个时序是不是有问题”
- “先分析原因”
