---
name: "autonomous-verification-loop"
description: "Use this when designing or running any multi-step agent task, batch pipeline, or recurring routine that needs autonomous execution, mechanical verification, bounded error repair, and re-verification before delivery."
---
# Autonomous Verification Loop

Follow this loop for any multi-step task, batch job, or recurring routine so the agent verifies its own output before reporting to the user.

## 1. Enforcement Hierarchy (Strongest to Weakest)
Prefer harder mechanical checks over soft prose instructions:
1. **Working template / codebase**: Keep one clean canonical example or single-source-of-truth config so agents follow the shortest correct path.
2. **Mechanical validator (script / schema / CI)**: Exit code 0 on pass, non-zero with exact failing field and fix instruction on fail.
3. **Independent cross-check**: Re-read the final output critically (or use a second pass / separate model) assuming the first pass may have an error.
4. **Skill / checklist**: Encode recurring failure modes only when they cannot be checked mechanically.

## 2. Four-Step Execution Loop
1. **Execute**: Run the work against a single source of truth (config, schema, or feature map). Write incremental checkpoints (`partial.json` / `.part` + atomic rename) for long jobs so interruptions do not lose progress.
2. **Verify**: Run every applicable mechanical check first (schema validation, HTTP status / 404 check, image decode & dimensions, timestamp gap check, format contract). Never rely on memory or "looks right" when a command can prove it.
3. **Repair (Bounded)**:
   - On mechanical failure, inspect the exact error and fix the root cause (not a blind retry).
   - Cap retries at **2–3 attempts** per failure mode, with backoff for rate limits (429) and targeted window re-runs instead of redoing the whole job.
4. **Re-verify**: Re-run the exact same mechanical validator after every fix. Deliver only after exit code 0, or report the exact remaining failure.

## 3. Feature Map & "No Code Review Land"
- For any recurring app, site, or pipeline, maintain a concise **feature map / runbook** (baseline preconditions, exact selectors or API endpoints, known quirks, and validation command).
- Whenever the user manually corrects a mistake or asks a status question twice, convert that correction into a permanent mechanical check or add it to the config/skill so it never needs human review again.

## 4. Autonomy vs. Human Escalation
- **Handle autonomously**: Read-only research, scraping/API fetches with backoff, local transcription/processing, schema & format checks, deduplication, retryable transient failures, and draft preparation.
- **Stop and ask the user**: External sends/posts/emails without explicit approval, production deploys or git pushes to shared remotes, purchases/payments, missing credentials/2FA/SSO walls, or unrecoverable ambiguity after bounded retries.
