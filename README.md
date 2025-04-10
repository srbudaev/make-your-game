# 🐱 Bonk Cats Game

![Game Screenshot](gamescreen.png)

## 🎮 Overview

**Bonk Cats** is a fun, browser-based game inspired by *Duck Hunt*, developed using vanilla JavaScript and DOM manipulation—no frameworks or canvas.

Players control a bat to "bonk" cats as they move across the screen. The longer you wait to bonk a cat, the more points you earn. But beware—if a cat reaches the right edge of the screen, you lose a life!

---

## 🕹️ How to Play

### Controls

- `W`: Move bat up  
- `A`: Move bat left  
- `S`: Move bat down  
- `D`: Move bat right  
- `Enter`: Bonk cats  
- `Escape` / `Space`: Pause game  
- `→`: Increase cat speed  
- `←`: Decrease cat speed (min speed: 2)

### Game Elements

- **Score**: Earn points by bonking cats  
- **Lives**: Start with 5; lose one when a cat escapes  
- **Timer**: Tracks your play duration

---

## ⚙️ Technical Features

- 🌀 Smooth animation via `requestAnimationFrame`
- 🧱 Optimized DOM rendering
- 🕹️ Responsive keyboard controls
- 🧠 Game state management (pause/resume/restart)
- 🎯 Collision detection for precise bonks
- 🚀 Performance-optimized for 60 FPS

---

## 🔧 Installation & Setup

1. Clone the repository:
git clone https://github.com/yourusername/bonk-cats.git



## 📁 Project Structure

```plaintext
bonk-cats/
│
├── index.html           # Main HTML file
├── css.css              # Game styling
├── js.js                # Game logic
│
├── assets/              # Image and visual assets
│   ├── background.png
│   ├── bat.png
│   ├── cat.png
│   ├── body.png
│   ├── cry1.png
│   ├── cry2.png
│   ├── cry3.png
│   ├── gameOver.png
│   ├── ice.png
│   └── icon.png
│
└── audio/               # Sound effects
    ├── BananaCat.mp3
    ├── bonk.mp3
    ├── gameOver.mp3
    ├── happi.mp3
    └── tomScream.mp3
```

---

## 📊 Performance Benchmarks

Consistently runs at **60 FPS** even during:
- Multiple cats on screen
- Rapid movement
- Game state transitions

### To Benchmark:
1. Open DevTools (`F12`)
2. Go to **Performance** tab
3. Click **Record**, then play the game
4. Click **Stop** to analyze

---

## ✨ Key Technical Implementations
- **Smooth Animation**: Leveraging `requestAnimationFrame`
- **Efficient Controls**: Key buffering for fluid motion
- **Collision Detection**: Simple but precise bonk checks
- **Memory Management**: Avoid DOM bloat and GC spikes
- **Optimized Events**: Cleanly managed listeners

---

## 🧪 Browser Compatibility
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

---

## 🧠 Developer Notes & Performance Tips
- Use `transform` over `top/left` for smoother motion
- Remove off-screen or bonked cats immediately
- Cancel animations on pause to save CPU
- Reuse DOM nodes and variables where possible

---

## 🚧 Future Improvements
- Difficulty levels
- Local high score tracking
- Power-ups and abilities
- Mobile-friendly controls
- Score-based visual effects

---

## 📄 License
[MIT License](LICENSE)

---

## 🙏 Acknowledgments
- Inspired by **Duck Hunt**  
- Sounds: [Free Sound Effects](https://www.freesoundeffects.com)  
- Art by: *Bonk Cats*
```
