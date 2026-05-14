# 🏏 Bat · Ball · Stump — Cricket Hand Game

A fun browser-based cricket hand game (like Rock-Paper-Scissors) built with pure **HTML, CSS & JavaScript**. Challenge the computer and see who wins!

---

## 🎮 Live Preview

Open `index.html` in any modern browser — no build steps, no dependencies, no server needed.

---

## 🕹️ How to Play

| Your Pick | Beats | Loses To |
|-----------|-------|----------|
| 🏏 **Bat** | 🔴 Ball | 🪵 Stump |
| 🔴 **Ball** | 🪵 Stump | 🏏 Bat |
| 🪵 **Stump** | 🏏 Bat | 🔴 Ball |

1. Click **Bat**, **Ball**, or **Stump**
2. The CPU picks randomly after a short "thinking" delay
3. Result is shown with animations and the score updates
4. Click **Reset Scores** to start fresh

---

## ✨ Features

- 🎊 **Confetti burst** on every win
- 🫨 **Shake animation** when you lose
- ⏳ **CPU thinking spinner** before reveal
- 🔢 **Score roll-up animation** when score changes
- 🏏 **Emoji bounce-in** for both player choices
- 🌌 **Animated dark stadium theme** with floating ambient orbs
- 📱 **Fully responsive** — works on mobile & desktop

---

## 📁 Project Structure

```
Cricket-Game/
├── index.html   # Full game — HTML + CSS + JS in one file
└── README.md    # You are here
```

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Page structure & semantic markup |
| CSS3 | Animations, glassmorphism, responsive layout |
| Vanilla JavaScript | Game logic, DOM manipulation, canvas confetti |
| Google Fonts (Poppins) | Typography |

---

## 🚀 Getting Started

```bash
# Clone or download the project
git clone <your-repo-url>

# Open the game
open "Cricket-Game/index.html"
```

Or just double-click `index.html` in Finder.

---

## 🎨 Theme

- **Background:** Deep navy black (`#04080f`) with neon glow radial gradients
- **Accent colors:** Gold `#f5b800` · Pink `#ff4d8d` · Cyan `#00e5ff` · Green `#00e676`
- **Font:** [Poppins](https://fonts.google.com/specimen/Poppins) — 400 / 700 / 900
- **Cards:** Glassmorphism with backdrop blur and neon border glow on result

---

## 📜 Game Rules (Code Logic)

```
Bat   → wins vs Ball,  loses vs Stump
Ball  → wins vs Stump, loses vs Bat
Stump → wins vs Bat,   loses vs Ball
Same  → Draw
```

---

## 👨‍💻 Author

Made by **Meet Parmar**  
Built as part of the KS Coding JavaScript Projects series.

---

## 📄 License

This project is open source and free to use for learning purposes.
