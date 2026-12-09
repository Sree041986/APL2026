# APL 2026 – Live Poster Creator

A single-page HTML tool for making match posters **live at the event**: the final result poster, the Man of the Match poster and any individual award winner poster, built from player photos you upload on the spot.

No server, no install, no build step. Open `index.html` in a browser, or host it free on GitHub Pages.

## Features

- **Final result poster**: event logo, stage title, both team logos, names, scores and detail (overs, sets…), a result banner and an optional Player of the Match line.
- **Award posters**: Man of the Match, Player of the Tournament, Best Batsman, Best Bowler, Best Fielder, Top Scorer, Best Goalkeeper, Emerging Player, Fair Play, or any custom title. Large player photo, name plate, team and stat chips.
- **Live player roster**: drop many player photos at once. The file name becomes the player name (`Arjun Nair.png` → *Arjun Nair*). Tap a player to put them on the award poster.
- **Photo positioning**: drag the photo on the preview to move it, use the mouse wheel or sliders to zoom.
- **3 templates**: Stadium lights, Diagonal split, Clean light. Team colours come from the three colour pickers.
- **4 sizes**: Portrait 1080×1350 (Instagram feed), Square 1080×1080, Story 1080×1920, Screen 1920×1080 (LED wall / projector).
- **Auto-write result**: works out "X won by N" from the two scores.
- **Session gallery and full-screen mode**: save each poster as you go and show any of them full screen on the venue screen (Esc to close).
- **Download PNG** at full resolution.
- Text settings are remembered in the browser. Photos stay in the page only and are never uploaded anywhere.

## Logos from this repo

Put the APL logo and the 8 team logos in the [`logos/`](logos/) folder, named after each team (see [logos/README.md](logos/README.md)). On GitHub Pages the tool loads them automatically. When you pick a team name, its logo appears on the poster, and the APL logo becomes the event logo.

## Tips for the event

- Cut-out player photos (transparent PNG) look best on award posters.
- Prepare the roster before the match: name each photo file with the player's name, then drop them all into **Players**.
- Put the event logo and team logos in before the first ball, so the only things to type live are the scores and the award winners.

## Publish on GitHub Pages

1. Push this folder to the repository (`index.html` at the root).
2. On GitHub, open **Settings → Pages**, set **Source** to *Deploy from a branch*, then pick `main` and `/ (root)`.
3. After a minute the tool is live at `https://<username>.github.io/APL2026/`.

## Push from this computer

```powershell
git init
git add .
git commit -m "Live poster creator"
git branch -M main
git remote add origin https://github.com/Sree041986/APL2026.git
git push -u origin main
```

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `README.md` | This guide |
