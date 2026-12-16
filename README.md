# Blue Lock One in a Million

A rare-answer Blue Lock trivia game. Find the rarest correct answer — rarer answers sink you deeper.

Inspired by Krillion, rebuilt with a football theme and Blue Lock characters, weapons, teams, and chapters 1–371.

## How to play

- 7 typed prompts per run, 25 seconds each
- Type an answer and hit **Lock it in** — it only unlocks when your answer matches a valid answer for that prompt
- Scoring by rarity:
  - Tap-In — 10 points
  - Squad Player — 15 points
  - Star Striker — 30 points
  - Newgen XI — 60 points
  - World Class — 85 points
  - Egoist — 100 points
- Depth = points × 10m, up to 7,000m
- After each answer, pixel players pass the ball up the pitch — more passes for rarer answers

## Modes

- **Daily Dive** — the same 7 prompts for everyone that day, one scored run per day, with a shareable Wordle-style result. Resets automatically every day.
- **Random / Normal** — a fresh random run any time

## Features

- 1,053 answer slots across 22 boards, covering every character from the Blue Lock Wiki List of Characters (225 distinct people, scripted name-by-name check, 0 missing) and 85 weapons / signature moves
- Home-screen character gallery: all 225 characters, with a search box. 219 have their real Blue Lock Wiki portrait, 6 PXG bench players (Cousin, Cucuron, Debussy, Domenech, Ohana, Poussin) have no Wiki portrait, so they show as initials tiles.
- Personal best, daily streak, and stats, saved in your browser (localStorage only, no server)
- Confirm-lock, 25-second timer, passing animation, final titles by total score

## Run it

This is a single self-contained file — HTML, CSS, and JavaScript are all in `index.html`, with player images inlined.

Just open `index.html` in a browser, or host it on GitHub Pages:

1. Create a new repo, e.g. `blue-lock-one-in-a-million`
2. Upload `index.html` to the repo root
3. Settings > Pages > Deploy from a branch > main / root
4. Your game will be live at `https://<your-username>.github.io/blue-lock-one-in-a-million/`

## Note

Unofficial fan-made game. Blue Lock is © Muneyuki Kaneshiro, Yusuke Nomura, and Kodansha. Not affiliated with or endorsed by them. Free to play, not for sale.
