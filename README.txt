AI FRONTLINE v0.19.1.5a | ROSTER CAMERA HOTFIX
Base: v0.19.1.5.
- Keep roster buttons stable when unit status changes; show actual names, role and ID.
- Add a persistent named unit selector in the battle header for single-unit switching in RTS and FPV.
- Recenter RTS after layout updates; return to selected unit after FPV.
- Add an explicit follow button to the soldier life/history panel.
- Keep existing RTS multi-select behavior for roster buttons; header selector explicitly switches to one unit.

Verification: Node syntax check; Chromium at 1280x800, 1024x768, 390x844 and 844x390 (mouse and simulated touch). Stable roster node on squad status change, actual names, RTS centering, FPV switching, RTS return, multi-select, life panel follow and restart all passed. No page errors in these tests. Native select choice automated; actual iPad/Safari and Android behavior and saves not retested. Exact reported device symptom not reproduced.

Install: extract ZIP, upload index.html and README.txt replacing root files; commit; check Pages deployment and version v0.19.1.5a.
Commit: fix: stabilize named unit switching v0.19.1.5a
Roadmap: Phase B hotfix pending user acceptance; Phase C remains planned.
