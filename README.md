# 🕹️ NEON ARCADE - Retro Gaming Hub

A collection of fully playable browser games with a stunning retro-arcade neon aesthetic. No ads, pure gameplay!

## 🎮 Games Included

### 🐍 Snake Rush
Classic snake game with neon visuals. Eat food, grow longer, and avoid crashing into yourself or the walls!
- **Features**: Progressive difficulty, high score tracking, retro sound effects
- **Controls**: Arrow keys or WASD

### 🧠 Memory Matrix
Test your memory by matching pairs of neon cards as fast as possible.
- **Features**: Move counter, best score tracking, 16 cards (8 pairs)
- **Controls**: Click/tap cards

### ⌨️ Type Fighter
Race against time! Type words as fast as you can to rack up points.
- **Features**: 60-second timer, WPM calculation, accuracy tracking
- **Controls**: Keyboard typing

## 🚀 Quick Start (GitHub Pages)

### Option 1: Deploy to Your Own GitHub Pages

1. **Create a new repository** on GitHub
   - Name it anything you like (e.g., `neon-arcade`)
   - Make it public

2. **Upload these files** to your repository:
   - `index.html`
   - `snake.html`
   - `memory.html`
   - `typing.html`
   - `README.md` (optional)

3. **Enable GitHub Pages**:
   - Go to your repository settings
   - Scroll to "Pages" section
   - Under "Source", select `main` branch
   - Click Save

4. **Access your site**:
   - Your site will be live at: `https://[your-username].github.io/[repo-name]/`
   - Wait 1-2 minutes for deployment

### Option 2: Quick Deploy via Web Interface

1. Go to [github.com](https://github.com) and click "New repository"
2. Name it (e.g., `neon-arcade`) and select "Public"
3. After creating, click "uploading an existing file"
4. Drag and drop all HTML files
5. Commit the files
6. Go to Settings → Pages → Enable with main branch
7. Visit your URL!

### Option 3: Using Git (Command Line)

```bash
# Clone or create your repository
git init neon-arcade
cd neon-arcade

# Add your files (copy the HTML files here first)
git add .
git commit -m "Initial commit: Neon Arcade games"

# Connect to GitHub (replace with your repo URL)
git remote add origin https://github.com/[your-username]/[repo-name].git
git branch -M main
git push -u origin main

# Enable GitHub Pages in repository settings
```

## 🎨 Features

✨ **No Dependencies** - Pure HTML, CSS, and JavaScript  
🎵 **Retro Sound Effects** - Web Audio API for authentic arcade beeps  
💾 **Local High Scores** - Scores saved in browser localStorage  
📱 **Fully Responsive** - Works on desktop, tablet, and mobile  
🚫 **No Ads, No Tracking** - Just pure gaming fun  
⚡ **Instant Loading** - No external resources needed  
🎭 **Unique Aesthetic** - Bold neon retro-futuristic design  

## 🛠️ Customization

### Change Colors
Edit the CSS variables at the top of any HTML file:
```css
:root {
    --neon-pink: #ff006e;
    --neon-cyan: #00f5ff;
    --neon-yellow: #ffbe0b;
    --neon-green: #39ff14;
    --dark-bg: #0a0a0f;
}
```

### Add More Words (Type Fighter)
In `typing.html`, find the `words` array and add your own:
```javascript
const words = [
    'arcade', 'neon', 'pixel', 'retro',
    // Add your words here!
];
```

### Adjust Game Difficulty

**Snake Rush** (`snake.html`):
- Line ~90: Change `gameSpeed = 100` (lower = faster)

**Memory Matrix** (`memory.html`):
- Line ~292: Change `symbols` array length for more/fewer pairs

**Type Fighter** (`typing.html`):
- Line ~286: Change `gameTime = 60` for different time limits

## 🎯 Browser Compatibility

Works in all modern browsers:
- ✅ Chrome/Edge (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Mobile browsers (iOS/Android)

Requires JavaScript enabled.

## 📝 License

Free to use and modify! No attribution required (but appreciated).

## 🎮 Tips for Best Experience

1. **Use fullscreen mode** for immersive gameplay
2. **Turn on sound** for authentic arcade experience
3. **Adjust your screen brightness** to enhance neon effects
4. **Challenge your friends** by sharing your high scores!

## 🐛 Troubleshooting

**Q: Games won't load?**  
A: Make sure JavaScript is enabled in your browser

**Q: No sound effects?**  
A: Click anywhere on the page first to enable Web Audio API (browser security requirement)

**Q: High scores not saving?**  
A: Check if cookies/localStorage is enabled in your browser

**Q: GitHub Pages showing 404?**  
A: Wait 1-2 minutes after enabling Pages, then hard refresh (Ctrl+Shift+R)

**Q: Games too fast/slow on mobile?**  
A: Performance may vary on older devices; games are optimized for modern hardware

## 🚀 Future Ideas

Want to extend this arcade? Here are some ideas:
- Add more games (Pong, Breakout, Space Invaders)
- Global leaderboard with backend
- Difficulty settings
- Achievements system
- Multiplayer mode
- Custom themes

---

**Enjoy your Neon Arcade! Insert coin to continue... 👾**
