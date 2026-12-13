AI FRONTLINE v0.19.0 | SYSTEM INTEGRATION
Upload index.html and README.txt over the existing GitHub Pages files.
Changes: validate save data before loading; preserve v0.18.0 save slots; reset interaction state and clock accumulator; clear stale vehicle selection; preview omits old battle HUD/effects; spectator can access save/replay/menu/diagnostics; read-only integrity report; minor HUD contrast and focus outlines.
Tests: Node syntax; Chromium DOM with mocked localStorage; four game modes; 4 factions for 60 game seconds (54 units); manual and auto slots, v0.18.0 save compatibility, rejection of duplicate unit IDs without modifying current state, embedded FPV and limits, replay state preservation. No page errors in these cases. Actual browser navigation/storage blocked by test environment. Not an exhaustive regression or Android test. Existing game mechanics unchanged.
Next: v0.19.1 multi-map foundations; v0.19.2 choose art direction together; v0.19.3 terrain graphics; wildlife/aquatic life thereafter. Preserve remaining roadmap.
Commit: fix: integrate game state and validate saves v0.19.0
