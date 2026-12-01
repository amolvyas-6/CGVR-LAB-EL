# Interplanetary Transfer Planner

Final demonstration guide for the Computer Graphics and Virtual Reality (CGVR) Lab. Presented by Amol Vyas and Akshat Arya under the guidance of Dr. Soumya A.

## What the project does

Imagine you want to send a spacecraft from Earth to Mars. Earth and Mars keep moving around the Sun. You have to leave from where Earth will be on launch day and reach where Mars will be on arrival day. If you leave on a different day or travel for a different number of days, you may need a very different route and speed.

Our browser app tries many combinations of launch dates and trip lengths. It shows them on a colour map. When you pick a square, you can see the route in a 3D solar system and move through the trip using a timeline. Earth is always the starting planet. Venus, Mars and Jupiter are the destinations.

**What to say at the start.** “We built a planner that answers two questions. Which trips look cheaper by our speed measure, and what does each trip look like in 3D? In VR, I can point at a result and explore it without leaving the virtual scene.”

### The five objectives from the presentation

| Objective | What we built |
| --- | --- |
| Model transfers | Use the positions of Earth and the target planet to calculate a route for each requested launch date and flight time. |
| Compare options | Show many possible trips on one colour map and let the user filter them with a budget. |
| Show geometry | Draw the planets, their paths around the Sun, the chosen route and a marker for the spacecraft. |
| Enable VR input | Use tracked controller rays to preview and select a result, operate buttons and move along the timeline. |
| Verify physics | Check that the calculated route reaches the requested endpoint and compare two fixed-date cases with NASA's published numbers. |

### How the literature review connects to the project

| Source from the slides | How to explain its role |
| --- | --- |
| Howard D. Curtis, *Orbital Mechanics for Engineering Students* | Explains how to find an orbit that joins two points in a given time and how to break a trip into simpler gravity regions. |
| NASA Earth-to-Mars mission design handbook, Table 2 | Gives reference values for specific launch and arrival dates. We use two of its date pairs to check our calculations. |
| TudatPy Earth–Mars transfer-window example | Shows how a colour map helps compare many trips at once. |
| W3C WebXR Device API | Describes how a browser starts an immersive session and receives headset and controller information. |

## 1. Calculate one possible trip

**Departure date** means when we leave Earth. **Time of flight (TOF)** means how long we travel. **Arrival date** is the departure date plus the time of flight. **UTC** is the shared time standard used to show dates and times consistently across time zones.

An **ephemeris** gives a planet's calculated position and velocity at a chosen time. Think of it as a timetable for where a planet is and how it is moving. Our code uses Astronomy Engine to obtain Earth at departure and the target at arrival. A **state** is the pair of position and velocity. A **vector** is a set of three numbers that gives a position or describes motion in three directions. The calculation uses the Sun as the origin, positions in kilometres and velocities in kilometres per second.

**Lambert's problem** asks, “What starting and ending velocities let a spacecraft go between these two positions in this amount of time under gravity?” The **Lambert solver** is the code that answers this. We use a **Sun-only two-body model** for the flight between planets. The Sun pulls the spacecraft along a curved path. The model treats the planets' neighbourhoods and the flight between them as separate regions, an approximation called **patched conics**. A **zero-revolution** trip reaches the destination before making a full turn around the Sun. **Type I** covers up to 180° around the Sun. **Type II** covers more than 180° without completing a full turn. **Prograde** means the spacecraft goes in the usual direction of planetary motion around the Sun.

From [src/physics/transfer.js](src/physics/transfer.js), in `computeTransfer`:

```js
const departureState = dependencies.departureState
  ?? stateProvider('Earth', new Date(request.departureMs));
const arrivalState = stateProvider(target, new Date(arrivalMs));
```

```js
const r1 = departureState.r.slice();
const r2 = arrivalState.r.slice();
const lambert = lambertSolver(r1, r2, tofSeconds, { referenceNormal: PROGRADE_NORMAL });
```

Here `r1` is Earth's departure position and `r2` is the target's arrival position. `tofSeconds` is the time allowed to get there. The solver gives us the spacecraft's departure and arrival velocities. Full code for the planet positions is in [src/physics/ephemeris.js](src/physics/ephemeris.js). The solver is in [src/physics/lambert.js](src/physics/lambert.js).

