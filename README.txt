AI FRONTLINE v0.9.0 | MEDICAL & CASUALTY UPDATE
Replace index.html and README.txt in existing GitHub repository.
Commit: feat: add casualty evacuation and hospital recovery v0.9.0

Changes: fictional downed state, 45 game-second rescue window, automated medic assistance (3 game seconds), EVAC stretcher transport and ambulance transport (one dedicated patient slot), hospital bed reservation and recovery (10 game seconds), medical XP and event log. Stable patients wait for transport. Build a field hospital and recruit EVAC or ambulance; helpers operate when not assigned another order. All timings and HP are fictional game balance, not medical guidance.

Validation: node syntax check; Chromium via set_content; scripted isolated scenarios for medic/stretcher/hospital and ambulance, timeout, interrupted helper, capacity, nation selection with duplicate country, soldier queue; short integrated run, zero page errors observed. Screenshots are staged test scenes. No exhaustive regression or physical Android test.
Limitations: simplified animation, no detailed injury types, no patient death after stabilization, ambulance dedicated patient slot separate from crew capacity, no real medical procedures; existing pixel art remains. Prior features retained in source, not all independently retested.
