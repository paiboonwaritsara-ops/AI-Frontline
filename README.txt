AI FRONTLINE v0.19.1.1 | CORE AUDIT A
Upload index.html and README.txt over existing GitHub Pages files.
Base: v0.19.1. No new gameplay rules, map designs or art overhaul.
State checks: unit/squad ID counters and references, map bounds, unit health/energy/fear/morale/ammo/fuel/XP, supply-job Map, weather/difficulty and resource bounds. Invalid saves are rejected before restore. Existing diagnostic now includes 14 checks and a scrollable report.
Actual tests: Node syntax; Chromium four map/mode pairs (30 simulated seconds each, then save/load and one second of simulation); 107 movement-target probes across four maps (27 rural, 27 jungle, 26 desert, 27 snow), all reached destination; 8 malformed save cases rejected; legacy-labelled schema-1 save compatibility; zero page errors in these runs. Storage was mocked. Movement probes isolate navigation from other unit AI; not a full AI or pathfinding audit. No real Android tests. No claim of long-session or exhaustive compatibility. Existing graphics remain provisional; diagnostic UI readability adjusted only.
Next gate: joint review of this patch before deeper individual AI, squad and core system audit. Art, wildlife, voice and UI overhaul remain scheduled after core approval.
Commit: fix: harden core state validation v0.19.1.1
