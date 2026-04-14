# 🧠 Smart Path Pro — Intelligent Agent Game

## 📌 Overview

**Smart Path Pro** is an interactive web-based game that demonstrates the concept of **Intelligent Agents** in Artificial Intelligence.

The player controls an agent 🤖 navigating a grid environment filled with:

* Obstacles 🚧
* Rewards 💎
* Boosts ⚡
* A final goal 🏁

The game also includes an **AI-powered agent** that uses the **A* (A-Star) algorithm** to automatically find the optimal path.

---

## 🎯 Learning Objective

This game is designed to illustrate key AI concepts:

* Intelligent Agents
* Search Algorithms
* Pathfinding (A*)
* Decision Making
* Environment Interaction

---

## 🕹️ Game Features

### 👤 Player Mode

* Move the agent manually using:

  * Arrow keys ⬆⬇⬅➡
  * or W A S D
* Collect coins for extra score
* Avoid obstacles
* Reach the goal before time or moves run out

### 🤖 AI Mode

* **AI Step** → performs one step using A*
* **AI Solve** → automatically solves the level
* Visual path highlighting

---

## 🧩 Game Mechanics

| Element  | Description                        |
| -------- | ---------------------------------- |
| 🤖 Agent | The player or AI-controlled entity |
| 🏁 Goal  | Destination to reach               |
| 🚧 Walls | Obstacles that block movement      |
| 💎 Coins | Increase score (+20 points)        |
| ⚡ Boosts | Increase remaining moves           |

---

## 🧠 AI Concept Used

### A* Algorithm

The AI agent uses the **A* search algorithm**, which:

* Finds the shortest path from start to goal
* Uses a heuristic function (Manhattan distance)
* Balances cost + estimated distance

```text
f(n) = g(n) + h(n)
```

Where:

* g(n) = cost from start
* h(n) = estimated cost to goal

---

## 🎮 Levels System

* Total Levels: **10**
* Difficulty increases gradually:

  * Larger grid
  * More obstacles
  * More collectibles
  * Less margin for error

---

## 🏆 Scoring System

* +20 points per coin 💎
* Bonus based on:

  * Remaining moves
  * Remaining time

---

## ⚙️ Technologies Used

* HTML5
* CSS3
* JavaScript (Vanilla JS)

---

## 🌐 How to Play

1. Open the game link
2. Press movement keys or use buttons
3. Try to reach the goal
4. Or let the AI solve it!

---

## 🚀 Deployment

This game can be hosted using:

* GitHub Pages
* Netlify
* Vercel

---

## 📚 Academic Context

This project was developed as part of an **Artificial Intelligence course**.

It demonstrates how:

* Intelligent agents perceive environments
* Make decisions
* Use search algorithms to solve problems

---

## 👩‍💻 Author

Student Project — AI Course

---

## ⭐ Bonus Idea (Optional Enhancement)

* Add rule-based system (Expert System layer)
* Add multiple AI strategies (BFS, DFS)
* Add enemies or dynamic obstacles

---

## 🏁 Conclusion

Smart Path Pro is not just a game — it is a **practical simulation of intelligent agent behavior**, combining fun gameplay with real AI concepts.
