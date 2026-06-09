# THE LAST COMPUTATION — A Turing Game

> An interactive, narrative-driven puzzle game about Alan Turing's final encrypted messages. Decode ciphers, then prove your humanity to an AI in an inverted Turing Test.

## 🎮 Overview

**THE LAST COMPUTATION** is a unique browser-based game that blends cryptography, storytelling, and AI interaction. Set in June 1954 at Bletchley Park, you step into the role of Alan Turing's successor, tasked with decoding his final encrypted transmissions before they disappear forever.

### 🎯 Game Features

- 🔐 **3 Caesar Cipher Puzzles** – Decode progressively complex encrypted messages
- 🤖 **Inverted Turing Test** – Chat with an AI to prove you're human
- 📖 **Immersive Narrative** – Cold War espionage meets philosophical exploration
- 🎨 **Retro Terminal Aesthetic** – CRT monitor effects, scan lines, and phosphor glow
- 📊 **Dynamic Humanity Score** – AI evaluates your responses in real-time
- ⏱️ **5-Turn Chat Limit** – Strategic conversation to convince the machine
- 🏆 **Binary Verdict** – End as HUMAN or MACHINE

---

## 🕹️ How to Play

### Chapter 1-3: The Ciphers

1. **Read the intercept** – A classified message appears on screen
2. **Identify the shift** – Figure out the Caesar cipher offset
3. **Decode the message** – Type your plaintext answer
4. **Submit** – Press Enter or click SUBMIT
5. **Progress** – Solve all 3 to unlock the Turing Test

**Hint:** Use the REQUEST HINT button if stuck. Each puzzle reveals the shift pattern.

### Chapter 4: The Imitation Game

1. **Read the machine's question** – AI asks a philosophical query
2. **Respond authentically** – Type a thoughtful answer
3. **Watch your score** – Humanity meter updates based on emotion and depth
4. **Repeat** – 5 turns to convince the machine you're human
5. **Verdict** – Game ends with a final classification

**Tip:** Emotional, personal, and longer responses score higher. Short robotic answers lower your humanity score.

---

## 🚀 Quick Start

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for Claude AI API calls)
- Anthropic API key (for Chapter 4)

### Installation

```bash
# Clone the repository
git clone https://github.com/sam-the-champ/turing-game.git
cd turing-game

# Open in browser
open index.html
# or simply double-click index.html
```

### Configuration

To enable the AI Turing Test (Chapter 4), you need an Anthropic API key:

