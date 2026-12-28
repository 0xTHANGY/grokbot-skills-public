---
name: "browser-cdp-control"
description: "Use this when verifying web or Electron/desktop apps locally or post-deploy via Playwright/CDP to capture DOM state, accessibility trees, console/network errors, screenshots, and performance traces automatically."
---
# Deep Browser & App Control Verification

Verify web and desktop apps directly through Playwright / Chrome DevTools Protocol (CDP) instead of asking humans to paste screenshots or console logs.

## 1. Capabilities to Wire Up
- Launch or attach to an isolated local dev build (never share state across parallel runs).
- Drive flows using ARIA roles/labels and `data-component` / `data-testid` selectors from the project's Feature Map.
- Capture on every check:
  1. Console errors and uncaught page exceptions.
  2. Failed network requests (4xx/5xx or aborted assets).
  3. Accessibility tree / DOM state assertions (poll observable state, avoid fixed sleeps).
  4. Viewport screenshots (e.g. `1440x900` desktop + mobile) for visual layout and overlap checks.
  5. Optional CPU/heap/frame-budget profiles when debugging performance regressions.

## 2. Verification Loop
1. Reproduce the bug or user flow headlessly and record the failing evidence.
2. Apply the code fix.
3. Re-run the exact control script; pass only when assertions succeed with zero console errors, zero broken assets, and clean visual checks.
