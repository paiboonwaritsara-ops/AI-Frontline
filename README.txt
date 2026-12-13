AI FRONTLINE v0.8.0 | VEHICLE & CREW UPDATE
Replace index.html and README.txt in the existing GitHub Pages repository.
Commit: feat: add six vehicle classes and individual crews v0.8.0
Vehicle types: tank, APC, troop truck, supply truck, ambulance, repair truck.
Tank factory produces tank/APC; construct a transport factory to produce the other four.
Each vehicle production includes one named crew member, counted separately against the 100-unit limit. Select a vehicle, then select friendly infantry from the roster and press Board. Exit unloads everyone, including the driver; an empty vehicle remains stationary. Crew disembark when a vehicle reaches zero HP. Capacities include the driver.
Country-specific palette variants and six original pixel silhouettes. Support effects are simplified proximity-based HP/energy changes. Vehicles share existing navigation; no detailed national models, fuel, component damage, actual casualty transport or complete enemy production AI. Mobile and APK testing deferred.
Tests: Node syntax check; Chromium page load/start, 6 production jobs, board/exit, empty vehicle stop, destroyed vehicle release, ambulance HP effect, 60 simulation steps, gallery for all 5 nations. No observed JS page errors in these cases. Not exhaustive regression testing. Screenshots are staged browser test scenes.
