# FET-robotic-arm
### Project Overview
A robotic arm that autonomously picks and places magnetic word blocks to rearrange “FACULTY OF ENGINEERING &amp; TECHNOLOGY” and “SUNWAY UNIVERSITY” on a multi-level platform.

### Concept
Each word is a separate magnetic block. The arm picks up one block at a time with a two-finger gripper, carries it to its place on the platform and releases it. It repeats this until the words are in the right order.

### Features
- Four servo-driven joints: base, shoulder, elbow and wrist
- Rotating base with space inside for the electronics
- Two-finger gripper driven by a spur gear
- Magnetic word blocks on a multi-level platform
- Separate base, arm and gripper parts that can be made and replaced on their own

### Flow
1. Select the next word block to move
2. Move the arm to the block
3. Close the gripper to pick it up
4. Lift the block and move it to its new place on the platform
5. Open the gripper to release it
6. Repeat until all the words are in order

### Mechanical Design
| Section | What it does |
|---|---|
| [Base](mechanical/base) | Houses the electronics and turns the whole arm |
| [Robotic arm](<mechanical/robotic arm>) | Forearm, arm and arm head, plus the full assembly |
| [Gripper](mechanical/gripper) | Holds the word blocks, and joins to the arm with an adapter |
| [Platform](mechanical/platform) | Artwork for the word blocks |

### Electrical Wiring
Servos in the CAD model:

| Joint | Servo | Quantity |
|---|---|---|
| Base | Standard size | 1 |
| Shoulder | Standard size | 1 |
| Elbow | Standard size | 1 |
| Wrist | MG90S micro servo | 1 |

The circuit board sits on four standoffs inside the base.

To be added in [electrical](electrical): gripper motor, controller board, power supply and wiring diagram.

### Software
To be added in [software](software): control code, setup steps and how to run the arm.

### Tools / Software used
- Onshape: 3D models, assemblies and technical drawings
- GitHub: file storage and version history

### Documentation
- [Mechanical Design](mechanical)
- [Electrical System](electrical)
- [Software](software)
