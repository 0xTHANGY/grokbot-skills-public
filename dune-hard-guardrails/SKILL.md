---
name: "dune-hard-guardrails"
description: "Use this when designing or refactoring a codebase, repo, or multi-agent pipeline to enforce invariants mechanically via directory isolation, static checks, CI rules, and single-writer state instead of human review."
---
# Agent-Friendly Hard Guardrails (Dune Pattern)

Design codebases and pipelines so the shortest path an agent takes is also the architecturally correct path, and turn every human review comment into a mechanical check.

## 1. Enforcement Hierarchy (Strongest First)
1. **Codebase examples**: Agents copy the nearest working file; keep canonical patterns clean and isolated.
2. **Static analysis & CI**: Compiler types, lint rules, dependency-graph import checks, and schema validators that fail mechanically with the exact supported path.
3. **Automated review rules**: Bot checks on PRs.
4. **Skills & style guides**: Softest layer; never rely on prose alone for critical invariants.

## 2. Five Structural Rules
1. Make the conventional path require fewer decisions than a shortcut.
2. Fail forbidden cross-layer imports mechanically (e.g. isolate host/main vs renderer/UI).
3. Give every durable state value **one obvious writer**.
4. Add new features as isolated folders/files instead of branching inside shared root files.
5. Keep exceptions narrow, explicit, and reviewed as architecture changes.

## 3. Eliminate "Code Review Land"
- Whenever a human catches an invariant violation during review, treat it as a missing guardrail: add a lint rule, CI check, or validator script so a human never has to catch that class of bug again.