## 2. Compare many trips on a colour map

**Hyperbolic excess speed**, written **v∞** and read “v infinity,” is the speed the spacecraft has relative to a planet after escaping it or before being slowed by its local gravity, in the patched-conic model. We estimate it by subtracting the planet's velocity from the spacecraft's velocity at each end and taking the size of the difference.

**Cost proxy** is our simple score for ranking trips. Add the departure and arrival v∞ values. A smaller sum ranks higher. The score is in km/s. This slide uses “cost” to mean a speed-based comparison. Actual fuel or launch requirements depend on the spacecraft and the manoeuvres.

**Departure C3** is the departure v∞ multiplied by itself, in km²/s². It measures how much extra departure energy the transfer requires. The **budget** is the highest score or highest departure C3 the user allows. A **feasible** cell has a valid solution and passes that limit.

From [src/physics/transfer.js](src/physics/transfer.js):

```js
const vInfDeparture = Math.hypot(...v1.map((component, index) => component - departureState.v[index]));
const vInfArrival = Math.hypot(...v2.map((component, index) => component - arrivalState.v[index]));
const c3 = vInfDeparture ** 2;
const cost = vInfDeparture + vInfArrival;
```

`v1` and `v2` are the spacecraft's velocities at the start and end. `Math.hypot` turns the three parts of a velocity difference into one speed.

A **porkchop plot** is a colour map of possible trips. In our app, the horizontal axis is the UTC departure date. The vertical axis is the flight duration in days. Each square, or **cell**, is one tested combination. Blue means lower cost and amber means higher cost. A **sampled grid** is the set of dates and durations we actually tested. For example, 60 dates × 60 durations gives 3,600 cells.

From [src/physics/porkchop.js](src/physics/porkchop.js), inside the grid loop:

```js
const result = computeTransfer({
  target,
  departureMs: departureEpochs[i],
  tofDays: tofDays[j],
}, cellDependencies);
```

**Best transfer** picks the eligible cell with the smallest cost proxy. A C3 budget filters which cells are eligible and the cost proxy still ranks the eligible cells. Budget changes reuse the same calculations. If no cell passes, the Best transfer button is disabled. **Sampled minimum** means the cheapest cell within the chosen dates, durations and spacing. A finer grid or a different search range can give a different result.

From the minimum search in [src/physics/porkchop.js](src/physics/porkchop.js):

```js
if (feasibleForCell(cell, normalizedBudget) && cell.cost < bestCost) {
  bestCost = cell.cost;
  bestIndex = index;
}
```

### How the map appears without blocking the view

A **Web Worker** runs calculation code separately from the browser's main page work. The worker calculates the grid and sends its arrays of numbers back so drawing and input can continue. A **texture** is data the graphics card can read. Here, the texture holds grid scores. A **shader** is a small graphics program. It reads the score for each square, chooses its colour and dims squares above the budget.

From [src/workers/porkchop.worker.js](src/workers/porkchop.worker.js):

```js
const grid = generatePorkchop(message?.config);
postMessage({ id, grid }, [
  grid.costs.buffer,
  grid.c3.buffer,
  grid.departureEpochs.buffer,
  grid.tofDays.buffer,
]);
```

Full worker setup is in [src/app/gridService.js](src/app/gridService.js). The plot and its colours are in [src/scene/porkchop.js](src/scene/porkchop.js) and [src/shaders/porkchop.frag.glsl](src/shaders/porkchop.frag.glsl).

## 3. Draw and animate the selected trip

An **orrery** is a model of the solar system that shows the planets and their motion. **Three.js** is the JavaScript library we use to draw the 3D scene. **Trajectory** means the path the spacecraft follows. **Propagation** means calculating where the spacecraft will be after a chosen amount of time, starting from its known position and velocity.

When you select a trip, we calculate 128 points along the path to draw the line. **Playback** moves forward in simulated time. **Scrubbing** means dragging the timeline to a time you want to inspect. A position halfway across means half of the trip's time has passed. The simulated date drives both the spacecraft and the planets. The view can enlarge planet markers so you can see them. This changes the drawing scale.

