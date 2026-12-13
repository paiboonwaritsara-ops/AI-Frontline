AI FRONTLINE v0.13.0 | ENVIRONMENT DESTRUCTION & GRAPHIC UPDATE
Install: Extract ZIP; upload index.html and README.txt over previous GitHub Pages files.
Commit: feat: add simulated environment damage and pixel ruins v0.13.0
Changes: simulated building damage, ruins, disabled production, path grid refresh, evacuation, tree stumps, vehicle component values, repair recovery, wrecks, pixel dust and surface wear. Existing five-nation demo remains the base.
Testing: node --check; Chromium using locally loaded HTML content; controlled damage, queue removal, occupant exit, navigation update, tree damage, vehicle repair and wreck, new-game reset, 60 simulated seconds. No page errors observed in these cases.
Limits: game-only abstract damage values; trees and wrecks are visual props, not physical obstacles; no terrain excavation or full physics, no reconstruction of ruins; canceled destroyed-building queues do not refund; no full regression or Android APK/device testing. Building damage is tied to nearby simulated game events. Repair is inherited from previous versions and vehicle component recovery follows HP gains. Test screenshot is staged, not a normal-play benchmark.
