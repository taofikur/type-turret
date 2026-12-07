# ⌨️ Type Turret

🎮 **Live game:** https://taofikur.github.io/type-turret/

A typing defense game — enemies march on your base carrying words. Type their words to shoot them down before they get through!

## 📜 Rules

### 🎯 Goal
Defend your base on the left side of the screen for as long as you can. The game ends when your **base HP reaches 0**.

### ⌨️ How to shoot
1. Enemies walk toward your base with a word above their head.
2. Start typing any enemy's word — your turret locks onto the matching enemy closest to your base.
3. **Every correct letter fires a shot.** Type the complete word to destroy that enemy.
4. **Switch targets anytime:** just start typing another enemy's word — its first letter moves your lock. Press `⌫ Backspace` to unlock. No two enemies share the same starting letter, so your first letter always picks the right one.
5. Typing a **wrong letter** fires nothing, breaks your combo streak, and lowers your accuracy — so accuracy beats panic.

### 💥 Taking damage
- If an enemy reaches your base, it crashes in and damages it:
  - 🔵 **Scouts** (fast, short words): **−1 HP**
  - 🟣 **Troops** (standard): **−1 HP**
  - 🟠 **Brutes** (slow, long words): **−2 HP**
- Your damaged enemy also breaks your combo streak.

### 🔥 Combo & scoring
- Destroy enemies one after another **without a typo** to build your streak.
- Every **5-streak** raises your score multiplier: **×2 → ×3 → ×4 → ×5** (max).
- Longer words are worth more points; Brutes give a bonus too.

### 🌊 Waves
Each wave brings **faster and more numerous** enemies. Later waves introduce fast Scouts first, then tough Brutes. Survive as many waves as you can!

### 🎮 Controls
| Key | Action |
|-----|--------|
| `A`–`Z` | Type enemy words to shoot (every letter types — including `M` and `P`) |
| `⌫ Backspace` | Unlock current target / switch target |
| `Esc` | Pause / resume |
| `M` | Sound on / off (in menus — during play, use the 🔊 button) |
| `Enter` | Start game / retry |
| `R` | Retry (on game-over screen) |

Pick a difficulty (**Casual**, **Normal**, or **Insane**) before starting — best played with a physical keyboard. Good luck, defender! 🛡️
