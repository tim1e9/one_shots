# Swim Home

## Assignment

Build **Swim Home**, a complete, playable macOS arcade game, from scratch in the supplied workspace. Complete the game in this benchmark attempt. Build, play, test, and revise it as needed. Deliver the source, local assets or offline asset generators, CMake build, automated tests, and a short README with exact build, test, and launch commands.

### Platform and build

- Target native macOS with **C11**, Apple Clang via the Xcode Command Line Tools, **CMake and CTest**, and **SDL3** from Homebrew. SDL3 is the only third-party game library. Use SDL3 for windowing, input, drawing, and sound. Use the C standard library for the simulation. An optional offline asset generator may use Python 3’s standard library.
- Keep the game rules and state, called the **simulation** below, in C code that can advance one tick at a time. Keep SDL, the system clock, file I/O, rendering, and audio devices in the desktop layer. Compile the same simulation code into the game and the tests. Bound course and object storage. This separation should make the game rules reusable on a future ESP32 handheld. Deliver the Mac game.
- Bundle or generate the assets locally. The finished game must build and run offline once the stated development tools are installed. Use original sprites, typography, and music.
- From the project root, support `cmake -S . -B build`, `cmake --build build`, `ctest --test-dir build --output-on-failure`, and `./build/swim_home`. Also support `./build/swim_home --seed 42`. Register the tests with CTest by default.

### Premise and player flow

The player jumps off a boat off the coast of Florida and swims north to a sandy beach. Along the way, the swimmer can clean up floating trash while dodging rocks, motorboats, and sharks and trying to leave the sea turtles undisturbed. Use a playful Florida arcade tone.

| Screen | Required behavior |
| --- | --- |
| Title | Show **Swim Home** and a Space prompt. Space opens difficulty selection. |
| Difficulty | Offer **Easy**, **Medium**, and **Difficult**, with Easy selected initially. Up or Left selects the previous option, and Down or Right selects the next. Highlight the current option and show the course seed. Space starts the selected course. |
| Swim | Hold the arrow keys to swim in four directions. Space starts a brief dive and works while a direction is held. Releasing the arrows stops movement. The camera follows the swimmer through the water as the player heads north. |
| Failure | Rock, motorboat, and shark failures each show the cause. Freeze the run at the point of failure. Space retries the same course. Left returns to difficulty selection. |
| Beach results | Reaching shore finishes the run. Show the frozen elapsed time and trash count as two separate results. Space replays the same course. Left returns to difficulty selection. |

Escape or closing the window quits. A single press of Space performs one action. Ignore keyboard auto-repeat for actions and menu selection, preserve a quick press until the next simulation tick, and clear held keys when the window loses focus. All gameplay and menu actions use the four arrows and Space.

### Swimming, diving, and the clock

- Advance the simulation at **60 fixed ticks per second**, independent of the draw rate. The player starts in the water near the boat. Movement requires input, stays within the course, and has approximately equal speed along cardinal and diagonal directions. Opposing directions cancel on their shared axis. Aim for about 90 logical pixels per second for straight swimming.
- A dive lasts **1.5 seconds (90 ticks)** at normal swim speed. Show when the player is underwater and how much dive time remains. Subsequent presses during a dive leave the active countdown alone. The swimmer resurfaces automatically and can dive again on a later press. Surface collision and pickup rules apply on the tick the swimmer resurfaces.
- Start the clock at zero for each run. Advance it during play, including while stationary, diving, or stunned by a turtle. Freeze the final value at failure or success. Reset position, clock, dive state, stun state, warnings, collected items, and moving hazards when starting or retrying a run.

### Hazards and pickups

