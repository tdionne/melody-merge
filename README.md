# 🎵 Melody Merge

A Tetris-inspired music puzzle game where you stack musical notes to create harmonious chords!

## How to Play

- **← →** Move note left/right
- **↓** Drop note faster
- **↑** Change wild card (? note)
- **Space/P/Esc** Pause

Stack notes to form 3-note chords horizontally (adjacent) or vertically. When you complete a valid chord, the row(s) clear!

## Valid Chords

- **C Major** (C-E-G) - 100 pts
- **D Minor** (D-F-A) - 100 pts
- **E Minor** (E-G-B) - 100 pts
- **F Major** (F-A-C) - 100 pts
- **G Major** (G-B-D) - 100 pts
- **A Minor** (A-C-E) - 100 pts
- **B Diminished** (B-D-F) - 100 pts
- **Sus2** (C-D-G) - 100 pts
- **Sus4** (C-F-G) - 100 pts

Vertical chords award **150 points** and clear multiple rows!

## Features

- 7-note major scale (C, D, E, F, G, A, B)
- Wild card notes (10% spawn rate) - cycle through any note you need
- Real-time chord validation
- Procedurally generated music from your gameplay
- Visual piano keyboard reference
- Chord guide cheat sheet

## Running the Game

Simply open `index.html` in any modern web browser!

Or run a local server:
```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`

## Technologies

- Pure HTML5/JavaScript
- Canvas API for rendering
- Web Audio API for sound generation
- No dependencies!