From [src/main.js](src/main.js), when a transfer is selected:

```js
const samples = sampleTrajectory(transfer.r1, transfer.v1, transfer.tofSeconds, 128);
```

From `setMissionPosition` in the same file:

```js
const elapsedSeconds = selectedTransfer.tofSeconds * boundedProgress / 100;
const epochMs = selectedTransfer.departureMs + elapsedSeconds * 1000;
```

`boundedProgress` is the timeline position from 0 to 100. `epochMs` is the simulated UTC instant stored as a number of milliseconds. The app uses `propagateState` to advance the spacecraft and passes the resulting position and simulated time to the scene.

Full code is in [src/physics/propagate.js](src/physics/propagate.js) for motion, [src/scene/trajectory.js](src/scene/trajectory.js) for the path and spacecraft marker, [src/scene/orrery.js](src/scene/orrery.js) for the planets and [src/scene/plannerScene.js](src/scene/plannerScene.js) for the shared scene.

## 4. Explain the Mars result and how we checked it

The example in the slides searches departures from **1 July 2026 through 1 March 2027 UTC** and durations from **100 to 400 days**. All **3,600 cells** in this run gave valid solutions.

| What the best sampled cell shows | Value |
| --- | --- |
| Departure | 1 November 2026 at 13:25 UTC |
| Arrival | 6 September 2027 at 00:48 UTC |
| Flight time | 308.47 days |
| Route | Type II prograde |
| Departure / arrival v∞ | 3.045 / 2.569 km/s |
| Cost proxy | 5.615 km/s |
| Departure C3 | 9.273 km²/s² |

**Endpoint closure** checks that the calculated path actually arrives where it should. We move the spacecraft forward for the full flight time and measure the distance between its final position and the requested arrival position. The solver accepts a miss of at most **1 km**.

From [src/physics/lambert.js](src/physics/lambert.js):

```js
const endpoint = propagateState(r1, v1, tofSeconds, { mu });
const closureKm = endpoint.valid
  ? Math.hypot(...endpoint.r.map((component, index) => component - r2[index]))
  : Infinity;
```

Here `mu` is the gravity constant for the central body used by the solver. In this project the central body is the Sun.

**RK4** is a second way to calculate the flight. It moves the spacecraft forward in many small steps, combining several estimates of its motion at each step. We used it to check the same starting conditions independently. In the two NASA cases, the RK4 endpoint misses were below **0.00001 km** within our simplified model. That checks the math of the simulated route. Real missions face additional effects such as pulls from other bodies and the details of launch and arrival burns.

From [scripts/validate-physics.mjs](scripts/validate-physics.mjs):

```js
assert.ok(rk4ErrorKm < 1, `Independent RK4 endpoint error: ${rk4ErrorKm} km`);
assert.ok(Math.abs(c3 / fixture.c3 - 1) < 0.05, `NASA C3 comparison exceeds 5%: ${c3}`);
```

The script allows a 5% difference for its NASA comparison. The actual C3 differences in the two fixed-date cases were under **0.5%**. The project suite passed **123 tests** for the presentation. The NASA cases use their own fixed dates. The default Mars grid result above uses the date and duration that minimize our cost proxy among the sampled cells.

To reproduce the evidence, run these commands from the project folder:

```bash
npm test
npm run validate:physics
npm run benchmark:grid -- Mars
```

## 5. VR implementation

**Virtual reality (VR)** puts the viewer inside a 3D scene and tracks where they look and point. **WebXR** is the browser interface that gives the app access to the headset and controller movements. A **session** is the period between entering and leaving VR. **Stereo rendering** draws a slightly different view for each eye to give a sense of depth. The **workbench** is the arrangement of the 3D solar system, chart, controls and results around the viewer.

The user presses **Enter VR**, and the browser opens an immersive session if it can. In the scene, a **controller ray** acts like an invisible line pointing from the controller. **Raycasting** checks what that line touches. **Hover** means pointing at a cell to preview it. **Picking** means pressing the trigger to select it. The workbench reads where the ray met the plot and converts that spot into a row and column. The same chosen trip and mission time power both desktop and VR views.

From [src/xr/entry.js](src/xr/entry.js), inside `startSession`:

