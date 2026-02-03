# Java Multiplayer Snake

[![Language](https://img.shields.io/badge/Language-Java%208%2B-ED8B00.svg?style=flat-square&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![UI](https://img.shields.io/badge/GUI-JavaFX%20%7C%20Swing%20%7C%20AWT-blue.svg?style=flat-square)]()
[![Libraries](https://img.shields.io/badge/UI%20Library-JFoenix%20Material%20Design-orange.svg?style=flat-square)]()
[![Build](https://img.shields.io/badge/Build%20System-Apache%20Ant-C41D3B.svg?style=flat-square&logo=apacheant&logoColor=white)](https://ant.apache.org/)
[![Status](https://img.shields.io/badge/Status-Educational%20%2F%20Legacy%20Archived-lightgrey.svg?style=flat-square)]()

A retro-style 2D arcade Snake game featuring local two-player head-to-head multiplayer, developed entirely in **Java**. The application showcases a unique hybrid graphical user interface that transitions between a modern **JavaFX** interface for menus and user registration and a custom **Java Swing / AWT** frame loop for high-performance 2D sprite rendering.

---

> [!NOTE]
> **Educational & Historical Legacy Project.**  
> Developed during secondary school / early computer science education. Preserved in its original state for historical and portfolio progression purposes.

---

## Key Features

- **Local 1v1 Multiplayer:** Head-to-head competition on a single shared keyboard. Player 1 navigates with Arrow keys, while Player 2 controls via WASD. The first player to collide with an obstacle, wall, or snake body loses.
- **Classic Single-Player Mode:** Traditional endurance gameplay where consuming food increments length and velocity, challenging the player to survive without collision.
- **Hybrid GUI Architecture:**
  - **Menu & Registration:** Uses **JavaFX** with FXML layouts and **JFoenix** Material Design components for user registration, audio controls, and profile selection.
  - **Game Canvas:** Transitions into an optimized **Java Swing / AWT** (`JFrame`, `JPanel`, `Graphics`) rendering loop to eliminate frame-rate stutter during real-time gameplay.
- **Deterministic 2D Collision Physics:** Array-based discrete coordinate tracking with boundary detection and self-intersection checks executed at fixed intervals via `javax.swing.Timer`.

---

## Game Controls & Objective

### Controls

| Action | Player 1 | Player 2 |
|---|---|---|
| **Up** | `Up Arrow` | `W` |
| **Down** | `Down Arrow` | `S` |
| **Left** | `Left Arrow` | `A` |
| **Right** | `Right Arrow` | `D` |
| **Restart Game** | `Spacebar` | `Spacebar` |

### Objective
Guide your snake across the grid to consume food items (apples). Each meal increases your current score and snake length. Avoid running into boundaries, your own tail, or the opponent's body segments.

---

## Technical Stack & Architecture

- **Language:** Java (JDK 8 or higher).
- **Presentation Layer:**
  - JavaFX (FXML scene graphs, CSS styling).
  - JFoenix 8.0.10 (Material Design widgets).
  - Java Swing & Abstract Window Toolkit (AWT).
- **Concurrency & Timing:** `javax.swing.Timer` executing the fixed-timestep rendering and physics tick.
- **Build System:** Apache Ant (standard NetBeans project structure with `build.xml`).

---

## Getting Started

### Prerequisites
- **Java Development Kit (JDK):** Version 8 (Oracle JDK 8 includes JavaFX out-of-the-box), or modern OpenJDK with OpenJFX modules.
- **Apache Ant** (or an IDE such as Apache NetBeans, IntelliJ IDEA, or Eclipse).

### Running via an IDE (Recommended)
1. Clone the repository:
   ```bash
   git clone https://github.com/FerrarioChristian/java-multiplayer-snake.git
   ```
2. Open the directory in **Apache NetBeans** or import as an Ant project in **IntelliJ IDEA**.
3. Select the project and press **Run**.

### Running via Command Line (Ant)
```bash
cd java-multiplayer-snake
ant run
```