| Encounter | Required behavior |
| --- | --- |
| Rock | A recognizable stationary obstacle. Contact ends the run at either depth. Leave room to steer around it. |
| Motorboat | Crosses the course quickly at marked lanes on repeatable schedules. Mark the lanes visibly, for example with paired orange buoys. Surface contact ends the run. An underwater swimmer can pass through the same crossing. |
| Shark | Patrols, begins a time-limited pursuit when the swimmer enters its detection range, and visibly signals pursuit. Afterward, return toward patrol and recover before being able to pursue again. Contact ends the run at either depth. More than one shark can pursue at once on Medium and Difficult. |
| Sea turtle | Swims slowly. A new bump, at either depth, briefly stuns the swimmer and the struck turtle for **0.5 seconds (30 ticks)**. Shake both sprites and show **“Hey - I'm swimmin' here!”** for **2.5 seconds**. Keep the clock and other hazards moving. Sustained contact causes a single bump, with another bump possible after separation. The turtle itself causes no failure. |
| Trash | Scatter visibly distinct **beer cans, plastic bottles, and disposable vapes**. Surface contact collects a piece once, removes it from the water, and adds one to the count. Submerged contact leaves it in place. Collecting trash leaves speed and the clock alone. The tradeoff comes from detouring to reach it. Use the word **trash** in the UI. |

### Course generation and difficulty

- Use a local seeded random generator for course placements and moving hazards. A given 32-bit seed and difficulty reproduce the course. The same per-tick inputs reproduce the run. Without a seed argument, choose a seed at launch. `--seed` accepts unsigned decimal values from `0` through `4294967295` and reports malformed or out-of-range arguments with a nonzero exit. Retry always keeps the current seed and difficulty.
- Provide beatable routes on all difficulties. Course lengths should correspond to the times below at normal swim speed. Steering, detours, and stops can add time. Avoid spawns inside hazards, blocked passages, and crossings that require a dive longer than the allowed duration. Place trash where reaching it can change the route.

| Difficulty | Approximate straight-swim time | Hazard progression |
| --- | --- | --- |
| Easy | 60 seconds | Sparse hazards with room to learn movement and diving. Use about 64 logical pixels for shark detection and 1.4 seconds for pursuit. |
| Medium | 90 seconds | More rocks and crossings. Use faster or more frequent boats and place sharks so a pair can approach together. Use about 88 pixels for detection and 1.6 seconds for pursuit. |
| Difficult | 120 seconds | The densest layout, with middle-lane rocks that require steering, more and faster crossings, and repeated encounters with multiple sharks. Use about 112 pixels for detection and 1.8 seconds for pursuit. |

These are tuning targets. Choose the layout, seed algorithm, exact object counts, and shark recovery time. About two seconds of recovery after a pursuit is a reasonable starting point.

### Presentation and sound

- Render a **320 × 240 logical image** with integer scaling in a resizable native window, starting around 3× size. Use readable arcade typography, blue and turquoise water with animated waves, a sandy tropical beach, and distinct pixel sprites for the swimmer, boat, hazards, and each pickup. Animate the swimmer in the direction of travel and make the underwater pose easy to recognize. Show a visible alert when a shark starts pursuit.
- Keep the gameplay clock small and in the **lower right**. Its `TIME` label and value must fit without overlap, including after one minute. Show the trash count and a draining dive indicator. Use separate `TIME` and `TRASH` fields on the beach results screen.
- Play an original looping retro arcade tune during the swim. Use short, nonverbal sound effects for collecting each kind of trash, including the vape, and for the start of shark pursuit, a turtle bump, and a fatal collision. Choose the sounds. Keep them audible over the music.
- Stop the music when the run ends. Give the failure sound priority over any earlier cue. Play each cue once per event and let later pickups or encounters play it again. Keep the game playable if audio initialization fails.
- The quality of the graphics and sound is very important. This game has a retro feel, and the screen is not high resolution. However,
  even with this limited resolution, many retro games have beautiful graphics. This is a key requirement, so before finishing, inspect rendered frames of the title, difficulty menu, gameplay, HUD, and the beach results. Fix overlapping or low-contrast text, and ensure 
  that the display is of high quality.

### Testing and playtest handoff

- Include deterministic C tests that advance the production simulation directly. Cover movement and bounds, diving and resurfacing, all four hazards, surface and submerged trash contact, the clock, separate results, retries, and seeded course generation across difficulties. Use small controlled courses where they make the checks faster and clearer.
- Build the game and run CTest. Where a desktop is available, launch the normal executable and test it using the keyboard. Report the commands you ran, what you observed, and any checks you could not perform.
- In the README, include a short playtest guide with a seed and practical directions for a complete Easy run, from the title screen to the beach results and replay. Point out nearby encounters that let a reviewer try diving past a boat, hearing pickup and hazard cues, seeing the turtle warning, and retrying after a failure. Explain how to try Medium and Difficult.
