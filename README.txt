AI FRONTLINE v0.19.1.19 | INVENTORY & DEPOT ACCOUNTING AUDIT
Base: v0.19.1.18, progression authorized by user.

Upload index.html and README.txt to the existing GitHub Pages repository, replacing the files. Do not upload the ZIP itself. Check deployment and version v0.19.1.19 before acceptance.
Commit: fix: preserve inventory balances and validate depot accounting v0.19.1.19

Changes: fictional inventory balances no longer disappear when storage capacity decreases. Automatic refill stops for a full or over-capacity balance and resumes below capacity. Existing stock can still be consumed. Inventory transfer rejects invalid or aliased balances. Save validation rejects shared inventory objects. The logistics and integrity screens display current capacity and overflow. No changes to unit movement, prices, combat or production UI.

Verified with Chromium controlled tests: 7 capacity checks, 7 transfer arithmetic checks, 5 malformed save cases, legacy and overflow save/load, 8 previous construction-supply receipt checks (both player and AI), 7 previous malformed economy save cases, 6 free depot truck checks, 4 mode/map pairs with 20 simulated seconds per run, no page errors. JavaScript syntax checked. Storage mocked for saves. Screenshots are controlled test scenes, not live gameplay on user's device.

Limitations: no physical Android/iPad or long-duration testing; no live GitHub deployment test. Overflow preservation is a newly chosen game rule; no new vehicle or squad AI. UI roadmap approved: keep construction menu compact; production menus appear only when tapping the corresponding building, to be implemented in the UI phase. Next planned: v0.19.1.20 repair system audit after acceptance.
