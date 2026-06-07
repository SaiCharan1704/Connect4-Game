# Connect4-Game
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&duration=2200&pause=600&color=F7B731&center=true&vCenter=true&width=700&lines=%F0%9F%94%B4+Drop+your+piece...;%F0%9F%A4%96+AI+is+thinking...;%F0%9F%8F%86+Connect+4+to+Win!;Strategy+%E2%80%A2+Intelligence+%E2%80%A2+Domination" alt="Typing SVG" />

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,9,3&height=200&section=header&text=CONNECT-4&fontSize=75&fontColor=fff&animation=twinkling&fontAlignY=38&desc=AI-Powered%20Strategy%20Game%20%7C%20Built%20with%20Java&descAlignY=62&descSize=18" />

<br/>

<!-- Tech Badges -->
<img src="https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Algorithm-Minimax-e74c3c?style=for-the-badge&logo=thealgorithms&logoColor=white"/>
<img src="https://img.shields.io/badge/Pruning-Alpha--Beta-9b59b6?style=for-the-badge&logo=buffer&logoColor=white"/>
<img src="https://img.shields.io/badge/UI-Java%20Swing-3498db?style=for-the-badge&logo=java&logoColor=white"/>

<br/><br/>

<!-- Status Badges -->
<img src="https://img.shields.io/badge/Status-Active-2ecc71?style=flat-square"/>
<img src="https://img.shields.io/badge/Version-1.0.0-F7B731?style=flat-square"/>
<img src="https://img.shields.io/badge/License-MIT-3498db?style=flat-square"/>
<img src="https://img.shields.io/badge/AI-Depth%208-e74c3c?style=flat-square"/>
<img src="https://img.shields.io/badge/Modes-PvP%20%7C%20PvAI%20%7C%20AIvAI-9b59b6?style=flat-square"/>
<img src="https://img.shields.io/badge/Made%20with-☕%20Java-ED8B00?style=flat-square"/>

</div>

---

<div align="center">

### ♟️ *"In Connect Four, every move is a battle of foresight — the one who thinks deeper, wins."*

</div>

---

## 🎮 What is Connect-4?

**Connect-4** is a classic two-player strategy game reimagined with a powerful **AI engine** built in Java. Drop colored discs into a 7×6 grid and race to align four in a row — horizontally, vertically, or diagonally — before your opponent does.

This implementation features:
- 🤖 A fully functional **AI opponent** powered by **Minimax with Alpha-Beta Pruning**
- 🧠 Multiple **difficulty levels** tuned by search depth
- 🎨 A clean **Java Swing GUI** with animated disc drops
- 🔁 Multiple **game modes** — Player vs Player, Player vs AI, AI vs AI

> ☕ **Pure Java. No external libraries. Just intelligent game logic.**

---

## 🧠 Algorithms Used

<table>
<tr>
<td width="50%">

### 🌲 Minimax Algorithm
The core decision-making engine. The AI explores all possible future game states to find the **optimal move**, assuming both players play perfectly.

```
         [ROOT — AI Turn]
        /        |        \
    [Col 0]  [Col 1]  [Col 2]  ...
    /    \
[Human] [Human]
  |        |
[AI]    [AI]
```

- Recursively evaluates all moves
- Maximizes AI score, minimizes human score
- Returns the best column to drop

</td>
<td width="50%">

### ✂️ Alpha-Beta Pruning
An optimization layered on top of Minimax that **cuts off branches** that can't possibly affect the final decision — dramatically reducing computation time.

```java
// Alpha = best score AI can guarantee
// Beta  = best score Human can guarantee

if (beta <= alpha) {
    break; // ✂️ Prune this branch!
}
```

- Reduces nodes from O(b^d) → O(b^(d/2))
- Allows deeper search at same speed
- Enables depth-8 look-ahead in real-time

</td>
</tr>
<tr>
<td width="50%">

### 📊 Heuristic Evaluation
When the game isn't over, the board is **scored heuristically** by evaluating windows of 4 cells across all directions.

| Pattern | Score |
|---------|-------|
| AI has 4 in a row | `+100,000` |
| AI has 3 + empty | `+900` |
| AI has 2 + empty | `+100` |
| Human has 3 + empty | `-900` |
| Center column bonus | `+30/cell` |

</td>
<td width="50%">

