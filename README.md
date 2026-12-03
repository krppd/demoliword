# Demoliword

Daily demolition puzzle: collapse the structure by picking the 5 load-bearing charges (physical Wordle).

## Mechanics

- Each structure consists of **5 load-bearing blocks** in the core and **3 loose decoy blocks** on the ground.
- Pick 5 blocks (A–H) to detonate. You have **3 attempts**.
- Wordle-style feedback per block:
  - 🟩 **Green**: Holds up another block (load-bearing key).
  - 🟨 **Yellow**: Rests on top without supporting other blocks (perimeter/top).
  - ⬜ **Gray**: Loose decoy on the ground (unrelated to the structure).
- **Victory**: The structure physically collapses (peak height < 0.55 m) and no gray decoy blocks were used.
- **Daily Puzzle**: Procedurally generated from the date's seed and pre-validated via live headless physics simulation. Progress is saved locally for the day.
- **Practice Modes**: 6 hand-crafted architectural structures with cyclic level switching.
- **Share**: After finishing the daily, share a Wordle-style emoji result grid.
- **Replay**: Watch the correct demolition from the result screen.

## Stack

- **Language**: Rust (edition 2021)
- **Render & UI**: [`macroquad`](https://github.com/not-fl3/macroquad) 0.4
- **Physics**: [`rapier2d`](https://github.com/dimforge/rapier) 0.36
- **Web**: WebAssembly (`wasm32-unknown-unknown`), Web Audio API, responsive full-bleed canvas.

## Controls

| Key / Action | Description |
|---|---|
| `A`–`H` / Click / Tap | Add block to selection (including directly on scene blocks) |
| `Backspace` / BORRAR | Delete last selected block |
| `Enter` / DETONAR | Trigger detonation sequence (requires 5 blocks) |
| `R` | Restart level (practice mode only) |
| `←` / `→` or `1`–`6` | Switch practice structure |
| `F11` | Toggle fullscreen |
| Result screen: VER SOLUCIÓN | Replay the correct demolition |

## Building and Running

### Native Desktop

```bash
# Run game locally
cargo run --release

# Run headless tests (physics + logic)
cargo test
```

### WebAssembly (WASM)

```bash
# Install target
rustup target add wasm32-unknown-unknown

# Build release wasm
cargo build --release --target wasm32-unknown-unknown
cp target/wasm32-unknown-unknown/release/demoliword.wasm .

# Serve locally
python3 -m http.server 8000
```

## License

MIT