1. Get your API key at [console.anthropic.com](https://console.anthropic.com)
2. The game will prompt for the key on first Chapter 4 attempt
3. Or set it in the browser console:

```javascript
window.ANTHROPIC_API_KEY = 'your-api-key-here';
```

**Note:** The game works without an API key—Chapter 4 will use fallback AI responses if the API is unavailable.

---

## 📁 Project Structure

```
turing-game/
├── index.html           # Main game file (HTML + CSS + JS)
├── README.md            # This file
├── LICENSE              # MIT License
└── docs/
    ├── GAMEPLAY.md      # Detailed gameplay guide
    ├── CIPHER_GUIDE.md  # Caesar cipher solutions (spoilers!)
    ├── ARCHITECTURE.md  # Technical architecture
    └── API_REFERENCE.md # Claude API integration details
```

**Single-File Design:** The entire game is contained in `index.html` for easy deployment and portability.

---

## 🎨 Technical Stack

| Component | Technology |
|-----------|------------|
| **Markup** | HTML5 |
| **Styling** | CSS3 (Custom Properties, Animations, Flexbox) |
| **Logic** | Vanilla JavaScript (ES6+) |
| **AI API** | Anthropic Claude 3.5 Sonnet |
| **Fonts** | Google Fonts (Share Tech Mono, Special Elite, Courier Prime) |
| **Deployment** | Static HTML (GitHub Pages, Netlify, Vercel) |

---

## 🏗️ Game Architecture

### State Management

```javascript
const state = {
  chapter: 0,              // Current chapter (0-3)
  solvedPuzzles: 0,        // Number of puzzles solved
  chatHistory: [],         // Chat messages
  chatTurns: 0,            // Number of chat turns (max 5)
  humanityScore: 50,       // Humanity percentage (0-100)
  startTime: null          // Game start timestamp
};
```

### Core Functions

| Function | Purpose |
|----------|---------|
| `startGame()` | Initialize game state, show terminal |
| `renderChapter()` | Display current puzzle or chat interface |
| `checkDecode(idx)` | Validate Caesar cipher answer |
| `renderTuringTest()` | Render AI chat interface |
| `askMachine(mode, userMsg)` | Call Claude API for AI response |
| `updateHumanityScore(userMsg)` | Calculate humanity delta |
| `sendChat()` | Submit user message and get AI response |
| `renderEnding()` | Display final verdict |

### Caesar Cipher Puzzles

```javascript
puzzles = [
  {
    shift: 3,
    cipherText: "ZKHUH LV WKH ERPE, WKHUH LV WKH PLQG.",
    plainText: "WHERE IS THE BOMB, THERE IS THE MIND.",
    keyword: "MIND",
    docTitle: "INTERCEPT A-7 — SOURCE UNKNOWN",
    docDate: "03 JUNE 1954",
    narration: "The Bombe clicks to life...",
    hintText: "Caesar cipher. Each letter shifted by 3..."
  },
  // ... 2 more puzzles with shift 7 and 13
];
```

---

## 🤖 AI Integration

### Chapter 4: The Turing Test

The AI is a machine intelligence that conducts an *inverted* Turing Test—it tries to determine if *you* are human.

**System Prompt:**
```
You are a machine intelligence created from Alan Turing's notes at Bletchley Park 
in June 1954. You are conducting an inverted Turing Test: you are trying to determine 
if the human is actually human.

Ask probing, philosophical questions about emotion, imperfection, mortality, grief, 
joy, the irrational. Be cold but curious. Speak in short, precise sentences.

Keep responses under 100 words.
```

**API Endpoint:** `https://api.anthropic.com/v1/messages`
**Model:** `claude-sonnet-4-20250514`
**Max Tokens:** 200

### Humanity Score Calculation

The machine evaluates your responses heuristically:

```javascript
function updateHumanityScore(userMsg) {
  let delta = 0;
  
  if (words > 10) delta += 5;           // Longer = more human
  if (words > 25) delta += 5;           // Much longer = much more human
  if (hasEmotion) delta += 12;          // Emotional keywords boost score
  if (hasImperfection) delta += 8;      // Hesitation and uncertainty = human
  if (hasPersonal) delta += 5;          // Personal pronouns = human
  if (words < 5) delta -= 10;           // Too short = robot
  
  delta += random(-3, 3);               // Add unpredictability
  
  return clamp(score + delta, 5, 95);
}
```

**Emotion Keywords:** feel, love, fear, miss, hurt, cry, laugh, grief, joy, pain, death, hope, dream, scared, alone...

**Imperfection Markers:** ..., hmm, uh, um, well, maybe, perhaps, i don't know, not sure, honestly...

---

## 🧩 Playwright Automation

For automated testing and live demos, use these CSS selectors:

### Title Screen
```javascript
// Start button
await page.click('button.start-btn');
```

### Puzzle Chapters (1-3)
```javascript
// Input field for cipher answer
await page.fill('input.terminal-input', 'YOUR DECODED MESSAGE');

// Submit (Enter key or button)
await page.press('input.terminal-input', 'Enter');
// OR
await page.click('button.btn:has-text("SUBMIT")');

// Request hint
await page.click('button.hint-toggle');
```

### Turing Test (Chapter 4)
```javascript
// Chat input
await page.fill('input.chat-input', 'I am human because I feel deeply.');

// Send message
await page.click('button.chat-send');
// OR
await page.press('input.chat-input', 'Enter');

// Wait for end screen
await page.waitForSelector('#screen-end.active');

// Get verdict
const verdict = await page.textContent('#end-verdict');
console.log(verdict); // "HUMAN" or "MACHINE"
```

---

## 🎨 Visual Design

### Color Scheme (Terminal Aesthetic)

```css
--phosphor: #39ff14;           /* Bright phosphor green */
--phosphor-dim: #1a7a0a;       /* Dark green */
--dark-bg: #030a02;            /* Nearly black */
--terminal-bg: #040d03;        /* Slightly less black */
--paper: #f5e6c8;              /* Cream (document background) */
--ink: #1a0f00;                /* Dark brown text */
--red-stamp: #c0392b;          /* Red "CLASSIFIED" stamp */
```

### Typography

| Font | Usage |
|------|-------|
| Share Tech Mono | Terminal text, code, input |
| Special Elite | Titles, headers, "CLASSIFIED" stamps |
| Courier Prime | Documents, narration, body text |

### Effects

- **CRT Scan Lines** – Horizontal lines across entire screen (opacity 0.4)
- **Screen Flicker** – Subtle opacity animation (8s cycle)
- **Glow Pulse** – Text shadow pulsing on titles and active elements
- **Typewriter Effect** – Narration text types in
- **Fade In** – Screen transitions fade smoothly

---

## 🔐 Cipher Solutions (SPOILER!)

### Puzzle 1 (Shift 3)
- **Ciphertext:** `ZKHUH LV WKH ERPE, WKHUH LV WKH PLQG.`
- **Plaintext:** `WHERE IS THE BOMB, THERE IS THE MIND.`
- **Keyword:** `MIND`
- **Method:** Shift back by 3

### Puzzle 2 (Shift 7)
- **Ciphertext:** `AOL THJOPUL JOHSSLUNLZ FVB. WYVIL PA ILHBAPMBSSF.`
- **Plaintext:** `THE MACHINE CHALLENGES YOU. PROBE IT BEAUTIFULLY.`
- **Keyword:** `PROBE`
- **Method:** Shift back by 7

### Puzzle 3 (Shift 13 / ROT13)
- **Ciphertext:** `V YBIRQ GUR HAOEA JBEYQ ORPNHFR VG JNF ORNHGVSHY.`
- **Plaintext:** `I LOVED THE UNBORN WORLD BECAUSE IT WAS BEAUTIFUL.`
- **Keyword:** `BEAUTIFUL`
- **Method:** Shift back by 13 (mirror cipher)

---

## 🎯 Verdict Conditions

### HUMAN Verdict
- **Score ≥ 50%**
- Message: `HUMAN`
- Color: Phosphor green with glow effect
- Quote: Philosophical reflection on humanity

### MACHINE Verdict
- **Score < 50%**
- Message: `MACHINE`
- Color: Cyan (#7ef7ff) with glow effect
- Quote: Observation on artificial intelligence

**Final Screen Displays:**
- Verdict classification
- Turing quote
- Game statistics (puzzles solved, turns used, final score, playtime)

---

## 🔧 Troubleshooting

### Chapter 4 AI Not Responding

**Issue:** "...signal lost..." appears instead of AI response

**Solutions:**
1. Check internet connection
2. Verify Anthropic API key is valid
3. Check browser console for error messages
4. Game will use fallback responses if API fails

### Cipher Validation Failing

**Issue:** Answer marked as incorrect despite correct decryption

**Solutions:**
1. Must include the **keyword** or **exact plaintext**
2. Spaces and punctuation don't matter
3. Only letters are checked (A-Z)
4. Try the REQUEST HINT button for guidance

### Text Not Displaying Correctly

**Issue:** Fonts look wrong or text is garbled

**Solutions:**
1. Ensure internet connection (Google Fonts must load)
2. Clear browser cache and reload
3. Try a different browser
4. Check console for CSS or font-loading errors

---

## 🚀 Deployment

### GitHub Pages

```bash
# Push to GitHub
git add .
git commit -m "Deploy Turing Game"
git push origin main

# Enable GitHub Pages in repository settings
# Source: main branch
# Your game is now live at: https://sam-the-champ.github.io/turing-game
```

### Netlify

```bash
# Connect repository to Netlify
# Build command: (leave empty)
# Publish directory: ./ (or root)
```

### Vercel

```bash
# Deploy with Vercel CLI
vercel deploy
```

### Local Testing

```bash
# Python 3
python -m http.server 8000

# Node.js (http-server package)
npx http-server

# VS Code Live Server extension
# Right-click index.html → Open with Live Server
```

Visit `http://localhost:8000/index.html` in your browser.

---

## 📊 Game Statistics

After completing the game, you'll see:

- **Puzzles Solved:** X / 3
- **Chat Turns Used:** X / 5
- **Final Humanity Score:** X%
- **Time Played:** X seconds
- **Final Verdict:** HUMAN or MACHINE

---

## 📝 Credits & Inspiration

- **Concept:** Inverted Turing Test inspired by Alan Turing's 1950 paper "Computing Machinery and Intelligence"
- **Narrative:** Set during Alan Turing's final weeks (June 1954)
- **Ciphers:** Classical Caesar cipher cryptography
- **AI Integration:** Anthropic Claude for philosophical dialogue
- **Design:** Retro terminal aesthetic evoking Bletchley Park computing machines

---

## 📜 License

MIT License — See LICENSE file for details.

---

## 🎮 Play Now

**[👉 Play the Game 👈](https://sam-the-champ.github.io/turing-game/)**

Or clone and run locally:
```bash
git clone https://github.com/sam-the-champ/turing-game.git
cd turing-game
open index.html
```

---

## 🤝 Contributing

Contributions welcome! Areas for enhancement:

- [ ] Additional cipher types (Vigenère, Substitution)
- [ ] Leaderboard with scores
- [ ] Mobile touch interface improvements
- [ ] Sound effects and music
- [ ] Multiplayer mode
- [ ] Story variations/branching narratives
- [ ] Additional AI personalities

**To contribute:**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 🐛 Bug Reports & Feedback

Found a bug or have feedback? [Open an Issue](https://github.com/sam-the-champ/turing-game/issues)

**Include:**
- Browser and OS
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable

---

## 📚 References

- Turing, A. M. (1950). "Computing Machinery and Intelligence." *Mind*, 59(236), 433-460.
- Bletchley Park Historical Records
- Caesar Cipher Cryptography
- Anthropic Claude Documentation

---

## 🎬 Credits

**Created for:** June Solstice Game Jam (Dev Community 2026)

**Author:** [@sam-the-champ](https://github.com/sam-the-champ)

---

**"The man who believes he is a machine, what can the machine tell him? And the man who is a machine, does he know it?"**

— Inspired by Alan Turing

---

*Last Updated: June 9, 2026*
*Built with ❤️ and HTML, CSS, and JavaScript*
