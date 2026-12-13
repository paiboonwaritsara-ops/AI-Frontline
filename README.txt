AI FRONTLINE v0.19.1.4 | AI ROLE & BEHAVIOR AUDIT (Phase B)
Base: v0.19.1.3a. No new combat mechanics or art changes.
- Reject invalid assistance calls, including unavailable helpers and units with explicit orders.
- Do not assign expired patients; release invalid or mismatched patient references; reset incomplete care progress on interruption.
- Return interrupted carried patients to waiting state; preserve unrelated valid helper references.
- Exclude buildings with zero health from recovery destinations.
- Add read-only role/job diagnostic text in AI Laboratory.
- Preserve roster camera focus and FPV switching, no preview canvas on setup.
Install: extract ZIP, upload index.html and README.txt over the existing files on GitHub main, commit, verify deployment and version v0.19.1.4.
Commit: fix: audit role state and helper assignments v0.19.1.4
Tests: Node syntax; Chromium 12 focused assistance/medical state assertions, one invalid recovery-destination case, all 16 infantry roles in each of 4 maps for 5 simulated seconds (64 role/map combinations, smoke test only); save/load with simulated storage including v0.19.1.3a save; camera roster/FPV regression in three viewports (mouse and simulated touch); setup has no canvas. Zero page errors in these test runs. Not an exhaustive role or long-duration test; physical Android/iPad and deployed storage not verified. Further Phase B checks and joint acceptance required before Phase C.
Roadmap unchanged: map sizes/random factions in Phase G, ten maps and visual/UI/sound/wildlife/dialogue plans retained; no new features implemented here.
