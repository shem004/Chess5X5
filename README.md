# MiniChess AI ♟️ — Minimax + Alpha-Beta Pruning

A game-playing **AI agent** for MiniChess, a 6×5 chess variant, written in C++.
Built for NTHU *Introduction to Programming II* (Mini Project 3).

The AI looks ahead several moves using **adversarial search**: it simulates its own moves and the opponent's best replies, scores the resulting positions with a hand-tuned **heuristic evaluation function**, and plays the move that leads to the best guaranteed outcome.

## How the AI works

### 1. Game-tree search: Minimax with Alpha-Beta pruning
`src/policy/MiMaxAB.cpp`

- The AI (the *maximizer*) assumes the opponent (the *minimizer*) always plays its best move.
- The search runs **5 plies deep** from every legal root move.
- **Alpha-beta pruning** cuts off branches that cannot change the final decision. This lets it search much deeper in the same time than plain minimax.
- Terminal positions get a ±400 bonus. That pushes the AI toward wins and makes it avoid lines where the opponent can capture its king (the "path of death").

### 2. Heuristic evaluation function
`src/state/state.cpp` → `State::evaluate()`

When the search hits its depth limit, the AI scores the board with:

- **Material:** weighted piece values (pawn 2 · rook 4 · knight 8 · bishop 16 · queen 32 · king 64). The score is the AI's material minus the opponent's.
- **Positional bonuses:** extra points for controlling the center squares, with knights and bishops weighted most. The queen also gets a bonus for a strong central post.
- The weights are mirrored for white and black, so the AI plays both sides correctly.

### 3. Anytime move output
`src/player/submition.cpp`

The player writes its current best move to the `action` file every time it improves, so a good move is always ready if the judge's time limit cuts the search short.

## Project structure

```
src/
├── main.cpp            # Game judge: runs two player executables against each other
├── config.hpp          # Board size, timeout, max steps
├── state/              # Board representation, move generation, evaluation function
├── policy/
│   ├── MiMaxAB.*       # Minimax + alpha-beta search (the AI)
│   ├── submition.cpp   # Final submitted policy
│   └── random.*        # Random-move baseline policy
└── player/             # Player executables that wrap each policy
baselines/              # Pre-built opponent AIs (linux / mac-arm / win) for benchmarking
unittest/               # State / move-generation tests
```

## Build & run

Requires `g++` with C++20 support.

```bash
make                                   # builds build/main and build/player_*

# Pit the AI against the random player
./build/main ./build/player_submition ./build/player_random

# Or against a provided baseline (pick your platform)
./build/main ./build/player_submition ./baselines/mac-arm/baseline2
```

The match is printed to the terminal and saved to `gamelog.txt`.

## Tech
C++20 · Makefile · adversarial search · heuristic evaluation
