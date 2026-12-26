# Implementation Overview — Source Inspection Notes

These notes were prepared by inspecting the Unity project ZIP supplied by the creator. They describe what the source files appear to implement. They are **not runtime test results**, and they do not prove that the public itch.io build behaves exactly the same way.

## Project structure observed

- Unity editor version recorded in `ProjectSettings/ProjectVersion.txt`: 2022.3.2f1.
- Build settings list a StartMenu scene and six level scenes (`Level-1` to `Level-6`).
- Main gameplay scripts are in `Assets/Scripts/`: `PlayerMovement`, `TempleManager`, `MonsterAI`, `TotemItem`, `MainMenu` and `AudioManager`.

## Mechanics suggested by the source code

- The player uses the Horizontal and Vertical input axes, which normally map to WASD / arrow keys in Unity's default input configuration. Confirm the published controls in the running build.
- Collectibles are named `Totem` in code. The required number is derived from the current level index, and the manager spawns collectibles at randomly selected configured spawn points.
- Collecting the required number triggers the win state. On levels before the final build scene, Space advances to the next scene. The last level uses R to return to the first scene. Confirm actual in-game instructions.
- Touching an object tagged `Enemy` triggers the lose state. R restarts the current level.
- The TempleManager starts its Normal/Nightmare loop only when the active scene build index is greater than 1 (the source build settings place Level-1 at index 1). The loop waits a random 8–15 seconds between state changes.
- In Nightmare state, PlayerMovement reverses the horizontal and vertical input values.
- During Nightmare state, the manager hides tagged Totem objects, changes the visual tint and spawns the monster. During Normal state, it destroys the active monster and reactivates Totem objects.
- The MonsterAI source starts its lunge/charge attack only from level index 4 onwards, when within its configured trigger distance.
- Directional guidance UI is enabled by the manager only for build indices 1 and 2.
- The source includes audio transitions and sound effects for menu, normal/nightmare states, pickups, enemy spawn, death and level completion.

## Good QA targets

1. Check whether randomly spawned collectibles can ever be unreachable or overlap awkwardly with level geometry.
2. Check whether the player movement is reversed only during Nightmare state and returns to normal afterwards.
3. Check whether collectibles correctly disappear and reappear across state transitions.
4. Check whether levels 1–2 and levels 3–6 differ as expected in creature and guidance behaviour.
5. Check whether lunge behaviour appears only on later levels and whether it is readable/fair to the player.
6. Check win, lose, next-level and restart paths.

## Caveats

- No game was executed as part of this source inspection.
- The browser build on itch.io may not be identical to the supplied source ZIP.
- The code uses names such as Totem while the public-facing description uses batteries. Confirm which terminology appears in the actual game UI before finalising the portfolio text.
