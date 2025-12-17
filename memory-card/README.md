# 🃏 Memory Card Game

A fun and interactive **Memory Card Matching Game** built using **React**.  
Flip cards, match pairs, track your score and moves, and try to win in the fewest moves possible!

---

## 🎮 Game Features

- 🧠 Classic memory card matching gameplay  
- 🍎 Emoji-based cards for a fun visual experience  
- 📊 Real-time score and move tracking  
- 🎉 Win message displayed upon completion  
- 🔄 Restart game anytime with one click  
- 📱 Fully responsive design (mobile & desktop)

---

## 🛠 Tech Stack

- **React** (Functional Components & Hooks)
- **JavaScript (ES6+)**
- **CSS3** (Animations, Grid layout)
- **Vite** (Fast development & build tool)

---

## 📂 Project Structure

src/
├── components/
│ ├── Card.jsx
│ ├── GameHeader.jsx
│ └── WinMessage.jsx
├── hooks/
│ └── GameLogic.js
├── App.jsx
├── main.jsx
└── index.css

---

## 🧩 How the Game Works

1. Cards are shuffled and displayed face down.
2. Click a card to flip it.
3. Flip two cards at a time:
   - ✅ If they match → they stay flipped
   - ❌ If not → they flip back
4. Each attempt increases the **move counter**.
5. Match all pairs to win the game 🎉.

---

## 🖥️ Installation & Setup

### Prerequisites
- Node.js (v16+ recommended)
- npm

### Steps

```bash
# Clone the repository
git clone https://github.com/your-username/memory-card-game.git

# Navigate to the project
cd memory-card-game

# Install dependencies
npm install

# Start the development server
npm run dev

Open your browser at:
👉 http://localhost:5173

