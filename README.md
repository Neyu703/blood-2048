# blood-2048

> **This repository has moved to [Neyu703/2048](https://github.com/Neyu703/2048/tree/develop/blood),** together with
> the other two versions and the whole history. Play at https://neyu703.github.io/2048/blood/.
> The issues stay here to read.

2048 written in [Blood](https://github.com/anomalyco/blood), compiled to WebAssembly.

Swipe, or use the arrow keys or WASD. `R` starts a new game, `U` undoes the last move, `P` lets the
solver play, `B` opens the dialog for size and seed.

- **Boards from 3 × 3 to 1000 × 1000.** From about 20 × 20 on a phone the tiles are plain colours,
  painted by Blood straight into the pixels of an image.
- **Seeds.** The same seed, size and moves give the same game on every device.
- **Auto** lets an expectimax solver play one move per frame. On large boards the tiles finish
  their slide while the solver plays on. Undo returns to where it took over.
- **Figures.** Tap the title or press `F` for frame rate, drawing time and the speed of rules and
  solver. While they are shown the game draws continuously, which costs battery.

On an iPhone, "Add to Home Screen" in Safari opens it full screen like an app. It works offline,
checks for a new version whenever it comes back to the front and reloads itself between moves; the
board and best scores stay. The dialog shows the id of the running build.
Add `?log` to the address to get a button that shares a short diagnostics report (or copies it).
The board and your best scores stay in your browser.

## What is where

| Path | Content |
|---|---|
| `src/` | Rules, solver, save format, layout, interface and Wasm exports, all in Blood |
| `scripts/build.blood` | Builds the site into `dist/` |
| `web/` | The page and a small script for what Blood's browser host lacks (arrow keys, storage, clock, service worker) |

The browser host itself comes unmodified from Blood's `ui.web` package at build time.

## Compare with Rust and React

The same game exists in [Rust](https://github.com/Neyu703/rust-2048) and
[React](https://github.com/Neyu703/react-2048). The solver of all three plays the same moves; a run
ends with a fingerprint that has to match:

```sh
blood build blood2048.playout.main --release -o solve
./solve 4 42 300    # side, seed, moves
```

## Build and test

Needs Blood 0.0.26, Clang 16 or newer and `wasm-ld` (Linux x86-64).

```sh
blood pkg fetch
blood check && blood lint && blood test
blood run scripts/build.blood
python3 -m http.server -d dist
```

A push to `develop` deploys to GitHub Pages (set Pages > Source to "GitHub Actions").

## Credits

2048 was created by [Gabriele Cirulli](https://github.com/gabrielecirulli/2048).
Blood is by Anomaly; its browser host is used under the MIT licence, included in the built site as
`blood-licence.txt`.
