AI FRONTLINE v0.17.1 | FREE LOOK FPV
Cumulative patch: includes v0.17.0. Upload index.html and README.txt, replacing existing files.
Commit: feat: add limited free look observer camera v0.17.1
Select unit, press มุมมองทหาร. Drag to look (horizontal +/-60 degrees, vertical +/-45 degrees, horizontal FOV 90). Return RTS button or Escape. Simulation continues unless paused. Vehicles and drones use approximate viewpoints. No direct character control.
Original game data shared. Canvas software perspective renderer with flat ground, simple building boxes and pixel billboards. Approximate obstruction; no full 3D interiors, no actual cockpit model, no full depth buffer. Weather visual-only. Android and exhaustive regression pending.
Test: node --check; Chromium open/close, angle clamps, time advances, truck/drone camera, spectator mode, lost subject fallback; zero page errors in tested cases. Screenshot staged near base.
