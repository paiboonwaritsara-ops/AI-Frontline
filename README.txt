AI FRONTLINE v0.19.1.20 | BUILDING REPAIR AUDIT
Base: v0.19.1.19, accepted by user.

Upload index.html and README.txt to the existing GitHub Pages repository, replacing the files. Do not upload the ZIP itself. Check deployment and version v0.19.1.20 before acceptance.
Commit: fix: validate building repair and report actual HP v0.19.1.20

Changes: manual and approved fictional building repair use the same transaction. Invalid, incomplete, ruined or non-player owned buildings cannot be repaired (neutral buildings retain the old eligibility). Engineer must be available; repair blocked for incapacitated, occupied, resting, or busy engineers. Actual HP gain is reported, capped at 25 and at maximum HP. Cost remains 15 supplies per successful action even for a partial repair. Failed actions do not debit supplies. Building UI shows reason and repair audit lists damaged player buildings. Existing vehicle repair, production, combat and movement unchanged.

Verification: Node JavaScript syntax check; Chromium controlled tests 23/23 repair conditions and accounting; real UI click sequence 25 HP then 5 HP then blocked at full; approved repair mission records actual gain; legacy v0.19.1.19 save load and new damaged-building save round trip; 4 mode/map pairs simulated for 20 game seconds each; no browser page errors in successful suite. Save storage mocked. Screenshot scenes arranged for testing. First test run used an invalid test fixture building kind; corrected to barracks and reran successfully.

Limitations: no real Android/iPad, long duration play or live GitHub deployment test. Only building repair audited in depth; vehicle repair remains for a later phase. Compact construction and contextual building production UI remains approved roadmap, including disabled production reason labels. Next: v0.19.1.21 AI economy audit after acceptance.
