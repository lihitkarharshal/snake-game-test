# GEMINI.md

This file provides foundational context and instructions for interacting with the Snake Game project.

## Project Overview

A simple, classic Snake game implementation using Python's built-in `turtle` graphics library. The project is designed for simplicity and ease of use, requiring no external dependencies beyond a standard Python installation.

- **Primary Language:** Python 3
- **Graphics Library:** `turtle` (Standard Library)
- **Architecture:** Single-file procedural script with a main game loop.

## Building and Running

Since this is a standard Python script without external dependencies, no build step is required.

- **Running the game:**
  ```powershell
  python snake_game.py
  ```
- **Testing:** 
  Currently, there are no automated tests. Manual verification is used to ensure movement, collision detection, and scoring function correctly.

## Development Conventions

### Coding Style
- **Procedural Logic:** The game is structured procedurally within a single file for maximum portability and simplicity.
- **Variable Naming:** Uses clear, descriptive names (e.g., `head`, `food`, `segments`, `score`).
- **Standard Library Only:** Avoid adding external dependencies (like `pygame`) unless explicitly requested, to keep the project "zero-install".

### Game Mechanics
- **Grid System:** The game operates on an 800x600 pixel window.
- **Movement:** The snake moves in increments of 20 pixels.
- **Collision Detection:**
  - **Borders:** ±390 pixels on the X-axis and ±290 pixels on the Y-axis.
  - **Food/Self:** Uses `turtle.distance()` with a threshold of 20 pixels.
- **Timing:** Controlled via `time.sleep(delay)`, where `delay` starts at 0.1s and decreases slightly as the snake grows.

### Keyboard Bindings
- **Movement:** W/A/S/D or Arrow Keys.

## Future Roadmap (TODOs)
- [ ] Add automated unit tests for core logic (e.g., collision math).
- [ ] Implement a "Game Over" screen instead of an immediate reset.
- [ ] Add sound effects using a platform-independent library if requested.
