# Typing Test

A minimal, Monkeytype-style typing test built with **plain HTML, CSS & JavaScript** —
no frameworks, no build step. Made as a beginner workshop project.

## Features

- ⌨️  Type random words and see letters turn **white (correct)** or **red (wrong)** live
- ⏱️  Timer starts on your **first keystroke** — real WPM, not a fixed number
- 🎯  Live **WPM** and **accuracy** stats
- 🌗  **Light / dark** theme toggle
- ▏  Blinking caret that follows your position

## Run it

No install needed — just open the file in a browser:

```bash
xdg-open index.html      # Linux
# or double-click index.html in your file explorer
```

## Files

| File | What it does |
|------|--------------|
| `index.html` | Page structure |
| `style.css` | Theme, colours, layout |
| `script.js` | Typing logic, timer, stats, theme toggle |
| `DOCUMENTATION.md` | Full explanation of every function and how it works |

## How it works (in one line)

Each letter is a `<span>`; a hidden input records your keystrokes; on every keypress
the code compares them by position and recolours the letters.

👉 See [DOCUMENTATION.md](DOCUMENTATION.md) for the full, beginner-friendly deep dive.
