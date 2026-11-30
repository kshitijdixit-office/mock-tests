# Mock Tests | Education Times

A static mock-test site for NEET (UG) and JEE Main. It needs no build step and no server code.

## What's inside
- `index.html`: the whole app (exam pages, test engine, scorecards, rank and percentile estimates)
- `jee/`: JEE Main question bank (`questions.json`, Papers 1–5) and figure images
- `neet22/`, `neet23/`, `neet24/`: question images for NEET 2022, 2023 and 2024 (one `pack.json` per paper)
- `katex/`: KaTeX files for rendering maths

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```
Open it through a local server. Double-clicking `index.html` won't work, because some question data is loaded with `fetch`.

## Deploy on GitHub Pages
Repo → Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
