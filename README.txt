AI FRONTLINE v0.19.1.18 | VEHICLE PRODUCTION QUEUE AUDIT
Base: v0.19.1.17 (user accepted)

Upload index.html and README.txt to the existing GitHub Pages repository, replacing the files. Do not upload the ZIP itself. Check deployment and version v0.19.1.18 before acceptance. Commit: fix: make vehicle and crew delivery atomic v0.19.1.18

Changes: vehicle delivery validates live ready factory, type and capacity; creates vehicle and crew as one operation; rolls back newly added units and ID counter on failure; retains queued job and retries without charging again. New vehicle jobs record crew role; older queue saves remain supported. UI shows reserved slots for vehicles and crew, delivery wait status, and vehicle queue audit. Existing free depot truck retains reserved-capacity protection.

Verified in Chromium: nine vehicle types; 12 edge assertions (including forced boarding failure, rollback, retry, duplicate prevention and legacy saves), five capacity assertions, six free depot truck assertions; infantry regression 15 assertions, 10 invalid queue cases, six reservation checks; four mode/map pairs with 20 seconds simulated game time. No page errors in these runs. Storage mocked for save/load. JavaScript syntax checked.

Limitations: no physical Android/iPad or live GitHub deployment test, no full long-duration regression; tests create controlled scenes and deliberately mock a failed boarding operation. No new vehicle behaviors, graphics overhaul or changes to prices/production time. Next: v0.19.1.19 supply depot and logistics audit after acceptance.
