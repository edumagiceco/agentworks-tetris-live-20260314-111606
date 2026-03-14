# AgentWorks Tetris Live Validation

This repository validates the live-agent implementation path of AgentWorks.

## Tetris Game

A simple browser-based Tetris game implemented as a single static HTML file.

### How to Run

1. Open `index.html` in any modern web browser.
   - Double-click the file, or
   - Run a local server: `python3 -m http.server 8000` then visit `http://localhost:8000`
2. Press any key to start the game.

### Controls

| Key | Action |
|-----|--------|
| Arrow Left / Right | Move block |
| Arrow Down | Soft drop |
| Arrow Up | Rotate |
| Space | Hard drop |
| P | Pause / Resume |

### Features

- 7 standard Tetromino pieces with ghost preview
- Line clearing with scoring (100 / 300 / 500 / 800 per 1-4 lines)
- Level progression every 10 lines (increases speed)
- Next piece preview
- Game over detection and restart
