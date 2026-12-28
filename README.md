# Agent Verification & Reliability Skills

Public collection of 8 reusable Skills for Grok Bot templates. Each Skill is a Markdown playbook an agent can load before a task. Together they cover mechanical verification, evidence-first diagnosis, browser checks, Skill evaluation, architectural guardrails, and graduated cloud automation.

This repository is a sanitized snapshot. Local machine paths and personal project details have been replaced with generic placeholders such as `<skills-dir>/` and `<workspace>/`.

## The 8 Skills

| Skill | What it does |
| :--- | :--- |
| [`autonomous-verification-loop`](autonomous-verification-loop/SKILL.md) | Execute, verify, bounded repair, then re-verify before delivery |
| [`media-transcript-verify`](media-transcript-verify/SKILL.md) | Catch dropped speech gaps, hallucination loops, misspelled tickers, and format violations in local transcripts and summaries |
| [`feature-map-verification`](feature-map-verification/SKILL.md) | Keep a per-feature map of preconditions, stable selectors, and assertions |
| [`how-evidence-first`](how-evidence-first/SKILL.md) | Diagnose from real source, logs, and command output instead of guessing |
| [`browser-cdp-control`](browser-cdp-control/SKILL.md) | Drive and verify web or desktop apps with Playwright / CDP |
| [`skill-blind-eval`](skill-blind-eval/SKILL.md) | Blind sub-agent evals, cross-model judging, and hill-climbing |
| [`dune-hard-guardrails`](dune-hard-guardrails/SKILL.md) | Enforce invariants with directory isolation, static checks, CI, and single-writer state |
| [`cloud-triage-automerge`](cloud-triage-automerge/SKILL.md) | Move from local proof to cloud triage and auto-merge only after verification gates pass |

## How to use

1. Copy the Skill folders you want into your agent's Skill library directory, keeping each `SKILL.md` inside its own folder:

   ```bash
   git clone https://github.com/0xTHANGY/grokbot-skills-public.git
   cp -R grokbot-skills-public/autonomous-verification-loop <skills-dir>/
   ```

2. Replace placeholders such as `<workspace>/` and `<skills-dir>/` with the paths on your machine. Do not treat the placeholders as real directories.
3. Load a Skill when its `description` matches the task, and follow its steps before delivery.
4. Prefer the mechanical checks named in each Skill. Deliver only after those checks pass, or report the exact remaining failure.

## How to pull updates

```bash
git clone https://github.com/0xTHANGY/grokbot-skills-public.git
cd grokbot-skills-public
git pull
```

After pulling, copy the updated Skill folders into `<skills-dir>/` again if your agent does not read this checkout directly.
