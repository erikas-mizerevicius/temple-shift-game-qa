# Temple Shift — Test Plan

## 1. Objective

Perform a structured manual test of the publicly playable Temple Shift build. Check the main gameplay loop, controls, collectibles, state transitions, enemy behaviour, failure/retry and level progression. Record reproducible issues with evidence.

## 2. Game information

- Game: Temple Shift
- Public build: https://qitarogames.itch.io/temple-shift
- Engine: Unity
- Platform under test: Browser build on itch.io
- Supplied source project version: Unity 2022.3.2f1
- Source project scenes: StartMenu and Level-1 through Level-6 (plus an unused SampleScene entry in build settings)

## 3. Terminology

The public description refers to collectible batteries. The supplied source code names the collectible objects **Totems** and uses a totem counter. In this repository, use **collectible (battery/totem)** until the in-game wording is confirmed.

## 4. Features in scope

1. Game launch and start menu.
2. Player movement using WASD.
3. Collectible spawning, pickup and counter feedback.
4. Level completion and progression.
5. Normal and Nightmare state changes.
6. Inverted movement controls during Nightmare state.
7. Collectibles becoming unavailable during Nightmare and returning during Normal state.
8. Creature spawning and chasing.
9. Creature lunge behaviour on later levels.
10. Player defeat and restart behaviour.
11. Directional collectible guidance UI on early levels.
12. Audio feedback and music transitions where observable.

## 5. Out of scope

- Full source-code review or code-quality certification.
- Performance benchmarking across a large device/browser matrix.
- Multiplayer, online accounts or server-side features.
- Testing third-party assets independently.
- Reporting defects that have not been reproduced.

## 6. Test approach

- Manual functional testing.
- Exploratory gameplay testing.
- Positive and negative checks where the game permits them.
- State-transition and progression testing.
- Repeat a suspected issue before filing a defect where practical.


## 7. Test environment

| Item | Value |
|---|---|
| Test date | 2026-12-26 |
| Operating system | Windows 11 64-bit |
| Browser | Opera GX 142.0.6098.52 (Early Access) |
| Chromium version | 159.0.8154.59 |
| Display resolution | 3440 × 1440 |
| Browser/game window | Windowed, approximately 1920 × 1080 |
| Input device | Keyboard + Mouse |
| Public build | itch.io HTML5 build |
| Source project version | Unity 2022.3.2f1 |


## 8. Entry criteria

- The itch.io page is reachable.
- The game can be launched.
- Test environment details are recorded.

## 9. Exit criteria

- Each attempted test has a result: Pass, Fail, Blocked or Not Run.
- Failed tests include clear reproduction steps and evidence where possible.
- The execution summary counts only tests actually performed.
- Any difference between the public build and supplied source project is noted.

## 10. Result definitions

- **PASS:** observed behaviour matches the expected result.
- **FAIL:** observed behaviour differs from the expected result and the issue is reproducible.
- **BLOCKED:** the test could not be completed because of an external blocker.
- **NOT RUN:** the test has not yet been attempted.

## 11. Severity guidance

- **Critical:** game cannot launch or normal progression is impossible.
- **High:** a main mechanic is broken or a level cannot be completed.
- **Medium:** a feature behaves incorrectly but a workaround exists.
- **Low:** a minor visual, text, audio or usability issue.

Severity is an impact assessment; it is separate from Pass/Fail status.
