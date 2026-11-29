# ESP32 BLE Air Mouse

![Platform](https://img.shields.io/badge/Hardware-ESP32--WROOM--32-00979D?style=flat-square&logo=espressif)
![EDA](https://img.shields.io/badge/EDA-KiCad_PCB-314CB0?style=flat-square&logo=kicad)
![Firmware](https://img.shields.io/badge/Firmware-Embedded_C%2B%2B-00599C?style=flat-square&logo=cplusplus)
![Protocol](https://img.shields.io/badge/Wireless-BLE_HID-2B579A?style=flat-square&logo=bluetooth)
![Course](https://img.shields.io/badge/FPT_University-CDP301-F37021?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## 1. Project Overview

**ESP32 BLE Air Mouse** is an end-to-end wireless Human Interface Device (HID) developed for the **Circuit Design Project (CDP301)** at FPT University. The project integrates custom 2-layer Printed Circuit Board (PCB) hardware design in **KiCad** with modular **Embedded C++** firmware on the **ESP32-WROOM-32** microcontroller.

By capturing real-time hand orientation and angular velocity from an Inertial Measurement Unit (IMU) sensor alongside physical tactile button inputs, the system translates 3D hand movements into smooth 2D cursor displacements and standard mouse click events over **Bluetooth Low Energy (BLE)**—requiring no external USB receiver dongle.

---

## 2. System Architecture & Signal Flow

The system operates as a closed real-time acquisition, filtering, and wireless HID reporting pipeline:

| Stage | Subsystem / Module | Function & Data Flow |
| :--- | :--- | :--- |
| **1. Input Acquisition** | `sensor_mpu` & `hardware_io` | Polls 6-axis motion data (accelerometer & gyroscope) via I2C and reads debounced GPIO states from left/right tactile switches. |
| **2. Motion Processing** | `sensor_mpu` & `main.cpp` | Applies zero-rate offset calibration, filters sensor noise, and maps angular motion into relative 2D cursor deltas `(dx, dy)`. |
| **3. BLE HID Encoding** | `ble_mouse_action` | Packages cursor coordinates and button bitmasks into standard BLE HID mouse report descriptors. |
| **4. Host Execution** | Host OS (Windows / macOS / Linux) | Receives BLE notifications natively and updates system cursor position and click states in real time. |

---

## 3. Hardware & 2-Layer PCB Engineering (`PCB/`)

The hardware platform is designed around the **ESP32-WROOM-32** module (`DEVKIT_V1_ESP32-WROOM-32`), an I2C-interfaced MPU motion sensor, onboard power regulation, and tactile push-buttons.

### Key Hardware Design Highlights
* **Schematic Capture (`airmouse.kicad_sch`):** Structured power distribution, decoupling capacitors, I2C pull-up network, programming/debug headers, and peripheral I/O connections.
* **2-Layer PCB Layout (`airmouse.kicad_pcb`):** Compact component placement with dedicated signal routing on Front Copper (`F.Cu`), ground return paths on Back Copper (`B.Cu`), and custom footprint integration via `esp32kit.pretty`.
* **Design Rule Check (`DRC.rpt`):** Verified clean against standard 2-layer fabrication tolerances (minimum trace width, clearance, via annular rings, and silkscreen overlap).

### Fabrication Outputs (`PCB/Mach_In_Airmouse/`)
Complete Gerber and Excellon drill files are exported and ready for PCB manufacturing:

| File Name | Layer / Format | Manufacturing Purpose |
| :--- | :--- | :--- |
| `airmouse-F_Cu.gbr` / `airmouse-B_Cu.gbr` | Front & Back Copper | Defines electrical traces, pads, and ground planes on both PCB layers. |
| `airmouse-F_Mask.gbr` / `airmouse-B_Mask.gbr` | Front & Back Solder Mask | Exposes copper pads for soldering while insulating traces against short circuits. |
| `airmouse-F_Paste.gbr` / `airmouse-B_Paste.gbr` | Front & Back Solder Paste | Used to fabricate SMD stencils for reflow soldering. |
| `airmouse-F_Silkscreen.gbr` / `airmouse-B_Silkscreen.gbr` | Front & Back Silkscreen | Prints component designators, polarity markers, and board labels. |
| `airmouse-Edge_Cuts.gbr` | Board Outline | Defines physical board dimensions and mechanical routing profile. |
| `airmouse-PTH.drl` / `airmouse-NPTH.drl` | Excellon Drill Files | Specifies Plated Through-Hole (via/header) and Non-Plated mounting drill coordinates. |
| `airmouse-job.gbrjob` | Gerber Job Metadata | Synchronizes layer stackup and aperture definitions for CAM software. |

---

## 4. Embedded Firmware Architecture (`src/`)

The firmware is organized into decoupled C++ modules to separate low-level hardware abstraction from wireless protocol logic:

* **`hardware_io.h` / `hardware_io.cpp`:** Initializes GPIO directions and internal pull-ups/pull-downs for mouse buttons and status indicators, implementing non-blocking debounce filtering to prevent false multi-clicks.
* **`sensor_mpu.h` / `sensor_mpu.cpp`:** Manages I2C bus initialization, sensor register configuration, startup bias calibration, and raw-to-angular velocity scaling for stable cursor tracking.
* **`ble_mouse_action.h` / `ble_mouse_action.cpp`:** Configures the ESP32 BLE stack as a standard HID Mouse profile, monitors host connection status, and dispatches movement and click packets.
* **`main.cpp`:** Coordinates system initialization (`setup()`) and executes the deterministic polling and BLE transmission loop (`loop()`).

---

## 5. Repository Structure

```text
ESP32-BLE-airmouse/
├── FinalProject-CDP301-Description/      # Official course specifications and project guidelines
│   ├── FinalProject-CDP301-Description.docx
│   └── FinalProject-CDP301-Guidance.docx
├── PCB/                                  # KiCad hardware project & manufacturing assets
│   ├── DEVKIT_V1_ESP32-WROOM-32.../      # Custom ESP32 DevKit V1 symbols, footprints, and import guide
│   ├── Mach_In_Airmouse/                 # Production Gerber (.gbr), Drill (.drl), and .gbrjob files
│   ├── esp32kit.pretty/                  # Custom KiCad footprint library
│   ├── airmouse.kicad_pro                # KiCad project configuration
│   ├── airmouse.kicad_sch                # Complete circuit schematic
│   ├── airmouse.kicad_pcb                # 2-layer PCB layout file
│   ├── airmouse.kicad_prl                # Local project layout settings
│   ├── fp-lib-table                      # Footprint library mapping table
│   └── DRC.rpt                           # Design Rule Check verification report
├── src/                                  # Modular Embedded C++ source files
│   ├── main.cpp                          # Main control loop and module integration
│   ├── sensor_mpu.cpp / .h               # IMU I2C driver, calibration, and motion mapping
│   ├── ble_mouse_action.cpp / .h         # BLE HID mouse service and report transmission
│   └── hardware_io.cpp / .h              # GPIO button interfacing and debounce logic
├── .gitignore
├── LICENSE                               # MIT License
└── README.md