```js
const session = await xr.requestSession('immersive-vr', SESSION_OPTIONS);
```

From [src/xr/workbench.js](src/xr/workbench.js), in `hitTest`:

```js
raycaster.intersectObjects(interactiveObjects, false, reusableHits);
```

```js
const cell = plot.getCellAtUV(hitRecord.uv.x, hitRecord.uv.y, scratchCell);
```

**UV coordinates** tell the app how far across and up the plot the ray hit, using numbers from 0 to 1. The plot converts that position into a cell. The controller also triggers buttons and can drag the timeline. **Recenter** moves the workbench back in front of the viewer.

Full VR code is in [src/xr/entry.js](src/xr/entry.js) for session start and end, [src/xr/workbench.js](src/xr/workbench.js) for panels and hit testing, [src/xr/controllers.js](src/xr/controllers.js) for pointing and trigger actions, [src/xr/input.js](src/xr/input.js) for controller profile and thumbstick handling, and [src/xr/layout.js](src/xr/layout.js) for arranging and scaling the workbench. [src/main.js](src/main.js) connects VR actions to the shared mission state.

The Meta Immersive Web Emulator supplies simulated headset and controller movements in Chrome. The project documents a Quest 3 emulator rehearsal. A physical-headset run is needed to measure real headset performance.

### Set up VR for the live demo

1. Run `npm run dev` from the project folder and open the displayed localhost address in Chrome.
2. Install Meta's [Immersive Web Emulator](https://chromewebstore.google.com/detail/immersive-web-emulator/cgffilbpcibhmcfbgggfhfolhkfbhmik). Enable it for the current site using the extension toolbar button, then reload the page.
3. In Immersive Web Emulator 2.0, choose the **Meta Quest 3** profile and enable **stereo rendering**. Older versions show the controls under **DevTools → WebXR**.
4. Press **Enter VR** on the page. If the page reports that VR is unavailable, check the extension's site access and reload. Use HTTPS for a hosted copy. Localhost also provides the secure browser context required by WebXR.
5. Use the emulator's controller movement and trigger controls to point and select inside the scene. Rehearse with both controller rays and follow the input hints shown in the workbench. On supported Touch profiles, the horizontal thumbstick moves the timeline, left **X** cycles the destination and right **A** chooses the best transfer. The in-world buttons also provide these actions.

On a single projector, maximize the browser at 100% zoom. Show stereo briefly, then turn it off in the emulator for a larger audience view.

### VR controls during the demo

The solar system is in front of you. The chart, **Play** and the timeline are on the left. **Mission**, **Search** and **Display** are on the right.

| Where | Control | What it does |
| --- | --- | --- |
| Mission | **Destination** | Choose Venus, Mars or Jupiter. Their starting flight-time search ranges are 80–220, 100–400 and 450–1,200 days. Earth stays the departure planet. |
| Mission | **Budget filter** | **None** includes every valid cell. **Cost proxy** starts at 6 km/s and changes by 0.5 per press. **Departure C3** starts at 15 km²/s² and changes by 5 per press. Cells over the limit are dimmed. |
| Mission | **Best transfer** | Selects the cheapest eligible cell. The **unrestricted minimum** is the cheapest valid cell overall. The **feasible minimum** is the cheapest cell that fits the budget. The button is disabled if the grid is missing or no cell qualifies. |
| Search | **First / Last departure (UTC)** | Sets the earliest and latest dates considered. Each press moves a bound by seven days. |
| Search | **Shortest / Longest flight** | Sets the shortest and longest durations considered. Each press moves a bound by ten days. |
| Search | **Samples per axis** | Changes the number of dates and durations sampled. The range is 2–120 per axis and the VR buttons step by ten. A finer grid takes more work to calculate. |
| Display | **Larger model**, **Radii enlarged / Physical radii** | Changes the size of the solar system view or the sizes of the planet markers. Jupiter uses a scale that fits its wider orbit into the scene. |
| Display | **Reset display**, **Restore Mars defaults** | Reset display restores the model scale and marker sizes. Restore Mars defaults also recovers invalid mission inputs by resetting the destination, search settings and budget. Press **Compute grid** afterwards. |
| Below the tabs | **Compute grid**, **Recenter**, **Exit VR** | Calculate a new map, bring the workbench in front of you or return to desktop with the current mission. |
| Left panel | **Play** and the timeline | Watch the trip at a speed suited to the demo, or hold the trigger over the timeline and sweep the ray to choose the time yourself. |

