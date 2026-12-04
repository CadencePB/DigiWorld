# DigiWorld Simulator — Digivice Edition

**CS 142: Computer Science II (Java) — Final Programming Project (Milestone 5)**

**Authors:** \[Add Your Name / Group Members Here\]

## Overview

**DigiWorld Simulator** is a Virtual Pet–inspired grid ecosystem built in Java Swing. Set on a `10 × 12` toroidal grid divided into **File Island** (Vaccine habitat) and **Server Continent** (Virus habitat), three Digimon factions—**Agumon** (Vaccine), **Guilmon** (Virus), and **Renamon** (Data)—move, absorb ambient data, battle using a type-advantage triangle (`Vaccine > Virus > Data > Vaccine`), and Digivolve across three stages (**Rookie → Champion → Ultimate**).

Before launching the simulation, the user configures their partner Digimon by completing a 6-question personality quiz to unlock one of **8 DigiDestined Crests**, each granting a unique passive ability on the grid and dynamically transforming the color of the Digivice shell.

## How to Compile and Run

### Requirements

* **Java Development Kit (JDK)** 11 or higher (standard Java libraries only—no external dependencies).

* Ensure all `.java` source files and media assets (9 evolution sprites and 2 `.wav` audio files) are located in the project root directory (or `src/`).

### Running from an IDE (IntelliJ IDEA / Eclipse / VS Code)

1. Open the project folder in your IDE.

2. Locate **`DigimonMain.java`** (the main entry point).

3. Run `DigimonMain.main(String[] args)`.

### Running from the Command Line

```
# Compile all Java files
javac *.java

# Launch the simulator
java DigimonMain

```



## Digivice Controls & Interface

### 1. Crest Quiz Window (`CrestQuizGUI`)

* **DigiDestined Name (`JTextField`):** Enter your name on the welcome screen.

* **START QUIZ / NEXT QUESTION / REVEAL CREST:** Step through 6 scenario questions using `JRadioButton` options.

* **LOAD SAVED:** Skip the quiz and load a previously saved simulation parameter file directly into the Digivice.

* **SAVE PARAMS:** Save your newly unlocked Crest parameters to a `.txt` file before launching.

* **LAUNCH DIGIWORLD:** Opens the animated Digivice simulation with your partner Agumon.

### 2. Digivice Simulation Window (`DigimonGUI`)

* **Left Circular Button (`PLAY` / `PAUSE`):** Starts or pauses the automatic Swing `Timer` animation (`380 ms` per turn) along with the looping background music (`bgm.wav`).

* **Top-Right Oval Button (`STEP`):** Pauses automatic playback and advances the simulation by exactly one turn for close inspection.

* **Bottom-Right Oval Button (`RESET`):** Resets the grid to turn `0` while preserving the active Crest and Digivice color theme.

* **Top Utility Bar:**

  * **`SAVE`:** Opens a file chooser to save the current Crest ID and grid dimensions to a `.txt` file.

  * **`LOAD`:** Opens a saved `.txt` file, resets the board with those parameters, and updates the Digivice shell color automatically.

  * **`SFX: ON` / `SFX: OFF`:** Mutes or unmutes background music and Digimon Analyzer victory sound effects.

* **Bottom LCD Status Bar:** Displays real-time Virtual Pet stats for your partner Digimon (`TURN`, `STAGE`, `DATA`, `WINS`, and `MISTAKES`).

* **Digimon Analyzer Victory Screen:** Automatically pauses the simulation when only one faction remains, plays `analyzer.wav`, and displays the winning evolution's pixel art portrait and simulation summary.

## Architecture & Inheritance Hierarchy

The project follows a clean **Model–View** separation (`DigiWorld` contains zero Swing code) and implements a **3-level, 7-class** inheritance hierarchy:

```
Digimon (abstract)
├── DigimonVaccine (abstract) ──▶ Agumon  (Agumon → Greymon → MetalGreymon)
├── DigimonVirus (abstract)   ──▶ Guilmon (Guilmon → Growlmon → WarGrowlmon)
└── DigimonData (abstract)    ──▶ Renamon (Renamon → Kyubimon → Taomon)

```

## Extra Credit Features Implemented

1. **JavaDoc API Documentation (+2 pts):**

   * Complete `/** ... */` JavaDoc comments (`@author`, `@param`, `@return`) across all classes and public methods.

   * Generated HTML API is available in the `docs/` folder (open `docs/index.html` in any web browser).

2. **Graphical User Input Controls (+2 pts):**

   * `CrestQuizGUI` replaces console input with a Digivice-styled Swing interface featuring `JTextField`, `JRadioButton`, `ButtonGroup`, and `JButton` controls.

3. **Save & Load Persistence (+2 pts):**

   * `SaveManager` persists simulation parameters (Crest ID and grid dimensions) using `File`, `PrintStream`, `Scanner`, and `try-with-resources` with safe `FileNotFoundException` handling.

   * Accessible from both `CrestQuizGUI` and `DigimonGUI` via `JFileChooser`.

4. **Additional Polish (Audio & Dynamic Digivice UI):**

   * Native Java Sound API (`SoundPlayer`) for looping background music (`bgm.wav`) and victory sound effects (`analyzer.wav`) with mute support.

   * Custom `Graphics2D` Digivice casing that dynamically changes color to match all 8 DigiDestined Crests.

## Required Media Assets

| Category | Expected File Names (Root or `src/`) | 
| ----- | ----- | 
| **Vaccine Sprites** | `agumon`, `greymon`, `metalgreymon` (`.png` / `.jpg`) | 
| **Virus Sprites** | `guilmon`, `growlmon`, `wargrowlmon` (`.png` / `.jpg`) | 
| **Data Sprites** | `renamon`, `kyubimon`, `taomon` (`.png` / `.jpg`) | 
| **Audio Files** | `bgm.wav`, `analyzer.wav` (16-bit PCM `.wav`) | 

