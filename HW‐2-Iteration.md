## Part D Non-trivial steps identification
| Use Case ID | Step Number | Description | Background Processes (Object Creation / Association / Modification) |
|-----------------|----------------|-----------------|--------------------------------------------------------------------------|
| UC1             | 1              | Player starts moving using WASD keys | Object Associations: Link keyboard input to player movement logic. <br> Object Modifications: Update the player's position object. <br> Background: Input event listener triggers movement function. |
| UC1             | 2a             | Player moves into a wall | Object Associations: Collision detection checks wall associations. <br> Object Modifications: No position change; collision event triggers sound. <br> Background: Physics/collision engine blocks movement. |
| UC1             | 2b             | Player moves through open path | Object Modifications: Update player’s position. <br> Background: Valid movement triggers the coordinate change in the game world. |
| UC2             | 3              | Player turns on flashlight | Object Creation: Instantiate flashlight beam. <br> Object Associations: Attach beam to player’s position/direction. <br> Object Modifications: Light up nearby tiles. <br> Background: Raycasting or area illumination logic. |
| UC2             | 4a             | Enemy within flashlight becomes visible | Object Modifications: Enemy visibility toggled on. <br> Object Associations: Activate enemy AI logic. <br> Background: Visibility detection activates rendering and AI. |
| UC2             | 4b             | No enemies in flashlight range | Object Modifications: Maintain hidden state of enemies. <br> Background: Visibility logic confirms no intersecting objects, and maintains the current state. |

## Part E Usecase Realization

![PartE_SequenceDiagram](https://github.com/user-attachments/assets/748b371f-285f-4507-a3a7-8e3b212619e4)

## Part F Design Class Diagram

![Partf](https://github.com/user-attachments/assets/5856e7a9-6b3b-422c-88b2-8e31a7740e85)

## Part G Testing

# Use Case - Enemy within flashlight becomes visible

# Scenarios for Enemy Interaction with Flashlight

## Scenario 1: Enemy in Flashlight Radius
**Input:**
- Flashlight is ON and pointing at an enemy.
- Enemy is within the flashlight’s radius.

![Screenshot 2025-04-16 165934](https://github.com/user-attachments/assets/7dead749-5764-4e6a-b976-a6ca204287eb)

**Expected Output:**
- Enemy visibility status: `true`.
- Enemy AI activates (starts chasing the player).

---

## Scenario 2: Enemy Outside Flashlight Radius
**Input:**
- Flashlight is ON, but the enemy is outside its radius.

![Screenshot 2025-04-16 164930](https://github.com/user-attachments/assets/e1a9be2e-df53-471b-b26d-e788b321f4b4)

**Expected Output:**
- Enemy visibility status: `false`.
- Enemy AI remains inactive.

## Scenario 3: Defeat Visible Enemy and Increment Kill Counter

## Preconditions:
- Flashlight is ON and illuminating an enemy.
- Enemy is visible (AI is active).
- Player has a weapon equipped.

---

## Test Steps & Validation

## 1. Player Shoots Visible Enemy

**Input:**
- Player presses fire button while aiming at illuminated enemy.
- Weapon projectile hits enemy.

**Expected Output:**
 Enemy health drops to 0 (or below).  
 Enemy:  
  - Plays death animation.  
  - Disappears from maze.  
  - Triggers `onDefeated()` event.  
 Kill counter increases by +1 (e.g., 3 → 4).  
 UI updates:  
  - Kill counter displays new value.  

![Screenshot 2025-04-16 170426](https://github.com/user-attachments/assets/436e4be5-ea11-49a4-a2a8-72c08cd27cae)


