# ⌨️ Type Turret

Enemies are marching on your base — each one carrying a word. **Type the word to shoot them down** before they get through!

A fast, satisfying typing defense game that runs entirely in the browser. No build step, no dependencies — just open it and play.

## 🎮 How to play

1. **Aim** — Start typing any enemy's word. Your turret locks on.
2. **Fire** — Every correct letter fires a shot. Finish the word to destroy the enemy.
3. **Survive** — Don't let enemies reach the base on the left. Brutes (orange, long words) deal **double damage**.

- 🔥 Long streaks without a typo build a **combo multiplier** (up to ×5)
- 📈 Waves get faster, denser, and nastier — scouts run fast, brutes soak up your base HP
- ⌨️ `Esc` / `P` pause · `M` sound on/off · `Enter` start/retry
- 🏆 Best score and top typing speed are saved in your browser

Three difficulties: **Casual**, **Normal**, and **Insane**.

## ▶️ Play locally

Just open `index.html` in a browser — or serve it:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

Best played with a physical keyboard.

## 🚀 Deploy (GitHub Pages)

This repo is a static site — GitHub Pages serves it straight from the repo root on the `main` branch:

**Settings → Pages → Source: Deploy from a branch → `main` / (root)**

Your game is then live at `https://<username>.github.io/type-turret/`.

## 🛠️ Built with

Vanilla HTML/CSS/JavaScript + Canvas. All sound effects are synthesized live with the Web Audio API — no assets, no libraries.
