# VAATIKA Presentation

A complete 30-minute jury presentation for the ZSI National Hackathon on Biodiversity Conservation.

## Files

| File | Purpose |
|---|---|
| `index.html` | The presentation itself — open in any browser |
| `SPEAKER_SCRIPT.md` | Full timed speaker script for all 30 slides |
| `README.md` | This file |

## How to present

### Option 1 — Open directly
Just double-click `index.html`. It opens in your browser. Press `F` for fullscreen.

### Option 2 — Run a local server (recommended for live demos)
```bash
# from inside the presentation/ folder
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

### Option 3 — Push to GitHub Pages
Push the repository, enable GitHub Pages on the `main` branch, and your deck is live at:
`https://<username>.github.io/<repo>/presentation/`

## Keyboard shortcuts (Reveal.js)

| Key | Action |
|---|---|
| `→` / `Space` | Next slide |
| `←` | Previous slide |
| `F` | Fullscreen |
| `S` | Speaker view (notes + timer + next-slide preview) |
| `O` or `Esc` | Slide overview |
| `B` | Pause / black screen |
| `?` | All shortcuts |

## Structure

**30 main slides + 4 backup (appendix) slides**

| Section | Slides | Time |
|---|---|---|
| 1. Opening & Hook | 1–3 | 4 min |
| 2. The Problem | 4–7 | 5 min |
| 3. The Idea | 8–11 | 5 min |
| 4. Live Demo | 12–13 | 4 min |
| 5. The Engines | 14–19 | 7 min |
| 6. Use Cases & Differentiation | 20–23 | 5 min |
| 7. Ethics, Impact, Close | 24–30 | 7 min |
| **Subtotal** | | **23 min** |
| Q&A | — | 7 min |
| **Total** | | **30 min** |

Backup slides (appendix) are designed to surface during Q&A — full tech stack, datasets, anticipated questions, hackathon execution plan.

## Customization checklist

Before presenting, edit `index.html` and update:

- [ ] Team name (in slide 1 footer)
- [ ] Team members on slide 29
- [ ] Email & repo URL on slide 30
- [ ] Optionally swap any color in the `:root` CSS block

## Live demo failure plan

If the live demo on slide 13 fails:

1. **Pre-record a 60-second video** of the demo flow and embed it
2. Have an audio clip of the Bhojpuri TEK ready to play
3. Walk through screenshots if everything else fails
4. Never apologize — pivot smoothly: *"Let me show you the recorded run"*

## Color palette

- Forest Green `#1B4332` — primary
- River Blue `#2A6F97` — accent
- Saffron `#E76F51` — emphasis
- Gold `#E9C46A` — highlights
- Cream `#F5F1E8` — text

## Typography

- Manrope (headings)
- Inter (body)
- Tiro Devanagari Hindi (Sanskrit/Hindi text)
- JetBrains Mono (code, ASCII diagrams)

All loaded from Google Fonts CDN — no install needed.