### 🎯 Move Ordering
Moves are evaluated **center-first** to maximize pruning efficiency. The center column is statistically the strongest opening move.

```
Column Priority Order:
  3 → 2 → 4 → 1 → 5 → 0 → 6
  ↑
  Center = highest priority
```

Combined with Alpha-Beta, this gives the AI near-perfect play even at moderate depth levels.

</td>
</tr>
</table>

---

## 🖥️ Game Preview

```
╔═══════════════════════════════════════════╗
║           🔴 CONNECT-4  🟡               ║
║     Player 1 (🔴)  vs  AI (🟡)           ║
╠═══════════════════════════════════════════╣
║   1    2    3    4    5    6    7          ║
║  ▼    ▼    ▼    ▼    ▼    ▼    ▼         ║
║ [ ]  [ ]  [ ]  [ ]  [ ]  [ ]  [ ]        ║
║ [ ]  [ ]  [ ]  [ ]  [ ]  [ ]  [ ]        ║
║ [ ]  [ ]  [🔴] [ ]  [ ]  [ ]  [ ]        ║
║ [ ]  [🟡] [🔴] [🟡] [ ]  [ ]  [ ]        ║
║ [🔴] [🟡] [🟡] [🔴] [🟡] [ ]  [ ]        ║
║ [🔴] [🔴] [🟡] [🟡] [🔴] [🟡] [ ]        ║
╠═══════════════════════════════════════════╣
║  🤖 AI Thinking...  Depth: 8  ⏱️ 0.3s   ║
║  ► Click a column to drop your piece     ║
╚═══════════════════════════════════════════╝
```

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎮 Game Modes
- 👥 **Player vs Player** — local 2-player
- 🤖 **Player vs AI** — challenge the computer
- 🤖🤖 **AI vs AI** — watch two AIs battle
- 🔄 **Restart** anytime with one click

</td>
<td width="50%">

### 🧠 AI Intelligence
- 🎚️ **3 Difficulty Levels** — Easy / Medium / Hard
- 🔢 **Configurable search depth** (1–10)
- ⚡ **Alpha-Beta Pruning** for real-time response
- 📊 **Heuristic board evaluation** function

</td>
</tr>
<tr>
<td width="50%">

### 🎨 UI & Experience
- 🖼️ Clean **Java Swing** graphical interface
- 🔴🟡 Animated disc **drop animation**
- 🏆 **Win highlight** — glowing winning 4 cells
- 📢 Game status messages & turn indicator

</td>
<td width="50%">

### 📊 Game Stats
- 🏆 Win / Loss / Draw **scoreboard**
- ⏱️ **AI thinking time** displayed
- 📋 Move **history log**
- 🔁 Session stats across multiple rounds

</td>
</tr>
</table>

---

## 📁 Project Structure

```
♟️ connect-4/
│
├── 📄 Main.java                   ← Entry point — launches the game
│
├── 🎮 game/
│   ├── Board.java                 ← 7×6 grid logic, drop, check win
│   ├── Game.java                  ← Game state, turn management
│   ├── Player.java                ← Player model (Human / AI)
│   └── GameMode.java              ← PvP / PvAI / AIvAI enum
│
├── 🧠 ai/
│   ├── AIPlayer.java              ← AI controller & move selection
│   ├── Minimax.java               ← Minimax algorithm core
│   ├── AlphaBeta.java             ← Alpha-Beta pruning optimizer
│   └── Evaluator.java             ← Board heuristic scoring engine
│
├── 🎨 ui/
│   ├── GameWindow.java            ← Main JFrame window
│   ├── BoardPanel.java            ← Board rendering & click handler
│   ├── ControlPanel.java          ← Buttons, mode selector, stats
│   └── AnimationEngine.java       ← Disc drop animation thread
│
├── ⚙️ config/
│   └── GameConfig.java            ← Constants (rows, cols, depth, colors)
│
└── 📘 README.md                   ← You are here
```

---

## 🚀 Getting Started

### Prerequisites

