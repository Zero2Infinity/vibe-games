# vibe-games — Project Context

## About This Project
A collection of lightweight, single-page games for my kids. No frameworks, no build tools — just plain HTML, CSS, and JavaScript in one file per game.

## Core Philosophy
- **One page, one game** — each `.html` file is fully self-contained
- **Lightweight** — minimal dependencies, fast to load, works offline
- **Kid-friendly** — big touch targets, bright colors, simple interactions, fun rewards
- **Educational sprinkles** — each game includes fun facts or learning moments

## Existing Games
| Game | File | Status |
|------|------|--------|
| 🦜 Parrot Puzzle | `parrot-puzzle.html` | Done |
| 🧠 Memory Match | `memory-match.html` | To build |

## Conventions
- **All code in a single `.html` file**: HTML + `<style>` + `<script>`
- **No external JS/CSS libs** (no React, Vue, Tailwind, etc.)
- **Unsplash for images** with canvas-drawn fallback palettes
- **CSS reset** at the top of every game
- **Touch + mouse** support for all interactions
- **Responsive** down to 320px wide
- **URL query params** for deep-linking (`?id=xxx`)
- **Confetti** on completion
- **Game state** managed in a single `state` object

## Design Patterns (follow these)
```
const state = { /* all game state here */ };
const $ = (sel, ctx) => (ctx || document).querySelector(sel);

function buildGame() { calculateSizes(); createBoard(); createPieces(); }
```

## What To Build Next
**Memory Match** (`memory-match.html`):
- Categories: animals, vegetables, sports
- Board: 2×2 to 10×10 (pairs of cards)
- Flip two cards → if same category item → match
- Same kid-friendly style as Parrot Puzzle
- Score tracking, timer, confetti on win
