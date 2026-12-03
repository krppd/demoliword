# Demoliword — Concept and Feature Brief

## One-line concept
A daily physics puzzle in the spirit of Wordle: instead of guessing a word,
you demolish a structure. Pick the 5 key blocks (A–H) that hold the structure
up to make it collapse. Six? No — 3 attempts. The simulation runs live;
the game paints green/yellow/gray per turn and per block, Wordle-style.

## Stack
- Rust 1.99 (edition 2021), macroquad 0.4.16 (render/UI/input/window),
  rapier2d 0.36.1 (physics).
- Native desktop + WebAssembly (`wasm32-unknown-unknown`), deployed to
  GitHub Pages via `.github/workflows/static.yml`.
- 20 headless tests (physics + logic, no window).

## Core mechanics
- A level is a set of blocks (A–H), each an AABB with position, half-extents,
  mass, friction, restitution.
- The player chooses 5 blocks; each is detonated in sequence with
  a settle phase between detonations.
- Feedback per block is structural role, not positional match:
  - Green: the block supports another block (load-bearing / structural key).
  - Yellow: the block rests on others without supporting any (top / perimeter).
  - Gray: loose on the ground (decoy / not engaged).
- Win condition: the structure physically collapses AND the chosen blocks are
  the correct key blocks.
- Lose: picking decoy/wrong blocks exhausts attempts (3 max).
- Daily puzzle: deterministic seed from the date; generates a fresh structure
  validated by simulation (must collapse when the key blocks are detonated).
- Practice levels: 6 hand-authored archetypes (bridge, tower, pyramid, arch,
  crane, staircase).

## Structure generation
- 11 archetypes in the generator (chain, pyramid, bridge, arch, crane,
  staircase, dome, cantilever, zigzag, double column, L-scaffold), with
  seed-driven dimensions and positions.
- Blocks render construction detail based on shape: beams (top/bottom chords),
  slabs, brick courses with windows, cracks.
- Daily structures must collapse when the key blocks are detonated.

## Web (index.html)
- Responsive: canvas fills available width (no max-width).
- i18n: ES/EN toggle for buttons and toasts.
- Sound queue drained in JS (Web Audio).
- Seed injected into WASM after load (daily puzzle real on web).
- HUD (puzzle #, level x/6, height in meters) left-aligned, white, below logo.
- Game logo shown only in fullscreen (F11).

## HUD / UI
- Top-left: "DEMOLIWORD" logo (fullscreen only), structure name, HUD lines.
- Per-turn feedback grid (Wordle-style).
- Toast messages, shake on invalid input.
- Keyboard: R resets practice level (not daily), level switching preserves
  per-level progress.

## State
- Per-level attempt state; switching levels keeps progress.
- Daily result and attempt history persisted in localStorage (`demoliword_daily_v1`).
- Daily completion can be shared as a Wordle-style emoji grid.

## Already shipped (current main)
- i32 seed (JS BigInt fix), per-level state, daily lock, attempt limit (3),
  i18n, sound queue, atomics, no comments in source.
- Physics-as-authority redesign, support-graph feedback, generated daily
  puzzles, 11 archetypes, block detail rendering, legend.
- Daily persistence in localStorage, share button, replay of the correct solution.
- Tap/click block selection in scene, basic PWA manifest/service worker, mobile viewport/a11y polish.
- 20/20 tests, clean build native + wasm.

## Candidate features / open questions for other AIs
1. Persistence: streak, best score, stats history (daily result persistence already shipped).
2. Accessibility: deeper keyboard-only flow audit, screen-reader labels, richer reduced-motion support.
3. Difficulty tuning: MAX_ATTEMPTS (currently 3), structure variety, seed validation thresholds.
4. New archetypes / 3D-ish depth, materials with different friction/mass.
5. Hints system (reveal one block's role) with penalty.
6. Leaderboard / daily seed sharing across players.
7. Mobile touch: gesture polish beyond tap-to-select; swipe affordances.
8. Visual polish: more particles/debris/camera shake/sound design iteration.
9. Analytics: solve-rate telemetry (anonymous) to tune difficulty.
10. PWA: richer offline strategy, update UX, install prompts.
11. Localization beyond ES/EN.

## Constraints / conventions
- No comments in source code (project convention).
- No commits/push without explicit user OK.
- Documentation in English for seriousness.
- Tests must stay green; build must stay warning-free.