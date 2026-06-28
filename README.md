# Sokoban

A classic Sokoban puzzle game for the terminal. Push boxes onto goal tiles to clear each level.

![Screenshot](preview.png)

## Features

- 10 classic Microban puzzle levels, from beginner to challenging
- Colored ANSI terminal graphics: walls, boxes, goals, and player
- Undo (`u`) — step back through your moves
- Restart (`r`) — reset the current level
- Level progression (`n`) — advance to the next level
- Move counter per level

## Installation

```bash
gcc -O2 -Wall -Wextra -o sokoban sokoban.c
```

## Usage

```
./sokoban
```

**Controls:**

| Key | Action |
|-----|--------|
| Arrow keys | Move player |
| `u` | Undo last move |
| `r` | Restart level |
| `n` | Next level |
| `q` | Quit |

## Rules

- Push all boxes (blue) onto goal tiles (yellow) to complete a level
- A box on a goal turns green
- You can only push one box at a time
- Boxes cannot be pulled
- A box pushed into a corner or against a wall may be stuck

## Levels

The game includes 10 levels from the Microban puzzle set, ranging from simple introductory puzzles to more complex arrangements requiring careful planning.

## License

MIT
