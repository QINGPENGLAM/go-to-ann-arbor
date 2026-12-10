# Ann Arbor landmark walk

## Gameplay

Open the full map (M) and choose **Start landmark walk**. First visit the east side of Burton Memorial Tower, then the Diag campus walk, and finish at the Liberty Street entrance to Graffiti Alley. Travel any way you like. Each stop checks in automatically when you are on foot within 25 m of its viewpoint. Arriving by teleport counts once on foot.

The walk is opt-in. Players can take detours, switch modes, or use other activities at any time. While the walk is active, a HUD line shows the next objective, for example **1/3 · Visit the Diag campus walk**. The final check-in shows **Landmark walk complete · 3/3** and hides the quest line. Player one can replay the walk from the map during the session.

## Technical approach and affected files

The game runs directly from `Web/` as static ES modules. `Web/js/main.js` connects controllers, the map, and activities such as golf to the Three.js update loop. The tour fits that architecture with one proximity check per active update.

| File | Proposed responsibility |
| --- | --- |
| `Web/js/quests.js` (new) | Define the ordered stops (`burton`, `diag`, `graffiti`) and track the current index. Given the player’s x/z position, on-foot status and current target, advance once when horizontal distance is ≤25 m. Return the check-in or completion event for the UI. |
| `Web/js/main.js` | Look up stop names in `LANDMARKS` and arrival coordinates in `TELEPORT_LOCATIONS`, both in `city-config.js`. After `controllerManager.update`, read `getActiveEntity().position` from player one. Count Walk mode (`activeMode === 'person'`) when the person is off the bus (`!person.onBus`). Bind map buttons, update the HUD on progress changes, and announce check-ins with `showNotice`. |
| `Web/index.html`, `Web/css/style.css` | Add a start/replay button and an active-tour **Route to next stop** button to the full map. Style the progress line with the existing HUD panels. |

**Navigation and feasibility.** On request, copy the current viewpoint into `mapSystem.waypoint` as `{ x, z, name }`. The existing `city-map.js` draws the route on both maps and clears it near arrival. Track the objective separately so a driver can follow the route, park, and check in on foot after the route disappears. All three viewpoints already exist. Playtest the radius at Graffiti Alley, where the entrance is close to the street.

## Acceptance criteria and testing

- Exercise the quest logic with fixed positions. At 26 m the count holds. At 25 m on foot it advances once. Lingering, visiting a later stop early, passing in a vehicle (including as a bus passenger), and arrivals by player two leave the count unchanged. Check player ownership in split screen.
- Serve `Web/` locally and play the route. Verify the objective and count after each arrival, including a bike-to-walk check-in and a teleport. Confirm one completion notice and a replay starting at 0/3.
- Before starting, walk through the first stop and verify that the quest HUD stays hidden and no check-in fires. Set a personal waypoint and start the walk. Verify the waypoint persists until **Route to next stop** is chosen. Inspect that route on both maps, replace it with a personal waypoint, and finish on foot. Confirm that check-ins preserve the personal waypoint and map search and teleport still work.
- Run `sh Assets/Tools/check-js.sh Web/js/quests.js Web/js/main.js` and check the output for syntax failures.
