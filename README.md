# BJT H-Bridge Motor Driver

![Assembled PCB](images/assembled-pcb-angle.jpeg)

## Overview

An undergraduate electronics lab project implementing a discrete **BJT H-Bridge DC motor driver** designed in **Altium Designer** and soldered on a fabricated PCB. Switching opposite transistor pairs reverses voltage polarity across the DC motor terminals for forward and reverse rotation.

## Bill of Materials

| Designator | Part | Function |
|---|---|---|
| `Q1–Q4` | 4x BJT transistors (`2N2222A`, TO-18 package) | H-bridge high/low-side switches |
| `D1–D4` | 4x Flyback diodes | Clamp inductive kickback spikes across the motor |
| `R1–R6` | 6x Through-hole resistors | Base current limiting and biasing |
| `S1` | Slide / pushbutton switch | Direction switching input |
| `P1`, `P2` | 2-pin screw terminal blocks | DC power input and motor leads |

```text
      +V Supply
          |
     +----+----+
     |         |
    Q1        Q2
     |         |
     +--( M )--+
     |         |
    Q3        Q4
     |         |
     +----+----+
          |
         GND
```

- **Forward:** `Q1` and `Q4` ON (`Q2`, `Q3` OFF)
- **Reverse:** `Q2` and `Q3` ON (`Q1`, `Q4` OFF)
- **Off:** All four transistors OFF

## Design Files & Hardware Photos

- **Altium project:** Open [`altium/PCB_Project1.PrjPCB`](altium/PCB_Project1.PrjPCB) in **Altium Designer** to view the schematic ([`altium/Sheet1.SchDoc`](altium/Sheet1.SchDoc)) and PCB layout ([`altium/PCB1.PcbDoc`](altium/PCB1.PcbDoc)).
- **Bench test:** Wire the DC supply and DC motor to screw terminals `P1` and `P2`, then actuate `S1` to switch direction.

| PCB Layout | 3D View |
|---|---|
| ![PCB Layout](images/pcb-layout.png) | ![PCB 3D View](images/pcb-3d-view.png) |

![Assembled PCB Top View](images/assembled-pcb.jpeg)

## Repository Structure

```text
BJT-H-Bridge-Motor-Driver/
├── .gitignore
├── README.md
├── altium/
│   ├── PCB1.PcbDoc              # Altium PCB layout
│   ├── PCB_Project1.PrjPCB      # Altium project file
│   └── Sheet1.SchDoc            # Altium schematic
└── images/
    ├── assembled-pcb-angle.jpeg
    ├── assembled-pcb.jpeg
    ├── pcb-3d-view.png
    └── pcb-layout.png
```

## Contributors

- **Arghavan Memari**
- **Erfan Feghhi**
- **Alireza Montajab**