- **Java 17+** installed ([Download JDK](https://www.oracle.com/java/technologies/downloads/))
- Any Java IDE: **IntelliJ IDEA**, **Eclipse**, or **VS Code**

### Run via Terminal

```bash
# 1️⃣  Clone the repository
git clone https://github.com/<your-username>/connect-4.git
cd connect-4

# 2️⃣  Compile all Java files
javac -d out src/**/*.java

# 3️⃣  Run the game
java -cp out Main
```

### Run via IntelliJ IDEA

```
1. File → Open → select the connect-4 folder
2. Mark src/ as Sources Root
3. Open Main.java
4. Click ▶ Run (Shift + F10)
```

---

## 🤖 AI Difficulty Levels

| Level | Search Depth | Avg Response | Strength |
|-------|-------------|--------------|----------|
| 🟢 **Easy** | 2 | < 10ms | Makes occasional mistakes |
| 🟡 **Medium** | 5 | < 80ms | Solid strategic play |
| 🔴 **Hard** | 8 | < 400ms | Near-perfect — hard to beat |
| ☠️ **Insane** | 10 | < 2s | Virtually unbeatable |

---

## 🔬 Algorithm Deep Dive

### How Minimax Works in Connect-4

```
Depth 0 (AI turn):  Evaluate all 7 possible columns
Depth 1 (Human):    For each → evaluate 7 human responses
Depth 2 (AI):       For each → evaluate 7 AI counter-moves
...
Depth 8:            ~5.7 million board states explored

AI picks the column leading to the MAXIMUM score
assuming human always picks the MINIMUM score path
```

### Alpha-Beta Pruning Impact

```
Without pruning  →  b^d  =  7^8  =  5,764,801 nodes
With pruning     →  b^(d/2) ≈  7^4  =    2,401 nodes  ✂️ 99.96% reduction
```

### Heuristic Scoring Window

```java
// Evaluate every window of 4 consecutive cells
for every row, col, diagonal {
    int[] window = getWindow(board, row, col, direction);
    score += evaluateWindow(window, AI_PIECE);
}

// Window scoring:
if (aiCount == 4)              return +100_000;  // WIN
if (aiCount == 3 && empty==1)  return +900;
if (aiCount == 2 && empty==2)  return +100;
if (humanCount == 3 && empty==1) return -900;    // BLOCK
```

---

## 🛠️ Tech Stack

<div align="center">

| Technology | Role |
|------------|------|
| ![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat&logo=openjdk&logoColor=white) | Core language — game logic, AI, UI |
| ![Swing](https://img.shields.io/badge/Java_Swing-3498db?style=flat&logo=java&logoColor=white) | GUI framework — window, panels, events |
| ![AWT](https://img.shields.io/badge/Java_AWT-9b59b6?style=flat&logo=java&logoColor=white) | Graphics2D — board rendering, animation |
| ![Minimax](https://img.shields.io/badge/Minimax-e74c3c?style=flat&logo=thealgorithms&logoColor=white) | AI decision-making algorithm |
| ![Alpha-Beta](https://img.shields.io/badge/Alpha--Beta_Pruning-2ecc71?style=flat&logo=buffer&logoColor=white) | Search tree optimization |
| ![OOP](https://img.shields.io/badge/OOP_Design-F7B731?style=flat&logo=java&logoColor=white) | Clean MVC architecture |

</div>

---

## 🗺️ Roadmap

- [x] Core 7×6 game board logic
- [x] Win detection (horizontal, vertical, diagonal)
- [x] Minimax algorithm
- [x] Alpha-Beta pruning
- [x] Heuristic board evaluation
- [x] Java Swing GUI
- [x] Animated disc drop
- [x] 3 difficulty levels
- [x] Score tracking
- [ ] 🔜 Online multiplayer (Socket.java)
- [ ] 🔜 Move undo / redo
- [ ] 🔜 Game replay viewer
- [ ] 🔜 Opening book (precomputed best moves)
- [ ] 🔜 Monte Carlo Tree Search (MCTS) mode

---

## 🤝 Contributing

```bash
# 1. Fork the project
# 2. Create your feature branch
git checkout -b feature/BetterAI

# 3. Commit your changes
git commit -m "♟️ Improve heuristic scoring for center control"

# 4. Push & open a Pull Request
git push origin feature/BetterAI
```

---

## 📄 License

Distributed under the **MIT License** — free to use, learn from, and build upon.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,9,3&height=130&section=footer&animation=twinkling"/>

**♟️ Think deeper. Play smarter. Connect four.**

<br/>

⭐ **Star this repo** if the AI beat you!

<br/>

`#java` `#connect4` `#minimax` `#alpha-beta` `#game-ai` `#swing` `#algorithms` `#open-source`

</div>
