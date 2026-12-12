# Chess Master ♟️

A modern, web-based Chess application featuring an ultra-premium, interactive 3D-style User Interface and an embedded AI opponent.

## ✨ Features

- **Two Game Modes:**
  - **👥 Play vs Friend:** Play locally on the same device.
  - **🤖 Play vs AI:** Test your skills against a built-in chess AI algorithm with positional awareness.
- **Advanced UI/UX:**
  - Deep space lighting and neumorphic 3D board design.
  - Interactive 3D piece animations (lift and shadow depth on hover/click).
  - Premium Indigo gradient buttons and frosted glass overlays.
- **Gameplay Assists:**
  - **Move Hints:** Shows valid squares for the selected piece.
  - **Capture Hints:** Highlights enemy pieces that can be captured.
  - **Status Indicators:** Clear visual cues for 'Check' and last-move highlights.
- **Full Chess Rules Engine:**
  - Standard piece movements.
  - Pawn promotion overlay (Queen, Rook, Bishop, Knight).
  - Checkmate and Stalemate detection.

## 🛠️ Technologies Used

- **HTML5:** Semantic structure and layout.
- **CSS3:** Advanced styling, CSS variables, flexbox/grid layouts, animations, and pseudo-elements for a premium aesthetic.
- **Vanilla JavaScript:** Game logic, DOM manipulation, Minimax AI algorithm with alpha-beta pruning.
- **Vector Graphics:** High-quality SVG chess pieces from Wikimedia Commons.

## 🚀 How to Run

Since this is a client-side web application, running it is incredibly simple:

### Option 1: Direct File Open
1. Simply double-click on `index.html` to open it in your default web browser.

### Option 2: Local Web Server (Recommended)
Running through a local web server ensures all assets and scripts load perfectly.
1. Open your terminal.
2. Navigate to the project directory.
3. Start a local server. For example, using Python:
   ```bash
   python3 -m http.server 8000
   ```
4. Open your browser and visit `http://localhost:8000`.

## 📂 Project Structure

- `index.html` - The main layout, game screens, overlays, and board container.
- `style.css` - All the styling, animations, colors, and 3D effects.
- `script.js` - The core chess engine, UI bindings, and AI logic.
