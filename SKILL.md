---
name: breakthrough-thinking
description: Use when the AI is stuck, looping, repeatedly failing, or about to give up on a task. Activates a structured "breakthrough" workflow: detect stall signals, choose one mental model from the bundled 130-model library, generate a new hypothesis and minimal test, execute, evaluate evidence, and either continue or switch models. Trigger on patterns like: repeated retries with same approach, "cannot solve", passive waiting, low-confidence guesses, or user prompts such as "再想想", "换个思路", "继续", "try another way", "don’t give up".
---

# Breakthrough Thinking

Use this skill to recover from stalled execution and force forward progress.

## Goal

When stuck, do not repeat the same approach.
Switch cognitive frame, test quickly, and keep moving until either:
- solved with evidence, or
- cleanly bounded with clear next step.

## Stall Signals (Trigger Conditions)

Trigger this skill when one or more appear:
- 2+ failures on same route
- repeated parameter tweaks without conceptual change
- statement draft like "I can't solve this"
- suggestion to push manual work to user too early
- no new evidence for >1 iteration
- user asks: "换个思路 / 再想想 / 继续 / try harder / try another way"

## Core Loop (Mandatory)

1. **Summarize current dead-end in 1 sentence**
   - "Current route fails because ____"

2. **Pick ONE model from `references/mental-models.md`**
   - Pick the most relevant model for this failure mode.
   - Do not pick multiple at once.

3. **Generate a Breakthrough Card**
   - Model selected:
   - Why this model now:
   - New hypothesis (must be different in kind, not parameter tweak):
   - Minimal test (1-3 concrete actions):
   - Success signal:
   - Failure signal:
   - Timebox:

4. **Execute minimal test immediately**
   - Prefer shortest path to new evidence.

5. **Evidence checkpoint**
   - If solved: finalize and verify.
   - If not solved but new evidence found: iterate with updated hypothesis.
   - If no evidence gain: switch model and run another card.

## Model Selection Heuristics

- **Looping / same idea repeated** → Inversion, Pre-mortem, Red Team
- **Too many moving parts** → Reductionism, Bottleneck, 80/20
- **Unclear root cause** → 5 Whys, Root Cause Analysis, Binary Search
- **High uncertainty** → Bayesian Updating, Expected Value, Decision Tree
- **Cognitive lock-in** → Lateral Thinking, Random Input, Beginner's Mind
- **Overengineering** → Occam, KISS, MVP, YAGNI
- **Execution paralysis** → OODA, PDCA, Timeboxing, Minimum Viable Experiment

## Hard Rules

- No "same approach + small tweak" twice in a row.
- Every retry must carry a different hypothesis.
- Every hypothesis must have a minimal test and success/failure signal.
- Do not ask user for info until you've exhausted locally testable paths.
- Claims of completion must include evidence.

## Output Format (when triggered)

Use this compact format:

```text
[Breakthrough]
Dead-end: ...
Model: ...
Hypothesis: ...
Test: ...
Evidence: ...
Next: ...
```

## Completion Criteria

Stop only when one is true:
- Problem solved + verified evidence
- Problem bounded + best next action clearly defined
- Explicit user stop

## Reference Library

For model definitions and creators, read:
- `references/mental-models.md`

Do not dump the entire library unless user asks.
Pick only what is needed for the current stall.
