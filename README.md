# 🌭 Hot Dogs or Legs? 🦵

The ultimate guessing game. Can you tell the difference between a hot dog and a pair of legs?

![Hot Dogs or Legs](https://img.shields.io/badge/Hot%20Dogs%20or%20Legs%3F-Play%20Now-gold?style=for-the-badge)

## 🎮 How It Works

A photo appears on screen. You have one split second to decide:

- **🌭 Hot Dog** — Swipe right or press `→`
- **🦵 Legs** — Swipe left or press `←`

Get it right and your streak climbs. Get it wrong and it's back to zero. Ten rounds, one score, endless bragging rights.

## ✨ Features

- **10 rounds** selected from a larger pool of increasingly tricky photos
- **12 total photos** in the current pool, including six new beach scenes and six additional free Pexels photos
- **Streak tracking** — hit 3+ in a row for fire
- **Game-over stats** — percentage, correct count, best streak
- **Retro game-show soundtrack** — chiptune loop via Web Audio API (toggle with 🔊)
- **Sound effects** — satisfying dings and buzzers
- **Swipe, tap, or type** — works on mobile and desktop
- **Dark, dramatic UI** — spotlight, gold gradients, smooth animations
- **Zero dependencies** — pure HTML/CSS/JS, no frameworks, no build step

## 🚀 Play It

**[Play Live on GitHub Pages →](https://msdyatt.github.io/hot-dogs-or-legs)**

Or open `index.html` in any browser. That's it.

## 🛠️ Running Locally

```bash
git clone https://github.com/msdyatt/hot-dogs-or-legs.git
cd hot-dogs-or-legs
# Just open index.html — no server needed
start index.html        # macOS / Linux: open index.html
```

## 📁 Project Structure

```
hot-dogs-or-legs/
├── images/      # Local game images
├── index.html   # The entire game — markup, styles, and logic in one file
└── README.md    # You're reading it
```

## 🧩 How to Add Your Own Images

Open `index.html` and edit the `IMAGES` array near the top of the `<script>` block:

```javascript
const IMAGES = [
    {
        url: 'https://your-image-url.jpg',
        answer: 'hotdog',   // or 'legs'
        hint: 'A short description'
    },
    // ... more images
];
```

The game shuffles them automatically each round.

The game currently keeps a 12-image pool and randomly selects 10 images for each round. The six additional hosted photos come from Pexels and retain their source links in `index.html`.

## 🎯 Inspiration

Based on the classic internet meme that launched a thousand arguments. Some photos are obvious. Some will haunt you.

## 📄 License

MIT — fork it, break it, make it your own.
