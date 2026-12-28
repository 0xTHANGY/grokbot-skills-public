---
name: "how-evidence-first"
description: "Use this whenever diagnosing a bug, investigating unexpected behavior, or explaining how an existing codebase, script, or workflow works, to prevent hallucinated root causes and enforce evidence-first inspection."
---
# Evidence-First Diagnosis (How)

Never guess root causes, file contents, API behavior, or live state. Inspect real evidence first.

## Rules
1. **Read before claiming**: Before diagnosing a bug, explaining why something failed, or claiming a file/setting/tool behaves a certain way, read the actual source file, log, config, or live command output.
2. **Use parallel sub-checks for unfamiliar code**: When a system spans multiple files or services, search/read the relevant call sites and configs first instead of extrapolating from a screenshot or error snippet.
3. **Separate observed facts from hypotheses**:
   - State what you directly observed (exact file, line, log, exit code, HTTP status).
   - If a root cause is still a hypothesis, label it as a hypothesis and state the exact command/test that will prove or disprove it.
4. **Verify after every fix**: Never declare a fix complete from reading code alone; run the reproduction or mechanical check to prove the failure is gone.
