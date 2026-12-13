AI FRONTLINE v0.6.0 | BUILDING & PIXEL CLARITY UPDATE

Upload index.html and README.txt over the existing GitHub Pages files.
Commit: feat: add building interiors and sharper pixel rendering v0.6.0

New:
- Four neutral building types (home, warehouse, clinic, hall) plus camps.
- Select a soldier from the roster, then a building on the map or cycle using the Buildings button. Press Enter building. Select occupants from the roster and press Exit building. Vehicles cannot enter. Capacity includes reservations; opposing teams cannot share an occupied building.
- Unordered infantry with low energy may enter a nearby available building, rest and leave automatically. Clinic restores HP; other interiors restore energy and reduce fear.
- Building details: HP, capacity, occupants, pending entries. Selected nearby engineer can repair a damaged building for 15 supply (+25 HP). Initial neutral building wear is a test fixture; destruction is not implemented.
- Render layer density 0.60 -> 0.82; nearest-neighbor scaling retained. Veteran star font 9/10 -> 6/7 pixels minimum/scaling, same alpha and max three stars.
- Existing 5 nations, 16 classes, squads, tanks, camp placement and map 1080x780 retained.

Validation: Node syntax check; Chromium using set_content (local file URL blocked by browser policy). Tested initial setup, same nation opposing teams, all 16 class production, tank, uniform gallery, walk into building, rest, exit, capacity reservation, opposing base entry rejection, repairs, AI auto-rest and exit, squad creation, camp placement, three-star threshold, zoom, short simulation tick. No page errors in two test runs. Not a complete regression or performance benchmark.

Limits: abstract interiors, no indoor map, no building capture/destruction, no combat damage to buildings, some class behaviors incomplete, potential path congestion and HUD overlap. Graphics are procedural 2.5D, not equivalent to the target concept art. Android real-device testing deferred until final stages.
