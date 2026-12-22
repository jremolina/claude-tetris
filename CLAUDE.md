# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Vanilla JavaScript Tetris on HTML5 Canvas: no dependencies, `package.json`, build step, linter or test suite. Changes are verified by playing the game in a browser.

```powershell
start index.html                 # open directly
python -m http.server 8000       # or serve, then visit http://localhost:8000
npx serve .
```

## Architecture

All game logic is in `game.js`, loaded as a classic script at the end of `index.html`. It grabs DOM elements by id at load time and calls `init()` immediately.

- **State** is a set of module-level `let` globals (`board`, `current`, `next`, `score`, `paused`, `gameOver`, ...). `init()` resets all of them and is also the restart button handler, so new state must be reset there.
- **Cell encoding:** a number from 1 to 7 is at once the piece type, the index into `PIECES` and `COLORS`, and the value stored in `board` and in shape matrices; `0` is empty. Adding a piece or color means keeping these aligned (`randomPiece()` also hardcodes 7).
- **Collision:** `collide(shape, x, y)` is the single validity check for movement, rotation with wall kicks, gravity, ghost piece and game over.
- **Piece lifecycle:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`, and `spawn()` calls `endGame()` if the new piece collides. It is reached from both the `requestAnimationFrame` loop (gravity) and the keydown handler (soft/hard drop), so changes there must work from either caller.
- **Stopping the loop:** `cancelAnimationFrame(animId)` does not stop a `loop()` call that is already running. When `endGame()` is reached through gravity, `loop()` goes on to request another frame, so anything that ends or suspends the game from inside the loop must also make `loop()` return early.
- **Rendering:** `draw()` repaints the whole board every frame; `drawNext()` runs only on spawn. The HUD is DOM text updated through `updateHUD()`. Pause and game over share the one `#overlay` element, including its restart button.

## Conventions

- User-facing text and the README are in Spanish (the side panel labels SCORE/LINES/LEVEL/NEXT/CONTROLS are in English).
- The `#board` canvas size in `index.html` is hardcoded and must equal `COLS × BLOCK` by `ROWS × BLOCK`. The preview canvas assumes a 4×4 grid of 30px cells (`NB` in `drawNext()`).
- `README.md` documents controls, scoring, the speed formula and tunable constants; update it when changing any of them.
