AI FRONTLINE v0.10.0 | TRENCH & FORTIFICATION UPDATE
Install: extract ZIP, upload index.html and README.txt to existing AI-Frontline repository root. Commit directly to main; GitHub Pages publishes the same URL.
Commit: feat: add fortification structures and sharper pixel rendering v0.10.0
New: four original pixel structures, 16 building catalog entries, shared construction queue/worker system, structure occupancy, game-only cover status, deterministic terrain flecks, render density .94 (was .82).
Testing: Node syntax check; Chromium local HTML injection, start game, 16 catalog entries, simulated construction with engineer positioned at entry, trench entry/exit, game cover flag, wall occupancy denied, infantry production. No JS page errors in these tests.
Limitations: shared rectangular obstacle footprints, generic indoor behavior, no terrain excavation or building destruction; no full regression of medical or vehicle workflows, no physical Android testing or performance measurement. Prices/timing are provisional game values.
