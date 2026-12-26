# Temple Shift — Game QA Case Study

**Project type:** Manual game testing portfolio case study  
**Game:** [Temple Shift on itch.io](https://qitarogames.itch.io/temple-shift)  
**Engine:** Unity  
**Project source version:** Unity 2022.3.2f1 (from the supplied Unity project)  
**Test status:** Not started — no test results or defects are claimed yet.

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

## Repository structure

- `test-plan/` — objective, scope, approach and test environment.
- `test-cases/` — proposed manual test cases.
- `test-execution/` — blank execution log to complete during testing.
- `bug-reports/` — defect-report template.
- `evidence/` — screenshots and short recordings captured during actual testing.
- `project-notes/` — implementation notes inferred from the supplied Unity project files; these are not test results.

## Important distinction

The implementation notes help identify features worth testing, but **the running game is the source of truth for test results**. A feature found in code is not automatically considered working. The public itch.io build may also differ from the supplied source project, so record the actual build/environment used.

## How to play

Open the [Temple Shift itch.io page](https://qitarogames.itch.io/temple-shift) and launch the game. Record the browser, operating system, resolution and date before testing.
