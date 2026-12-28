---
name: "feature-map-verification"
description: "Use this when building or maintaining automated browser, UI, or app verification workflows so agents follow a structured per-feature map of preconditions, stable selectors, and assertions instead of guessing."
---
# Feature Map Verification

Maintain a living feature map so agents can drive and verify any web app, desktop app, or recurring site reliably without blind trial-and-error.

## 1. Directory Layout
Create a `references/features/` folder beside the project or skill:
- `references/features/README.md`: baseline preconditions (login state, viewport size, default route, dev server command) and shared driving conventions.
- `references/features/<feature-name>.md`: one file per user-facing feature.

## 2. Per-Feature Recipe Format
Each feature file should record:
1. **Entry path / URL**: exact route or trigger to reach the feature.
2. **Stable selectors**: prefer ARIA roles/labels (`role=button[name="..."]`) and explicit `data-component` / `data-testid` attributes; avoid brittle CSS class chains.
3. **Observable wait conditions**: poll real DOM/network/state changes instead of fixed sleeps.
4. **Verification assertions**: what proves the feature works (visible elements, zero console errors, zero failed network requests, expected layout/screenshot).
5. **Known quirks**: overlays to dismiss, rate limits, or auth preconditions.

## 3. Maintenance Rule
Whenever a UI selector changes or an agent fails to navigate a feature, update the matching `references/features/<feature-name>.md` file immediately so future runs succeed on the first try.
