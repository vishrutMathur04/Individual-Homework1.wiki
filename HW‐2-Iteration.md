## Part D
| Use Case ID | Step Number | Description | Background Processes (Object Creation / Association / Modification) |
|-----------------|----------------|-----------------|--------------------------------------------------------------------------|
| UC1             | 1              | Player starts moving using WASD keys | Object Associations: Link keyboard input to player movement logic. <br> Object Modifications: Update the player's position object. <br> Background: Input event listener triggers movement function. |
| UC1             | 2a             | Player moves into a wall | Object Associations: Collision detection checks wall associations. <br> Object Modifications: No position change; collision event triggers sound. <br> Background: Physics/collision engine blocks movement. |
| UC1             | 2b             | Player moves through open path | Object Modifications: Update player’s position. <br> Background: Valid movement triggers the coordinate change in the game world. |
| UC2             | 3              | Player turns on flashlight | Object Creation: Instantiate flashlight beam. <br> Object Associations: Attach beam to player’s position/direction. <br> Object Modifications: Light up nearby tiles. <br> Background: Raycasting or area illumination logic. |
| UC2             | 4a             | Enemy within flashlight becomes visible | Object Modifications: Enemy visibility toggled on. <br> Object Associations: Activate enemy AI logic. <br> Background: Visibility detection activates rendering and AI. |
| UC2             | 4b             | No enemies in flashlight range | Object Modifications: Maintain hidden state of enemies. <br> Background: Visibility logic confirms no intersecting objects, and maintains the current state. |

## Part E

![PartE_SequenceDiagram](https://github.com/user-attachments/assets/748b371f-285f-4507-a3a7-8e3b212619e4)

## Part F

![Partf](https://github.com/user-attachments/assets/5856e7a9-6b3b-422c-88b2-8e31a7740e85)

## Part G

# Use Case - Enemy within flashlight becomes visible

# Scenarios for Enemy Interaction with Flashlight

## Scenario 1: Enemy in Flashlight Radius
**Input:**
- Flashlight is ON and pointing at an enemy.
- Enemy is within the flashlight’s radius.

**Expected Output:**
- Enemy visibility status: `true`.
- Enemy AI activates (starts chasing the player).

---

## Scenario 2: Enemy Outside Flashlight Radius
**Input:**
- Flashlight is ON, but the enemy is outside its radius.

**Expected Output:**
- Enemy visibility status: `false`.
- Enemy AI remains inactive.


