# AGENTS.md

Single-file Python Snake game using `turtle` (stdlib). Zero external dependencies.

## Run

```bash
python snake_game.py
```

## Constraints

- **No external deps** — stdlib only (`turtle`, `time`, `random`).
- **No tests** exist. Do not add test infra unless asked.
- **No build/lint/typecheck** tooling. Skip any CI or formatting setup.

## Code Facts

- Window: 800x600, border collision at ±390x / ±290y
- Grid step: 20px, `turtle.distance()` threshold: 20px
- Timing: `time.sleep(delay)`, delay starts 0.1s, decrements 0.001 per food
- Keyboard: W/A/S/D or Arrow keys bound via `wn.onkeypress`
- Score display: `turtle.write()` at (0, 260), font Courier 24

## Style

- Procedural single file. Keep it that way.
- Descriptive variable names (`head`, `food`, `segments`, `score`).
