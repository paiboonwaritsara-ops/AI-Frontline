AI FRONTLINE v0.19.1.7 | SQUAD LEADERSHIP (PHASE C)
Base: v0.19.1.6.
- Each squad has a leader (L) and, when at least two eligible members exist, a deputy (D). Living members without casualty status are eligible. Existing leader-role units are preferred, then XP descending, then unit ID ascending for new appointments.
- Keep eligible incumbents. If the leader becomes unavailable, promote the eligible deputy first; appoint a new deputy from the remaining eligible members. Recovery does not automatically reclaim a position. Empty officer positions remain null when no eligible member is available.
- Reconcile on existing squad lifecycle events (tick, regroup, disband, restore). L/D are squad assignments, not new soldier classes. Existing individual AI and follow behavior remain unchanged apart from the leader reference.
- Display L/D in roster, map labels, unit details, integrity report and laboratory. No new large panels.
- Save deputy reference using existing graph schema; reject duplicate/foreign/missing deputy references; hydrate valid legacy saves without a deputy.

Verification: Node syntax check; Chromium: 15 targeted leadership and UI cases, 3 malformed deputy save rejection cases, v0.19.1.6 save migration, new save roundtrip, four paired mode/map simulations (20 game seconds each), four initial groups, roster RTS/FPV switching. Zero page errors in completed test run. Storage mocked. No actual iPad/Android, long-duration or full cross-product regression. No automatic new squad creation, mission generation or approval in this release.

Install: extract ZIP; upload index.html and README.txt replacing root files; commit; verify Pages deployment and version v0.19.1.7.
Commit: feat: add squad deputy and leadership succession v0.19.1.7
Roadmap: next v0.19.1.8 automatic grouping after joint acceptance; mission proposals, approval, reports, special units SP-01..07, further integration, art and other planned phases retained.
