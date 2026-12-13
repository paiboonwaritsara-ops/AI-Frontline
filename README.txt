AI FRONTLINE v0.19.1.5 | AI BEHAVIOR STABILITY AUDIT (Phase B)
Base: v0.19.1.4 release ZIP.

Changes
- Advance the cached-route age once per simulation tick for every living unit, including early-return job branches (interior, construction, medical, boarding). Remove duplicate per-branch increments.
- Clear cached path/route goal on new player move, hold, or auto orders.
- Lab reports cached-route age and remaining path points; minor lab text readability improvement.
- Keep existing menu (no live preview), roster/FPV controls, maps and game rules.

Verification (Chromium, desktop environment)
- JavaScript syntax: pass.
- Reproduction fixture: old build failed to retry an empty cached interior path (age 1.9 s); new build moved and renewed the path (age 0.25 s after 0.4 s simulation).
- Targeted path and command fixtures: 4/4.
- Lab: all 16 roles in each of rural/jungle/desert/snow for 30 simulated seconds, integrity and finite values sampled every 5 seconds; no flagged issues. Not a complete role behavior verification.
- 4 modes for 10 simulated seconds each; no integrity flags.
- Current save/load and resume, previous v0.19.1.4 save load: pass using simulated localStorage.
- Roster/FPV/RTS/multi-select: pass at 1280x800, 1024x768 and 390x844, mouse and simulated touch.
- No page errors in the above tests. Actual iPad/Android, live GitHub Pages storage, long sessions and all game situations remain unverified.

Install: extract ZIP, upload index.html and README.txt to repository root replacing old files, commit, confirm Pages deploy, check v0.19.1.5 in UI.
Commit: fix: stabilize AI route lifecycle v0.19.1.5

Roadmap: Phase B user review before proceeding; Phase C autonomous squads, leader/deputy and mission proposal approval UI remain planned, not implemented. Other approved map, dialogue, art, wildlife, sound and HUD plans unchanged.
