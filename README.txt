AI FRONTLINE v0.19.1.45 | BUILDING INTERIOR FPV FOUNDATION
Base: v0.19.1.44

Install: upload index.html and README.txt to the existing GitHub Pages repository.

FPV is an observation mode. The player may look around and return to RTS, but does not directly walk or control the character. Existing AI, initial hold and RTS commands are preserved. Indoor views are selected using actual occupancy or hospital recovery state. 16 room profiles use decorative geometry, not a navigable floorplan. Occupancy count is live; furniture is illustrative, not a bed assignment. Indoor character models, indoor dialogue, vehicle interiors, trenches and sandbag positions are not rendered as rooms. Fuel, power and wall have no room occupancy. No gameplay rules or economy changed.

Tested using Chromium with controlled fixtures and manually stepped existing game functions: 16 room profiles, render-only state equality, barracks entry, look controls, return to outdoor FPV and RTS, old save graph and indoor save graph. Not tested on physical iPad/Android, extended gameplay or GitHub deployment. Existing map flicker fix still requires confirmation on device.

Roadmap preserved: contextual building production UI, double tap same visible role, rally point (already implemented), larger battlefield viewport, map art, wildlife, 300-500 Thai dialogue lines, male voices in five languages, detailed interiors, save/replay audit, balance and performance.
