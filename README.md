# Ambar Shukla — Portfolio

A cinematic, single-page developer portfolio focused on **Game Development**, **Backend Engineering**, **Cybersecurity**, and **Software Testing**.

## 🚀 Live Features
- **Hero video** auto-plays on load (YouTube, muted) · pauses when scrolled away · resumes on return
- **4 Game Showcases** — each level of *Mystery Temple Run* presented as its own game with image carousels + demo video
- **Clickable navigation** — all nav links scroll smoothly to their sections
- **4-tab skills section** — Game Dev · Backend/Systems · Cybersecurity · Software Testing
- **Video modal** — Watch gameplay demos without leaving the page
- **Scroll-reveal animations** and animated skill bars
- **Animated star-field** background canvas

## 📁 File Structure

```
portfolio/
├── index.html               ← Main portfolio (single file)
├── README.md
└── images/
    ├── mystery-temple-run-logo.png
    ├── game1-runner-road.png
    ├── game1-ancient-pillars.png
    ├── game1-temple-door.png
    ├── game2-airship.png
    ├── game2-harbor-chest.png
    ├── game2-harbor-dock.png
    ├── game2-medieval-gate.png
    ├── game2-dungeon.png
    ├── game3-space-earth.png
    ├── game3-cockpit.png
    ├── game3-chess.png
    ├── game3-space-station.png
    ├── game4-castle-plane.png
    ├── game4-helicopter-closeup.png
    ├── game4-tanks.png
    └── game4-helicopters-squad.png
```

## 🌐 Deploy to GitHub Pages

1. Push this folder to a GitHub repo (e.g. `ambar-shukla-portfolio`)
2. Go to **Settings → Pages → Branch: main / root**
3. Your portfolio goes live at `https://<username>.github.io/ambar-shukla-portfolio/`

## ✏️ Adding More Games

In `index.html`, duplicate a `.game-card` block inside `#games → .games-grid`.  
Update the image paths in `images/`, carousel IDs, and YouTube video ID in `openModal('VIDEO_ID')`.

## 📸 Image Naming Convention

All images use kebab-case: `game{N}-description.png`  
- `game1-*` → Desert Chronicles  
- `game2-*` → Pirate Harbor  
- `game3-*` → Cosmic Frontier  
- `game4-*` → War Theater  

---
Built with pure HTML · CSS · JavaScript · YouTube IFrame API · No frameworks required.
