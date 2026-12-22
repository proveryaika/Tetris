# Tetris

A self-contained, browser-playable classic Tetris implementation. No build step, framework, or external dependencies required.

## Run locally

Open `index.html` in a modern browser, or serve the repository with any static web server.

## Controls

| Key | Action |
| --- | --- |
| ← / → | Move piece |
| ↑ or X | Rotate clockwise |
| Z | Rotate counter-clockwise |
| ↓ | Soft drop |
| Space | Hard drop |
| C | Hold / swap piece |
| P or Esc | Pause / resume |

Touch devices have on-screen controls and swipe gestures.

## Features

- Standard 10 × 20 playfield and all seven tetrominoes
- Seven-bag randomizer
- Rotation with wall-kick attempts
- Ghost piece, hold slot, and next-piece preview
- Line clearing, scoring, increasing levels and gravity speed
- Pause, restart, game-over state, and locally saved high score
- Responsive layout and optional synthesized sound

## Hosting

This is a static site. It can be deployed with GitHub Pages: in the repository settings, open **Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, then save.
