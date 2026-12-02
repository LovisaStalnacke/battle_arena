# Battle Arena Elements

A turn-based console battle game developed in Java, where players choose a character with unique abilities and fight against a computer-controlled opponent.

> **Note:** This repository is a personal fork of a group project originally developed by Laura Qüesta, Karolina Huang, and Lovisa Stålnacke.
> I am actively expanding this version on my own to explore new Java concepts and build additional features.

![Status](https://img.shields.io/badge/Status-In%20development-green)

## Features

* **Custom Alias:** Enter your own battle alias or play with a default name.
* **Unique Characters:** Choose from different characters, each with unique HP, damage ranges, and special abilities.
* **Turn-Based Combat:** Fight against a computer opponent using standard attacks or special abilities.
* **Match History:** View previous matches, rounds played, and winners directly in the console.
* **Persistent Server Logging:** Match results are sent via TCP sockets to a local server and logged to a file (`server.txt`).

## Tech Stack & Architecture

* **Language:** Java (JDK 17+)
* **Networking:** Java Sockets (`ServerSocket` & `Socket`) for client-server communication
* **File I/O:** Java NIO (`java.nio.file`) for persistent match logging
* **Design Principles:** Object-Oriented Programming (OOP) with clear separation of concerns across packages

### Project Structure
```text
src/
├── characters/   # Character superclass, subclasses, and special abilities
├── console/      # UI formatting, menus, and ANSI color output
├── game/         # Core battle loop, turn logic, and match results
├── main/         # Application entry point
├── models/       # Data models (e.g., User)
├── network/      # TCP Client and Server implementation
├── services/     # Business logic for characters, users, and AI opponent
├── test/         # JUnit tests to verify battle calculations
└── utils/        # Helper utilities (countdowns, sound effects)
```

## Key Learnings & Technical Highlights

During the development of this project, our team focused on writing clean, modular, and maintainable code. Key takeaways include:

* **Object-Oriented Design:** Applying inheritance and polymorphism to handle different character types and special abilities cleanly without repetitive conditional logic.
* **Separation of Concerns:** Decoupling the console UI (`ConsolePrinter`) from the core game mechanics (`Battle`, `BattleManager`) to keep the codebase structured and easy to navigate.
* **Client-Server Communication:** Implementing a TCP socket connection between the game client and a standalone server to handle data persistence outside the main application lifecycle.
* **Team Collaboration:** Managing version control, code reviews, and merging features collaboratively using Git and GitHub.

## Personal Roadmap & Planned Improvements

Building upon the original group project, I am currently working on implementing the following features:

- [ ] **Networked Multiplayer (PvP):** Expand the client-server architecture to support two-player battles over the network.
- [ ] **Leaderboards & Statistics:** Leverage the centrally stored match data on the server to calculate win rates and display a leaderboard.
- [ ] **Scalable Character Configuration:** Add more playable characters and centralize their base stats using Java `Enum`s.
- [ ] **Advanced Combat Mechanics:** Introduce dynamic battle mechanics such as *Critical Hits* or a *Dodge* chance at low HP.
- [ ] **Sequential Default Naming:** Upgrade the fallback naming system with an auto-incrementing counter (e.g., `Gamer 1`, `Gamer 2`).

## Prerequisites

* **Java Development Kit (JDK):** Version 17 or higher recommended.
* **IDE:** IntelliJ IDEA installed on Windows.

## How to Run in Windows (IntelliJ IDEA)

### 1. Open the Project
1. Clone or download the repository to your computer.
2. Open **IntelliJ IDEA**, select **File > Open**, and choose the project folder.
3. Wait for IntelliJ to index the files and configure the JDK.

### 2. Start the Server (Optional, for saving results)
1. In the **Project** panel, navigate to `src/network/Server.java`.
2. Right-click on `Server.java` and select **Run 'Server.main()'**.
3. Verify that `Server connected on port 5000` appears in the console. *(Note: The game is still playable without the server running, though results will not be saved to `server.txt`).*

### 3. Start the Game
1. Navigate to `src/main/Main.java`.
2. Right-click on `Main.java` and select **Run 'Main.main()'**.
3. Click inside the **Run** console window at the bottom of IntelliJ to interact with the game.

## Contributors

* [Laura Qüesta](https://github.com/Alfajorcita)
* [Karolina Huang](https://github.com/karolinarh)
* [Lovisa Stålnacke](https://github.com/LovisaStalnacke)
