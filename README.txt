AI FRONTLINE v0.19.1.21 | AI ECONOMY ACCOUNTING AUDIT
Base: v0.19.1.20. User authorized continuation (all ten acceptance checkboxes selected).

Upload index.html and README.txt to the existing GitHub Pages repository, replacing the files. Do not upload the ZIP itself. Check deployment and version v0.19.1.21 before acceptance.
Commit: fix: validate AI economy records and clarify queue accounting v0.19.1.21

Changes: separate completed, in-progress and ruined buildings in the AI economy report; show paid queue value, number of queued jobs and reserved slots separately from available supplies. Queue value is the sum of prices of current jobs, not lifetime spending. Validate commander credit, next scheduled update, action counter, difficulty, ownership, and event history; reject shared commander/event records between groups. Render history as literal text, not HTML. No changes to AI decisions, economy rates, production costs, movement, or combat. Compact contextual building UI remains on the approved roadmap.

Verification: Node syntax check; Chromium controlled test of 16 invalid data variants and 1 valid record; 7 ledger/save checks; legacy v0.19.1.20 save load; actual UI report and literal-text display test; 4 mode/map pairs simulated for 20 game seconds each; zero page errors in suite. Mocked localStorage. Screenshots show prepared test state, not live gameplay. Separate alias validation implemented but not independently tested. No device, long duration, live deployment or full regression test performed. Next: v0.19.1.22 integrated economy balance and integrity audit after acceptance.
