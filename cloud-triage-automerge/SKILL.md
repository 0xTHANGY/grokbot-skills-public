---
name: "cloud-triage-automerge"
description: "Use this when scaling verified local agent workflows to cloud agents for autonomous bug reproduction, small atomic PRs, and graduated auto-merge with post-merge review."
---
# Cloud Triage & Graduated Auto-Merge

Scale autonomous agents along a trust curve—from local verification to cloud triage and post-merge review—without skipping safety gates.

## 1. Respect the Trust Curve (Three Stages)
1. **Stage 1 (Local Proof)**: Build and prove mechanical verification, Feature Maps, and Skills locally while watching tool calls closely. Do not fan out cloud agents while trust is low.
2. **Stage 2 (Cloud Triage & Reproduction)**: Let cloud agents pick up incoming signals (bug reports, alerts, backlog items), launch an isolated environment, reproduce the issue with control skills, and open small, atomic PRs (easy to revert, rich git history).
3. **Stage 3 (Auto-Merge + Review on Main)**: Enable auto-merge only for repos/paths protected by strict CI, static checks, and passing verification gates; humans review landed commits on `main` or revert atomic PRs if needed.

## 2. Hard Safety Boundaries
- Never enable auto-merge without passing mechanical CI and verification checks.
- Keep human sign-off required for auth/security changes, billing/payments, production credential changes, and destructive migrations.
