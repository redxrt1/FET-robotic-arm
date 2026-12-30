# Base

Holds the electronics and the first two servos, and carries the rest of the arm.

**Onshape source:** [Base](https://cad.onshape.com/documents/957d793dc448ca3b8326689e/w/f26c939b92428aef76ba0227/e/7f7ad68092707aec5ba212e9)

## Files

| File | What it is |
|---|---|
| [Robotic Arm Base.step](<Robotic Arm Base.step>) | Full base assembly, taken from the Onshape arm assembly on 30 Dec 2026 |
| [Robotic Arm Base.pdf](<Robotic Arm Base.pdf>) | Technical drawing, 5 sheets, Sep 2026 |
| [parts/](parts) | Each designed part as its own STEP file |
| [parts/reference hardware/](<parts/reference hardware>) | Models of bought-in hardware, for checking fit only |

## Designed parts

| Part | Size (mm) | Drawing sheet | Purpose |
|---|---|---|---|
| [Bottom Plate](<parts/Bottom Plate.step>) | 110 dia x 8 | 2 | Closes the housing and holds the circuit board |
| [Housing](parts/Housing.step) | 110 dia x 80 | 4 | Cylindrical body that holds the base servo |
| [Rotating Plate](<parts/Rotating Plate.step>) | 110 dia x 5 | 3 | Turns on the base servo |
| [Servo Bracket](<parts/Servo Bracket.step>) | 38 x 100 x 108 as positioned | 5 | Holds the next servo, above the rotating plate |

## Reference hardware

| Model | Quantity in base |
|---|---|
| [Servo Body](<parts/reference hardware/Servo Body.step>) | 2 |
| [Servo Output Shaft](<parts/reference hardware/Servo Output Shaft.step>) | 2 |
| [Servo Horn](<parts/reference hardware/Servo Horn.step>) | 1 |
| [PCB Standoff](<parts/reference hardware/PCB Standoff.step>) | 4 |

## Which file to use

**Use the STEP files here.** Their main dimensions match the PDF drawing.

The Onshape Base document holds a newer design that is not included here. Its housing is 100 mm tall and its bottom plate has mounting tabs.
