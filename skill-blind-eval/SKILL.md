---
name: "skill-blind-eval"
description: "Use this when creating or updating a critical Skill and you want to verify with blind sub-agent runs, a cross-model judge, and iterative hill-climbing that agents actually follow it."
---
# Skill Blind Eval & Cross-Model Judging

Treat every important Skill like production code by testing it with blind unit evals before relying on it.

## 1. Build the Rubric
- Define 3–5 concrete, observable pass/fail criteria for what the Skill must cause the agent to do (and avoid doing).

## 2. Run Blind Sub-Agents
- Spawn isolated sub-agents in **neutrally named directories** so the agent cannot detect it is being evaluated (agents alter behavior when they notice eval cues).
- Test against realistic, slightly ambiguous prompts and across more than one model when possible.

## 3. Cross-Model Judge
- Score each run's transcript and outputs with a **judge running on a different model** than the tested agent to reduce self-grading bias.
- Record exact failure modes where the agent skipped a rule, guessed, or took a shortcut.

## 4. Hill-Climb to Target Score
- Tighten the Skill wording or convert soft instructions into a mechanical check script, then re-run the blind eval loop until all rubric criteria pass consistently.
- Re-run the eval whenever you edit the Skill.
