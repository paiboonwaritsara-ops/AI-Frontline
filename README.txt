AI FRONTLINE v0.15.0 | SOLDIER LIFE, VETERAN & SMOKE UPDATE
Replace index.html and README.txt in the existing GitHub repository. No APK build needed for web demo.
Commit: feat: add soldier life profiles day night and pixel smoke v0.15.0
New: six personality labels, simulated rest cycle for selected idle infantry classes near their base, squad acquaintances, soldier history and profile, XP and rank tracking, 240-second day/night cycle, layered pixel particles with low/medium/high caps, terrain flecks.
Controls: แฟ้มทหาร (soldier profile); ควัน (smoke quality); แสงตามเวลา (toggle visual lighting).
Smoke is cosmetic. History is session-only; relationships and role XP tracking are preliminary; not all nine proposed visual scenarios independently tested. No real-world tactical/medical model.
Tests: node --check; Chromium set_content; controlled rest/relationship/rank/history, smoke types and low cap, night overlay, reset and 60 seconds of simulation; no page errors observed. No Android device test, no complete regression suite.
