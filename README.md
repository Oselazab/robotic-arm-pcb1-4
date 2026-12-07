# ESP32 Robotic Arm Control Hub (V3.0)

![Robotic Arm Control Hub Cover Banner](assets/banner.png)

A **90 mm × 75 mm mixed-signal articulation controller PCB** (`Robotic Arm Control Board V3.0`) designed in **EasyEDA Pro** for multi-axis robotic arms integrated with distance sensing and computer vision. The board pairs an **ESP32-DevKitC** with a **TMC2209 SilentStepStick** stepper driver, **five dedicated servo outputs**, **three independent adjustable `LA1413` switching buck converters**, and an I²C Time-of-Flight sensor port.

---

## Hardware Specifications

| Parameter | Specification |
| --- | --- |
| **EDA Tool** | EasyEDA Pro |
| **Board Dimensions** | 90 mm × 75 mm |
| **Layer Stackup** | 2-Layer FR-4 (1.6 mm), 54 vias, 833 mm routed track length |
| **Routing & Parts** | 62 components, 40 nets, **0 unrouted** |
| **Controller** | ESP32-DevKitC carrier |
| **Hybrid Actuation** | 1× TMC2209 SilentStepStick stepper driver (`ST1` XH-4A) + 5× servo channels (`S1–S5` XH-3A) |
| **Multi-Rail Power** | 3× LA1413 ESOP-8 synchronous buck stages (`22 µH` inductors, `1000 µF` output caps, `3296W` trimpots) + AMS1117-3.3 logic LDO |
| **Input Protection** | KF2EDGR-5.08 input, AOD403 P-MOSFET + 1N4742A 12 V gate-clamp Zener, 1.5KE15A TVS diode, 2× 470 µF bulk caps |
| **Sensors & Diagnostics** | XH-4A I²C ToF distance sensor port (`TOF1`), 5× 0805 power/rail indicator LEDs |
| **Validation Status** | **Built and verified on hardware** |

---

## System Architecture

![Robotic Arm Control Hub Block Diagram](assets/block-diagram.png)

---

## Key Design Decisions & DFM Highlights

- **Noise-Isolated Multi-Rail Power Distribution:** Three independent `LA1413` switching buck converters (`BC1–BC3`), each with a shielded `22 µH` SMD inductor, `1000 µF` bulk capacitor, and `3296W` adjustment potentiometer, isolate high-current servo load transients from the ESP32 and TMC2209 logic supply to prevent brownout resets during simultaneous joint moves.
- **Hybrid Stepper + Servo Architecture:** Combines a quiet 256-microstep `TMC2209` driver for high-precision base rotation with five buffered PWM headers (`S1–S5`) for wrist/elbow/gripper servos.
- **Rugged Input Protection:** Pairs an `AOD403` reverse-polarity P-MOSFET (gate-clamped by a `1N4742A` 12 V Zener) with a `1.5KE15A` TVS diode to handle inductive kickback and bench power mistakes.
- **Modular Variant Support:** A companion layout (`Rev2.0S`) swaps the three onboard buck stages for three external buck terminal blocks (`MP1–MP3`) for rapid prototyping when off-the-shelf converters are preferred.

---

## PCB Layout, 3D View & Schematic

### 3D Assembly View
![Angled EasyEDA 3D Render of Robotic Arm Control Board V3.0](robotic-arm-pcb1-4.png)

### 2D Copper Layout (EasyEDA Pro)
![Robotic Arm 2D PCB Layout](assets/pcb-2d.png)

### Schematic (EasyEDA Pro)
![Robotic Arm Schematic](assets/schematic.png)