Changing the destination, dates, flight times or sample count clears the old map. Press **Compute grid** to see the new search. On desktop, use **Search settings** for the same inputs and choose a budget type to reveal its limit field.

### Extra demonstrations and questions

- **Recompute in VR.** Clear the budget, choose Jupiter and open **Search**. Move the first departure by +7 days, the longest flight by +10 days and the grid from 60 to 70 samples per axis. Press **Compute grid**. Explain that the worker calculates the new map while the browser can keep drawing the scene.
- **Show what display scale does.** Open **Display**, toggle **Larger model** and switch the radii mode. Move the emulated headset lower and press **Recenter**. The drawing changes size and position while the mission calculation uses the same distances.
- **Explain the fuel estimate if asked.** The default Mars minimum is about **5,091 kg of propellant** under the project's example spacecraft and orbit settings. Propellant is the material the spacecraft uses to push itself. The estimate includes ideal speed changes to leave an orbit around Earth and enter one around Mars. The calculation and its assumptions are in [docs/project-parameters.md](docs/project-parameters.md) and [src/physics/propellant.js](src/physics/propellant.js).
- **Explain the model limits.** The calculated trip assumes speed changes happen instantly and uses the Sun's pull during the flight. A detailed mission would also need to account for launch vehicle limits and small changes caused by other forces. Gravity assists, which use a close pass by a planet to change course, and low-thrust trips, which push gently over a long time, are outside this model.
- **Explain the performance readout if asked.** Cadence shows how often the app produces frames. Callback timing measures how long its frame-update code takes. Draw counts show how many drawing requests the renderer makes. Name the browser and emulator when reporting those numbers. A physical headset test is needed to measure headset performance.
- **Reset for the next run.** Reload the page, or choose **Display → Restore Mars defaults** and press **Compute grid**.

## Demo timeline and proof of objectives

Start with a fresh page and the default Mars search. Keep the output of `npm run validate:physics` open in a terminal for the final check. If you have extra time after showing the Mars result, use the Jupiter and display demonstrations above before exiting VR.

| Time | What to do live | What to point out and which objective it proves |
| --- | --- | --- |
| 0:00–0:40 | Open the planner and press **Enter VR**. Point out the solar system and the chart. | Earth is the starting point. Show which chart axis is the launch date and which is the flight time. |
| 0:40–1:25 | Aim at a valid Mars cell, pause so the preview appears, then press the trigger. Select a different valid cell. | The dates, cost and route change together. This shows **Model transfers** and **Enable VR input**. |
| 1:25–2:05 | Point out the route and the spacecraft marker. Press **Play**, pause, then hold the trigger and drag the timeline. | The craft moves along the path and the planets move with the same simulated date. This shows **Show geometry** and **Enable VR input**. |
| 2:05–3:00 | In **Mission**, choose **Departure C3** with a budget of 15 km²/s². Show dimmed cells and press **Best transfer**. Reduce the limit to zero, then clear the budget. | The filter changes which cells are eligible. At zero, no Mars cell passes and Best transfer is disabled. Clearing the filter returns the sampled minimum. This shows **Compare options**. |
| 3:00–3:45 | Keep the default Mars grid, clear the budget and select **Best transfer**. Show the result in the workbench and compare it with the slide. | Point to 308.47 days, 5.615 km/s and C3 of 9.273 km²/s². Explain that these numbers describe the best cell among the 3,600 tried. This shows **Compare options** and **Model transfers**. |
| 3:45–4:20 | Press **Exit VR** and point out the same mission on desktop. | The selected mission carries across views. If immersive entry fails during the presentation, use the desktop controls to show the numerical and rendering objectives, and explain the controller code from this guide. |
| 4:20–5:00 | Show the terminal output for `npm run validate:physics`. Point to both NASA C3 pairs and both RK4 endpoint errors. | The fixed-date C3 values agree within 0.5%, and the independent calculation lands within the required endpoint tolerance for both cases. This shows **Verify physics**. |
