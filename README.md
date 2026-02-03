# Java Multiplayer Snake

Classic Snake game reimagined with a local multiplayer twist, built entirely in Java.

## Key Features

- **Local Multiplayer Mode:** Go head-to-head with a friend on the same keyboard! Player 1 uses the `Arrow Keys` while Player 2 uses `W, A, S, D` to navigate. First one to collide loses.
- **Single Player Mode:** The classic survival experience. Eat the targets to grow your snake and aim for the high score without hitting the walls or yourself.
- **Hybrid UI Architecture:** 
  - **Menus & Registration:** Utilizes **JavaFX** (with FXML and JFoenix Material Design components) to provide a modern, responsive pre-game interface for user selection and login.
  - **Game Engine:** Seamlessly transitions into a custom **Java Swing / AWT** rendering loop (`JFrame`, `Graphics`, `JPanel`) for high-performance, frame-by-frame 2D game execution.
- **Custom Game Loop:** Uses `javax.swing.Timer` and custom event listeners (`KeyListener`, `ActionListener`) to manage game state, collision detection, and user inputs smoothly.

##️ Technology Stack

- **Language:** Java
- **UI Frameworks:** JavaFX (Menus/Views), Java Swing & AWT (Core Game Rendering)
- **Libraries:** JFoenix (Material Design UI components for JavaFX)
- **Build System:** Apache Ant (NetBeans project structure)

## How to Play

### Controls
- **Player 1:** `Up`, `Down`, `Left`, `Right` Arrows
- **Player 2:** `W`, `A`, `S`, `D` Keys
- **Restart Game:** `Spacebar`

### Objective
Navigate your snake to eat the food (red dots) appearing on the screen. Each food consumed increases your score and length. Avoid hitting your own body or your opponent's body!

## Getting Started

### Prerequisites
- **Java Development Kit (JDK):** Version 8 or higher (Ensure JavaFX is included or configured in your JDK, e.g., Oracle JDK 8, or OpenJDK with OpenJFX).
- **Apache Ant:** For building the project from the command line, or an IDE like Apache NetBeans.

### Build & Run

**Using an IDE (Recommended):**
1. Clone the repository.
2. Open the project folder in **Apache NetBeans** (or import the Ant project into IntelliJ IDEA / Eclipse).
3. The IDE will automatically resolve the `nbproject` configurations.
4. Click **Run** to launch the application.

**Using Command Line (Ant):**
1. Clone the repository and navigate to the root directory.
2. Compile and run the project using Ant:
   ```bash
   ant run
   ```

## About This Project

This application serves as a practical showcase of combining different Java UI toolkits. It demonstrates how to handle multithreaded GUI operations, real-time keyboard event polling, and basic 2D game physics (collision detection, array-based coordinate tracking) in a clean, object-oriented manner.
