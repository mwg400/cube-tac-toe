# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file browser game: 3x3 Rubik's Cube combined with Tic-Tac-Toe, built with Three.js. Players place X/O marks on white stickers, then perform one cube face turn per turn; a player wins with three marks in a row on any single face. The entire app — markup, CSS, and JS — lives in `index.html`.

## Running & testing

- **Run:** open `index.html` directly in a browser. Three.js is loaded from a CDN via an ES-module `importmap` (`three@0.160.0`), so an internet connection is required on first load. There is no build step, bundler, or package manager.
- **Tests:** there is no external test runner (no Node available in this environment). Instead, `runSelfTest()` is an in-page harness wired to the **Run self-test** button. It drives the *real* game functions and prints a PASS/FAIL report into the `#report` panel. After changing cube mechanics or win logic, click that button and confirm all checks stay green. The harness fast-forwards the genuine animated turn by rewinding `activeTurn.start` (see `forceCompleteTurn`) rather than reimplementing the math, so a green result reflects the production code path.

## Architecture & invariants

The whole game is one module `<script>` at the bottom of `index.html`. Key concepts that span the code:

- **Scene graph & the local-space invariant.** `cubeGroup` holds 27 cubie `THREE.Group`s; each cubie holds a black body box plus its outward sticker meshes (`PlaneGeometry` with a per-sticker `CanvasTexture`). **Dragging rotates `cubeGroup` itself (the view); it must never touch game state.** All game logic — which face a sticker is on, win detection, layer selection — is computed in *cubeGroup-local* coordinates (a cubie's `.position` and `.quaternion` are relative to `cubeGroup`), so the camera/view orientation is irrelevant to gameplay. Preserve this separation: never derive game facts from world-space.

- **Marks live on sticker objects.** A mark is stored in `sticker.userData.mark` (`'X'`/`'O'`/`null`) and rendered by `drawSticker()` repainting that sticker's canvas. Because stickers are children of cubies, marks automatically follow the cube through face turns — no separate bookkeeping.

- **Layer turns (`onMove` → `updateTurn` → `finalizeTurn`).** A turn reparents the 9 affected cubies under a temporary `pivot` group (`pivot.attach`), animates a rotation about the cube-local axis, then `finalizeTurn` bakes the transform back onto each cubie (`cubeGroup.attach`) and **snaps positions to integer grid coordinates**. The snap is what prevents float drift across many turns; cubie quaternions stay axis-aligned because they only ever accumulate exact 90° turns.

- **Win detection (`checkWin`).** For each sticker it computes the current outward normal as `localNormal.applyQuaternion(cubie.quaternion)`, rounds it to pick one of the 6 faces, and uses the rounded cubie position for the 3x3 grid cell. It then tests 8 lines per face. It is checked **only in `finalizeTurn` (after a turn completes), never on mark placement** — this rule is intentional; do not move the check.

- **Turn-state machine (`phase`).** `'place'` → click an empty sticker to place a mark → `'move'` → move buttons enable → `'animating'` during the turn → back to `'place'` (player switches) or `'over'`. `updateUI()` is the single source of truth for the status text and move-button `disabled` state; call it after any phase change. Move buttons are intentionally enabled only during `'move'`.

- **Sign/rotation convention.** A clockwise face turn (viewed from outside) is `-90°` about the outward normal. `base = -Math.sign(layer) * π/2`; prime negates it. The hover-preview arrow (`showPreview`) and the actual turn derive direction from this same rule, so they always agree — keep them consistent if you change it. (Whether each button's CW/CCW *label* matches strict Rubik's notation is cosmetic and untested.)

- **Win/draw UI.** `endGame()` highlights the winning stickers gold and calls `showModal()` (the `#overlay`/`#modal` pop-up). `restart()` restores every cubie to its stored `userData.home` transform, clears marks, hides the modal, and resets to Player X.
