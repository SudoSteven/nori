# Nori

An expressive Arduino desk robot with a phone-screen face, servo lift arms, Bluetooth control, and a 3D-printable STL body.

> **Status:** Work in progress — hardware assembly, mechanical clearance tweaks, and firmware/UI integration underway.

---

## Overview

**Nori** is a compact desktop companion built around an Arduino microcontroller, a 2S2P 7.4V lithium-ion battery pack, dual buck regulation, motor/servo actuation, Bluetooth serial communication, and a smartphone display acting as Nori's face.

---

## Hardware & Bill of Materials

* **Controller & Comms:** Arduino board, HC-05 Bluetooth module (with a `1 kΩ` / `2 kΩ` voltage divider on `RX`)
* **Power System:** 2S2P 7.4V battery pack (four 3.7V cells), 2S BMS, barrel jack input, dual LM2596 buck converters (charging line and regulated logic/servo rail), and current-limiting resistor(s)
* **Actuators & Drivers:** TB6612FNG dual motor driver with gear motors, MG90S servo lift mechanism, hand servos, and optional WS2812 LEDs
* **Display & Enclosure:** Smartphone face UI (`index.html`) and custom 3D-printed OpenSCAD / STL body parts in `body/`

---

## Circuit Diagram

![Nori Circuit Diagram](./circuit_diagram.png)

> **Wiring Notes:**
> * **Power & Common Ground:** Tie all grounds (`GND`) together across the battery/BMS, buck converters, Arduino, TB6612FNG, servos, and HC-05.
> * **Servos & Motor Driver:** Lift servo (MG90S), hand servos (e.g., `D9`, `D10`), and TB6612FNG `PWM` / direction pins.
> * **Bluetooth (`HC-05`):** Use the `1 kΩ` + `2 kΩ` voltage divider on Arduino `TX` -> HC-05 `RX`.
> * **LEDs:** Data line on pin `D4` (with series protection resistor if used).

---

## Flow of Logic

![Nori Flow of Logic](./logic_flow.png)

1. **Boot & Initialization:** Power up rails, start serial/Bluetooth communication, center/home servos and motors, and show Nori's default idle face.
2. **Input & Command Parsing:** Read incoming Bluetooth commands (or local triggers) and map them to expressions, arm/lift movements, or drive actions.
3. **Actuator & Face Sync:** Run motor/servo routines cleanly while matching Nori's facial expression/status to the action.
4. **Idle & Power Safety:** Return to idle between moves and stay within battery/charging and voltage limits.

---

## Repository Structure

```text
nori-deskbot/
├── README.md
├── index.html
├── circuit_diagram.png
├── logic_flow.png
├── firmware/
│   └── desk_robot.ino
└── body/
    ├── nori.scad
    └── nori.stl
```

---

## Getting Started

1. **3D Print the Body:** Open or print `body/nori.scad` / `body/nori.stl`, checking servo/pivot clearances and phone pocket fit before final assembly.
2. **Wire & Verify Electronics:** Double-check resistor values, the HC-05 voltage divider, buck converter output voltages, and polarity with a multimeter before powering sensitive parts.
3. **Flash Firmware:** Open `firmware/desk_robot.ino` in the Arduino IDE, confirm pin definitions, and upload to the board.
4. **Open Face UI:** Open `index.html` on your phone or browser and connect via Bluetooth.
