# Maze of Shadows

# Formulating Software Requirements

## Functional Requirements

| ID    | Description    | Priority |
|---|---|---|
| FR1   | Game must allow player to navigate through the maze and engage with enemies.    | 1    |
| FR2   | Game must allow player to collect items.    | 2    |

## Non-Functional Requirements

| ID    | Description    | Clarification    | Map to FR |
|---|---|---|---|
| NFR1   | Items must be visually distinct and easy to identify in the maze environment.    | Items should have unique visual designs (e.g., glowing, specific colors, or icons) to ensure players can easily distinguish them from the environment, even in low-light conditions.    | FR1    |
| NFR2   |Item collection must be responsive and provide immediate feedback to the player.    | When the player collects an item, the system should provide instant feedback (e.g., sound effects, visual cues, or inventory updates) to confirm the action and enhance the player's sense of accomplishment.    | FR1    |

## Constraints

- C1: Game must be completed by the end of the semester, with the first iteration due on March 24.
- C2: Game must be developed using Java and the Greenfoot framework.

---

# Part B: Usecase Model


### UC1: Player collects items
- **TUCBW:** The player finds and collects items such as keys, power-ups and health packs scattered throughout the maze.
- **TUCEW:** The player successfully collects the item, which may unlock new areas, provide temporary advantages, or restore health.

### UC2: Player engage with enemies
- **TUCBW:** The player encounters an enemy and must decide whether to fight, hide and flee.
- **TUCEW:** The player either defeats the enemy, escapes, or is caught and loses health or dies.

## Expanded Use Case

### UC1: Player Engage with Enemies

**Preconditions:** The game is in progress, and the player is navigating the maze. Enemies are present in the maze, and the player has the ability to fight, hide, or flee.

| Actor: Player    | System: Maze of Shadows |
|---|---|
| 1. **TUCBW:** The player uses the keyboard or controller to move through the maze while using a flashlight to reveal parts of the environment. 
| 2. The player chooses to fight, hide, or flee. |
|    | 2a. The system checks if the player has a weapon or ability to fight. |
|    | 2b. If the player loses the fight, the system reduces the player's health or ends the game. |
|    | 2c. If the player defeats the enemy, the system removes the enemy from the maze. |



**Postconditions:** If the player defeats the enemy, the enemy is removed from the maze, and the player continues.


## Requirement Usecase Traceability Matrix

| Functional Requirement | Use Cases |
|---|---|
| FR1    | UC1    |UC1 | UC1 | UC4 | UC5 | UC10
| FR2    | UC2    |UC2 | UC6 | UC8

---

![Use cases drawio](https://github.com/user-attachments/assets/12defa1a-920f-441f-ba6c-9e18146b70db)

# Part C: Domain Model

## Brainstorming Results

- **Health:** Player's health represented as a horizontal bar out of 100.
- **Gun:** Player can shoot using the spacebar, depending on the level.
- **FlashLight:** Limited vision, only in the facing direction.
- **Human Player:** Represented by a username.
- **Movement:** Player can move up, down, left, right within the maze.

## Domain Model UML Diagram

![Domain Model drawio](https://github.com/user-attachments/assets/c8d198e0-4804-43f6-84bb-06699eb8fa77)

