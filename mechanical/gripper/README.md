# Gripper

Two-finger gripper driven by a spur gear, and the adapter that joins it to the arm.

**Onshape source (adapter):** [Gripper 1 Adapter](https://cad.onshape.com/documents/fd2246699e2062eac7f102be/w/b1e8f99c59449671e95bb58e/e/12712cda1ed069724ee1122c) (needs an Onshape account with access)

## Files

| File | What it is |
|---|---|
| [Gripper Adapter.zip](<Gripper Adapter.zip>) | Adapter between arm and gripper, 38 x 32.5 x 73 mm. Same size and volume as the Onshape model on 30 Dec 2026 |
| [Printing Parts.zip](<Printing Parts.zip>) | Parts prepared for printing, with M3 screw and insert models. Its base plate differs, see below |
| [Gripper Assembly.zip](<Gripper Assembly.zip>) | Parts exported from the gripper assembly. **Use these** |
| [gripper v1 parts.zip](<gripper v1 parts.zip>) | Version 1 parts and construction surfaces |
| [gripper.zip](gripper.zip) | Fingers, rail base and spur gear only |
| [Robotic Gripper.pdf](<Robotic Gripper.pdf>) | Technical drawing |
| [gripper technical drawing.pdf](<gripper technical drawing.pdf>) | Later export of the same drawing |

## Gripper parts

| Part | Size (mm) |
|---|---|
| gripper_base_plate | 54 x 34 x 32 |
| gripper_rail_base | 60 x 11 x 40 |
| gripper_finger (2 needed) | 37 x 44 x 34.5 |
| gripper_spur_gear | 18 x 18 x 4 |
| angle_sensor_holder_wrist | 24 x 38 x 9 |

## Which file to use

**Use [Gripper Assembly.zip](<Gripper Assembly.zip>) for the gripper parts and [Gripper Adapter.zip](<Gripper Adapter.zip>) for the adapter.** Their part volumes match the Onshape models.

The base plate is the only part that differs between the zips. The outside size is the same, but the volume is not:

| Zip | Base plate volume | Matches the Onshape arm assembly |
|---|---|---|
| Gripper Assembly, gripper v1 parts | 20.2 cm³ | Yes |
| Printing Parts | 29.2 cm³ | No |
