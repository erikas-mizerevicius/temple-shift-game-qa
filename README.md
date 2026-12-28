# Temple Shift — Game QA Case Study

**Project type:** Manual game testing portfolio case study  
**Game:** [Temple Shift on itch.io](https://qitarogames.itch.io/temple-shift)  
**Engine:** Unity  
**Project source version:** Unity 2022.3.2f1 (from the supplied Unity project)  
**Test status:** In progress — 7 of 18 test cases executed (7 passed, 0 failed, 11 not run).

## Overview

Temple Shift is an early 2D Unity game prototype published on itch.io. The supplied Unity project contains a start menu and six level scenes. The gameplay includes player movement, collectible objects (named **Totems** in the project scripts and described as batteries on the public game page), a creature, changing Normal/Nightmare states, and level progression.

This repository documents a manual QA exercise against the publicly playable build. It is separate from the Unity source project.

## Creator contribution and tools

- The creator reports producing the game's visual elements and combining self-created and sourced assets.
- C# code was generated with AI assistance. This portfolio does not claim that the code was independently written from scratch.
- The Unity project also contains third-party assets and TextMesh Pro example content. Their ownership/licensing must be checked before redistributing any of those files.

## What this case study demonstrates

- Planning manual gameplay tests.
- Testing controls, collectibles, state changes, enemy behaviour and progression.
- Recording actual results and evidence.
- Writing clear, reproducible defect reports.


**Test status:** In progress — 6 of 18 test cases executed (6 passed, 0 failed, 12 not run).

## Repository structure

- `test-plan/` — objective, scope, approach and test environment.
- `test-cases/` — manual test cases with recorded actual results and statuses.
- `test-execution/` — test environment, execution summary and executed test list.
- `bug-reports/` — defect-report template.
- `evidence/` — screenshots and short recordings captured during actual testing.
- `project-notes/` — implementation notes inferred from the supplied Unity project files.


## Important distinction

The implementation notes help identify features worth testing, but **the running game is the source of truth for test results**. A feature found in code is not automatically considered working. The public itch.io build may also differ from the supplied source project, so record the actual build/environment used.

## How to play

Open the [Temple Shift itch.io page](https://qitarogames.itch.io/temple-shift) and launch the game. Record the browser, operating system, resolution and date before testing.

