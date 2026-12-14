AI FRONTLINE v0.19.1.46 | SAVE & REPLAY STABILITY
Base: v0.19.1.45
Upload index.html and README.txt to GitHub main.
Commit: fix: validate saves and deduplicate replay frames v0.19.1.46
Changes: validate state before saving; check save envelope; deduplicate same-time replay frames; guard empty replay; clarify replay is not persisted in saves.
FPV remains observational; no direct movement controls added.
Tests: Node syntax check; Chromium with simulated localStorage, 8/8 checks (manual/auto save, read, load, paused, dedup, first frame, next frame); no page errors in this run. Real browser storage and old save compatibility not tested. iPad/Android and long sessions not tested. Existing map flicker awaits device confirmation.
