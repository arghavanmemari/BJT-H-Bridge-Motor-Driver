# BJT H-Bridge Motor Driver

![Assembled PCB](images/assembled-pcb-angle.jpeg)

## Overview

A university electronics coursework project implementing a discrete **BJT H-Bridge DC motor driver** in **Altium Designer** and building the fabricated PCB prototype. The circuit reverses the polarity applied across a DC motor so it can run in forward or reverse directions.

## Main Components & Circuit Behavior

| Designator | Component | Purpose |
|---|---|---|
| `Q1–Q4` | 4x BJT transistors (`2N2222A` on `Q1`) | H-Bridge switching elements |
| `D1–D4` | 4x Flyback diodes | Protect transistors from inductive motor voltage spikes |
| `R1–R6` | 6x Resistors | Base current limiting and biasing |
| `S1` | Pushbutton switch | Direction / switching control |
| `P1`, `P2` | 2-pin screw terminals | DC power supply and motor connections |

Turning on opposite diagonal pairs of transistors directs current through the motor in one direction or the other:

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

- **Forward:** `Q1` + `Q4` ON (`Q2`, `Q3` OFF)
- **Reverse:** `Q2` + `Q3` ON (`Q1`, `Q4` OFF)
- **Stop:** All transistors OFF

## How to Open & Test

- **Design files (Altium Designer):** Open [altium/PCB_Project1.PrjPCB](altium/PCB_Project1.PrjPCB) in Altium Designer to inspect the schematic ([altium/Sheet1.SchDoc](altium/Sheet1.SchDoc)) and 2-layer PCB layout ([altium/PCB1.PcbDoc](altium/PCB1.PcbDoc)).
- **Hardware test:** Connect a DC supply and DC motor to the `P1` and `P2` screw terminals and toggle switch `S1` to verify bidirectional motor switching.

| PCB Layout | 3D View |
|---|---|
| ![PCB Layout](images/pcb-layout.png) | ![PCB 3D View](images/pcb-3d-view.png) |

![Manufactured PCB](images/assembled-pcb.jpeg)

## Folder Structure

```text
BJT-H-Bridge-Motor-Driver/
├── .gitignore
├── README.md
├── altium/
│   ├── README.md
│   ├── PCB1.PcbDoc              # Altium PCB layout
│   ├── PCB_Project1.PrjPCB      # Altium project file
│   └── Sheet1.SchDoc            # Altium schematic
└── images/
    ├── README.md
    ├── assembled-pcb-angle.jpeg
    ├── assembled-pcb.jpeg
    ├── pcb-3d-view.png
    └── pcb-layout.png
```

## Contributors

- **Arghavan Memari**
- **Erfan Feghhi**
- **Alireza Montajab**
