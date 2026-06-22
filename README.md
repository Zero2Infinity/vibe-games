# 🧩 Vibe Games — Fun puzzles & memory games for kids

A growing collection of lightweight, kid-friendly games built for my little ones. **No sign-ups, no ads, no internet required after page load** — just pure, colourful fun.

## 🎮 Games

| Game | Description |
|------|-------------|
| 🦜 **Parrot Puzzle** | Drag & drop jigsaw puzzles featuring 9 colourful parrot species. 2×2 up to 6×6 grids. Each bird includes a fun fact with text-to-speech! |
| 🧠 **Memory Match** | Flip cards and find matching pairs. 3 themes (Animals, Vegetables, Sports) with 2×2 up to 10×10 boards. |

More games coming soon: **Coloring Book**, **Maze Runner**, **Word Puzzle**.

## ✨ Why parents love these

- **No setup** — open the file, kids play. Works offline after first visit.
- **Big touch targets** — designed for little fingers on tablets and phones.
- **Educational fun** — each game sneaks in learning moments (parrot facts, memory skills, animal names).
- **No tracking** — zero analytics, zero cookies, zero data collection.
- **Confetti!** — every win gets a celebration 🎉

## 🚀 How to play (local setup)

These are plain HTML files — no server, no build tools, nothing to install.

### Option 1: Open directly (easiest)
Double-click any `.html` file (or open with your browser):

```
open parrot-puzzle.html      # macOS
start parrot-puzzle.html     # Windows
xdg-open parrot-puzzle.html  # Linux
```

Unsplash images load over the internet. After they've loaded once, they're yours.

### Option 2: Local server (optional, for best experience)
If you prefer serving locally:

```sh
# Python 3
python3 -m http.server 8080

# OR Node (npx)
npx serve .
```

Then visit `http://localhost:8080` in your browser.

## 📁 Project structure

```
vibe-games/
├── index.html           # Game hub / launcher
├── parrot-puzzle.html   # Jigsaw puzzle game
├── memory-match.html    # Memory card game
└── README.md
```

## 🛠️ Tech

Zero frameworks. Zero build tools. Just HTML, CSS, and vanilla JS — one self-contained file per game. Works in every modern browser.

## 📄 License

MIT — free to use, share, and modify.
