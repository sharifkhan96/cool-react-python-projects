# Tic-Tac-Toe — React Exercise 2

An interactive Tic-Tac-Toe game built with React as a learning exercise based on the official [React tutorial](https://react.dev/learn/tutorial-tic-tac-toe), extended with several additional features.

---

## Features

- Two-player Tic-Tac-Toe (X and O)
- Full move history with time-travel (jump to any past move)
- Move list shows `(row, col)` location for each move
- Current move shown as text instead of a button
- Ascending / descending sort toggle for the move list
- Winning squares highlighted in yellow
- Draw detection with "Draw!" message

---

## Tech Stack

| Tool | Version | Why |
|---|---|---|
| React | 18 | UI library — component model and `useState` hook drive all game state |
| Create React App | 5 | Zero-config build toolchain (Webpack + Babel + ESLint under the hood) |
| CSS (plain) | — | Simple class-based styling; no library needed at this scale |

---

## Project Structure

```
src/
├── App.js        # All game logic and components
├── App.css       # App-level styles
└── index.css     # Global styles and square/board layout
```

### Components

**`Square`** — a single button cell. Accepts `value`, `onSquareClick`, and `highlight` (turns the cell yellow when part of a winning line).

**`Board`** — renders the 3×3 grid using two nested `for` loops (row × col) instead of hardcoded squares. Receives the board state, whose turn it is, the winning line, and a callback from the parent. Owns the click handler and computes the status message (next player / winner / draw).

**`Game`** (default export) — top-level component. Owns all state:
- `history` — array of board snapshots, one per move
- `currentMove` — index into history (enables time-travel)
- `isAscending` — controls sort order of the move list

### Key functions

**`calculateWinningLine(squares)`** — checks all 8 winning lines and returns the three square indices `[a, b, c]` if there is a winner, or `null` otherwise. Returning the indices (not just the winner character) lets the Board highlight exactly those squares.

**`getMoveLocation(prevSquares, currSquares)`** — diffs two consecutive board snapshots to find which index changed, then converts it to `[row, col]` for display in the move list.

---

## Why `useState` instead of a class component?

React hooks (`useState`) let you add state to a function component without the boilerplate of a class. Each piece of state is declared independently, making it easy to reason about what each variable does.

## Why lift state up to `Game`?

`Board` only needs to *display* the current squares and fire a callback when clicked. All history and move tracking lives in `Game`. This separation means `Board` is a pure view — given the same props it always renders the same output — which makes time-travel straightforward: `Game` just points `currentMove` at a different index in `history`.

---

## Getting Started

### Prerequisites

- Node.js 16+
- npm

### Install & run

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The page hot-reloads on save.

### Build for production

```bash
npm run build
```

Outputs an optimised, minified bundle to the `build/` folder ready to deploy.

### Run tests

```bash
npm test
```

Launches the test runner in interactive watch mode.
