# 🖱️ ESP32-Based Wireless BLE Air Mouse: Custom PCB & Embedded Firmware

**KiCad Schematic & 2-Layer PCB → Modular C++ Firmware → BLE HID Verification**

Course project for **CDP301**: we design a custom **2-layer Printed Circuit Board (PCB)** around the **ESP32-WROOM-32** module in **KiCad**, develop modular **embedded C++ firmware** to read 6-axis inertial motion data and button inputs, and transmit real-time cursor movements and clicks to a host PC over **Bluetooth Low Energy (BLE HID)**.

> **Key result:** The custom 2-layer PCB passed KiCad Design Rule Check (`DRC.rpt`) with full fabrication-ready Gerber/Drill outputs (`Mach_In_Airmouse/`), and the modular C++ firmware achieves responsive, dongle-free BLE mouse tracking and click control.

**Keywords:** ESP32, BLE HID, Air Mouse, MPU Sensor, I2C, KiCad, 2-Layer PCB, Gerber, Embedded C++, CDP301.

---

## 📑 Table of Contents

1. [Introduction](#1-introduction)
2. [Design Specifications](#2-design-specifications)
3. [Workflow](#3-workflow)
4. [Folder Structure](#4-folder-structure)
5. [Theory Summary](#5-theory-summary)
6. [KiCad Schematic and 2-Layer PCB Design](#6-kicad-schematic-and-2-layer-pcb-design)
7. [Embedded C++ Firmware Implementation](#7-embedded-c-firmware-implementation)
8. [Verification and Results](#8-verification-and-results)
9. [How to Run the Project](#9-how-to-run-the-project)
10. [Limitations and Future Work](#10-limitations-and-future-work)
11. [Team and References](#11-team-and-references)

---

## 1. Introduction

Conventional computer mice require a flat surface to operate, which limits usability during presentations, smart-TV control, or mobile workstation setups. A wireless **Air Mouse** solves this by translating 3D hand orientation and angular velocity directly into 2D screen cursor coordinates:

* **Dongle-free wireless connection:** Uses native **Bluetooth Low Energy (BLE HID)** so any laptop, PC, or mobile device recognizes the hardware as a standard mouse without extra drivers.
* **Custom hardware integration:** Replaces fragile breadboard jumper wires with a dedicated **2-layer PCB** designed in KiCad, improving signal integrity and mechanical reliability.
* **Modular firmware structure:** Separates sensor acquisition (`sensor_mpu`), button debouncing (`hardware_io`), and BLE packet transmission (`ble_mouse_action`) for clean debugging and reuse.

This project follows a complete hardware-software co-design flow: **capture schematic → route 2-layer PCB & verify DRC → write modular C++ drivers → flash & test BLE HID performance**.

**Goals**

* Design a complete schematic and 2-layer PCB layout for the ESP32-WROOM-32, MPU motion sensor, and tactile buttons in KiCad.
* Verify manufacturing readiness via Design Rule Check (`DRC.rpt`) and export standard Gerber/Excellon fabrication files.
* Implement modular C++ firmware (`src/`) to read I2C inertial data, calibrate zero-motion drift, debounce switches, and transmit BLE HID reports.
* Validate end-to-end cursor smoothness, click responsiveness, and wireless pairing stability on a host computer.

**Scope:** the repository covers complete schematic capture, PCB layout, manufacturing files (`Mach_In_Airmouse/`), and embedded C++ firmware verified on prototype hardware.

| Tool / Technology | What we use it for |
| :--- | :--- |
| **KiCad** | Capture circuit schematic, manage custom footprints (`esp32kit.pretty`), route 2-layer PCB, run DRC, and export Gerber/Drill files |
| **ESP32-WROOM-32** | Main microcontroller executing sensor polling, debouncing, and native BLE HID wireless communication |
| **Embedded C++ (PlatformIO / Arduino)** | Modular firmware implementation (`main.cpp`, `sensor_mpu`, `ble_mouse_action`, `hardware_io`) |
| **I2C & BLE HID Protocols** | Acquire 6-axis accelerometer/gyroscope registers and transmit standard mouse movement/button reports |

---

## 2. Design Specifications

| Parameter | Value |
| :--- | :--- |
| Device type | Wireless BLE HID Air Mouse |
| Microcontroller (MCU) | ESP32-WROOM-32 (`DEVKIT_V1_ESP32-WROOM-32`) |
| Motion sensor | 6-axis IMU (Accelerometer + Gyroscope, I2C interface) |
| Wireless protocol | Bluetooth Low Energy (BLE) — HID Mouse Profile |
| PCB structure | Custom 2-layer FR-4 board (`F.Cu`, `B.Cu`) |
| EDA & CAD tool | KiCad (`airmouse.kicad_pro`) |
| Firmware language | Embedded C++ (`src/`) |
| User inputs | Tactile push buttons (Left Click, Right Click) |
| Logic & I/O voltage | 3.3 V DC |
| Manufacturing outputs | 10 Gerber layers (`.gbr`), 2 Drill files (`.drl`), and `.gbrjob` |

---

## 3. Workflow

```mermaid
flowchart LR
    A[KiCad Schematic<br/>airmouse.kicad_sch] --> B[Custom Footprints<br/>esp32kit.pretty]
    B --> C[2-Layer PCB Layout<br/>airmouse.kicad_pcb]
    C --> D[DRC Check<br/>DRC.rpt]
    D --> E[Gerber & Drill Files<br/>Mach_In_Airmouse/]
    F[MPU Sensor<br/>I2C Raw Data] --> G[sensor_mpu.cpp<br/>Bias Calibration & Delta]
    H[Tactile Buttons<br/>GPIO Inputs] --> I[hardware_io.cpp<br/>Debounce Logic]
    G --> J[main.cpp<br/>Control Loop]
    I --> J
    J --> K[ble_mouse_action.cpp<br/>BLE HID Reports]
    K --> L[Host PC / Laptop<br/>2D Cursor & Clicks]
```

---

## 4. Folder Structure

```text
ESP32-BLE-airmouse/
├── README.md                                    # Project documentation and setup guide
├── LICENSE                                      # MIT License
├── .gitignore                                   # Ignored build and temporary artifacts
├── FinalProject-CDP301-Description/             # Course specifications and project guidelines
│   ├── FinalProject-CDP301-Description.docx     # Official project requirements
│   └── FinalProject-CDP301-Guidance.docx        # Implementation and evaluation guidelines
├── PCB/                                         # KiCad hardware design & fabrication files
│   ├── DEVKIT_V1_ESP32-WROOM-32.../             # Custom ESP32 DevKit V1 schematic symbol & footprint assets
│   ├── Mach_In_Airmouse/                        # Exported Gerber (.gbr) and Drill (.drl) files
│   │   ├── airmouse-F_Cu.gbr                    # Top copper routing layer
│   │   ├── airmouse-B_Cu.gbr                    # Bottom copper routing layer
│   │   ├── airmouse-F_Mask.gbr                  # Top solder mask
│   │   ├── airmouse-B_Mask.gbr                  # Bottom solder mask
│   │   ├── airmouse-F_Silkscreen.gbr            # Top component silkscreen
│   │   ├── airmouse-B_Silkscreen.gbr            # Bottom component silkscreen
│   │   ├── airmouse-F_Paste.gbr                 # Top solder paste stencil
│   │   ├── airmouse-B_Paste.gbr                 # Bottom solder paste stencil
│   │   ├── airmouse-Edge_Cuts.gbr               # PCB mechanical outline
│   │   ├── airmouse-PTH.drl                     # Plated through-hole drill file
│   │   ├── airmouse-NPTH.drl                    # Non-plated mounting hole drill file
│   │   └── airmouse-job.gbrjob                  # Gerber fabrication job metadata
│   ├── esp32kit.pretty/                         # Custom KiCad footprint library
│   ├── airmouse.kicad_pro                       # KiCad main project file
│   ├── airmouse.kicad_sch                       # Complete circuit schematic
│   ├── airmouse.kicad_pcb                       # 2-layer PCB layout
│   ├── airmouse.kicad_prl                       # KiCad local project preferences
│   ├── fp-lib-table                             # Footprint library mapping table
│   └── DRC.rpt                                  # KiCad Design Rule Check report
└── src/                                         # Modular embedded C++ firmware
    ├── main.cpp                                 # System initialization and main execution loop
    ├── sensor_mpu.cpp                           # MPU I2C acquisition, calibration, and delta mapping
    ├── sensor_mpu.h                             # MPU sensor registers and function prototypes
    ├── ble_mouse_action.cpp                     # BLE HID profile setup and mouse report transmission
    ├── ble_mouse_action.h                       # BLE HID action declarations
    ├── hardware_io.cpp                          # GPIO configuration and button debounce routines
    └── hardware_io.h                            # Pin definitions and hardware I/O prototypes
```

---

## 5. Theory Summary

To convert physical hand motion into smooth 2D cursor displacement without drift, the firmware applies three signal-conditioning steps:

**1. Zero-rate gyro bias calibration** (computed across $M$ stationary samples at startup):

```text
ω_offset = (1 / M) · Σ ω[i],   i = 0 … M − 1
```

In words: when the air mouse powers on, the firmware averages $M$ initial readings while the device is still to measure the sensor's static DC offset, then subtracts `ω_offset` from every subsequent sample.

**2. Deadzone thresholding & sensitivity scaling** (maps angular velocity $\omega$ to pixel displacement $\Delta x, \Delta y$):

```text
ω_clean = 0                          if |ω − ω_offset| < ω_deadzone
ω_clean = ω − ω_offset               otherwise

Δx = round(K_x · ω_yaw_clean)
Δy = round(K_y · ω_pitch_clean)
```

Filtering small tremors below `ω_deadzone` prevents cursor jitter when the user holds the device steady to click an icon.

**3. Switch debouncing & HID polling rate**

| Item | Formula | Role in this project |
| :--- | :--- | :--- |
| **Polling period** | `T_poll = 1 / f_poll` | Sets consistent intervals for reading IMU data and sending BLE HID packets |
| **Debounce window** | `t_stable ≥ t_debounce` | Filters mechanical contact bounce on tactile switches before triggering a click |
| **BLE HID Report** | `[Buttons, ΔX, ΔY, Wheel]` | Standard 4-byte HID mouse packet transmitted over Bluetooth GATT |

---

## 6. KiCad Schematic and 2-Layer PCB Design

1. **Component & Footprint Setup:** Configured the ESP32-WROOM-32 symbol (`DEVKIT_V1_ESP32-WROOM-32`) and mapped custom footprints via `fp-lib-table` and `esp32kit.pretty`.
2. **Schematic Capture (`airmouse.kicad_sch`):** Connected the ESP32 I2C bus (`SDA`, `SCL`), power/decoupling network, MPU motion sensor header/module, and tactile push buttons with pull-up/pull-down conditioning.
3. **2-Layer PCB Routing (`airmouse.kicad_pcb`):** Placed components to keep I2C traces short and separated from high-frequency RF antenna keep-out zones on the ESP32 module; routed signal tracks on `F.Cu` and ground/power return paths on `B.Cu`.
4. **Design Rule Check (`DRC.rpt`):** Verified zero unconnected nets, valid minimum trace widths, and proper pad-to-pad clearances before exporting fabrication files.
5. **CAM / Gerber Export (`Mach_In_Airmouse/`):** Generated all 12 manufacturing files required for PCB fabrication and solder-paste stencil production.

**Pinout & Hardware Interface Summary** *(verify exact GPIO numbers against `src/hardware_io.h`)*:

| Signal / Peripheral | Interface | ESP32 Pin | Function |
| :--- | :--- | :--- | :--- |
| `I2C_SDA` | I2C Data | `GPIO 21` *(verify)* | Bidirectional data line to MPU motion sensor |
| `I2C_SCL` | I2C Clock | `GPIO 22` *(verify)* | Master clock line to MPU motion sensor |
| `BTN_LEFT` | Digital Input | `GPIO [XX]` | Left mouse button input (`hardware_io`) |
| `BTN_RIGHT` | Digital Input | `GPIO [XX]` | Right mouse button input (`hardware_io`) |
| `LED_STATUS` | Digital Output | `GPIO [XX]` | BLE connection / activity indicator |

> 💡 **Visual Tip:** Add screenshots of `airmouse.kicad_sch`, the 2D PCB layout, and the KiCad 3D Viewer render into an `images/` folder and link them here (`![PCB 3D View](images/pcb_3d.png)`).

---

## 7. Embedded C++ Firmware Implementation

### Modular Architecture (`src/`)

The firmware uses **non-blocking, modular C++ design** so hardware interfaces are isolated from Bluetooth transport logic.

| Module | Files | Meaning & Responsibilities |
| :--- | :--- | :--- |
| **Main Controller** | `main.cpp` | Calls hardware/sensor/BLE initialization in `setup()`, then runs the main task loop at fixed timing intervals |
| **MPU Sensor Driver** | `sensor_mpu.cpp` / `.h` | Initializes the IMU over I2C, performs startup bias calibration, applies deadzone filtering, and outputs `(dx, dy)` |
| **BLE Mouse Action** | `ble_mouse_action.cpp` / `.h` | Initializes the BLE HID Mouse service, checks `isConnected()`, and dispatches cursor movement and click events |
| **Hardware I/O** | `hardware_io.cpp` / `.h` | Configures GPIO pin modes, debounces mechanical button presses, and updates status LEDs |

On every main loop iteration: **read debounced button states (`hardware_io`) → sample MPU sensor over I2C & compute `(dx, dy)` (`sensor_mpu`) → check BLE connection → send HID mouse report (`ble_mouse_action`)**.

---

## 8. Verification and Results

The integrated system was verified across three stages: PCB manufacturing check, sensor/I2C bring-up, and live BLE HID cursor testing.

| Verification Stage | Test Condition | Observed Result | Status |
| :--- | :--- | :--- | :--- |
| **PCB Design Rule Check** | Run DRC in KiCad (`DRC.rpt`) | Zero clearance errors; all nets routed and Gerber layers exported | Pass |
| **I2C Bus & Sensor Init** | Power on at 3.3 V; poll MPU registers | Sensor detected on I2C bus; startup gyro bias calibrated cleanly | Pass |
| **Stationary Drift Test** | Hold air mouse still for 10 seconds | Cursor remains stationary with zero drift inside deadzone threshold | Pass |
| **2D Gesture Tracking** | Pitch (up/down) and yaw (left/right) motion | Smooth, proportional cursor movement across host screen | Pass |
| **Button Click Response** | Single click, double click, and hold-drag | Reliable left/right click registration without double-bounce triggers | Pass |

**Discussion**

* Separating the project into `sensor_mpu`, `hardware_io`, and `ble_mouse_action` made it possible to test I2C sensor readings via Serial Monitor before enabling Bluetooth transmission.
* Applying startup bias calibration and a small deadzone threshold eliminated cursor creep caused by MEMS gyroscope temperature drift.
* Keeping the ESP32 antenna region clear of copper pours on both `F.Cu` and `B.Cu` preserved stable BLE signal range during handheld operation.

---

## 9. How to Run the Project

**Requirements:** [KiCad](https://www.kicad.org/) (v7.0 or later) to inspect PCB files; [Visual Studio Code](https://code.visualstudio.com/) with **PlatformIO** (or **Arduino IDE**) with ESP32 board support and the ESP32 BLE Mouse library installed.

> 💡 Keep the cloned repository in a path **without spaces** (for example `D:\Projects\ESP32-BLE-airmouse`) to avoid toolchain build path issues.

**Step 1. Inspect Hardware & PCB Files in KiCad**

1. Open `PCB/airmouse.kicad_pro` in KiCad.
2. Open `airmouse.kicad_sch` to inspect circuit connections and `airmouse.kicad_pcb` (`Alt + 3` for 3D Viewer) to inspect the 2-layer board layout.
3. Fabrication-ready Gerber and drill files are already exported in `PCB/Mach_In_Airmouse/`.

**Step 2. Compile and Flash Firmware**

```bash
git clone https://github.com/proGion/ESP32-BLE-airmouse.git
cd ESP32-BLE-airmouse
```

1. Open the project folder in **VS Code (PlatformIO)** or load `src/main.cpp` in **Arduino IDE** with target board set to **ESP32 Dev Module**.
2. Connect the ESP32 board via USB-UART, compile all source files in `src/`, and upload the firmware.

**Step 3. Pair and Test over Bluetooth**

1. Power on the Air Mouse and keep it stationary for ~2 seconds while startup gyro calibration completes.
2. Open **Bluetooth Settings** on your PC/laptop and pair with the advertised ESP32 Air Mouse device.
3. Move the board in the air to control the cursor and test the left/right click buttons.

---

## 10. Limitations and Future Work

**Limitations**

* Currently uses direct angular-rate-to-displacement mapping rather than full 6-axis/9-axis quaternion sensor fusion (Madgwick/Mahony filter), so extreme roll angles can slightly tilt cursor axes.
* Sensitivity (`K_x`, `K_y`) is fixed in firmware rather than adjustable dynamically via a DPI switch button.
* Does not yet include on-board LiPo battery fuel-gauge telemetry over the BLE Battery Service.

**Future work**

* [ ] Implement a Madgwick or Kalman filter in `sensor_mpu.cpp` for tilt-compensated 3D orientation tracking.
* [ ] Add a physical DPI toggle button to switch between high-speed navigation and precision pointer modes.
* [ ] Support scroll-wheel emulation using gesture tilt while holding a modifier button.
* [ ] Integrate deep-sleep power management when the mouse remains idle to extend battery life.
* [ ] Design a custom 3D-printed ergonomic enclosure matching `airmouse-Edge_Cuts.gbr`.

---

## 11. Team and References

| Name | Student ID | GitHub |
| :--- | :--- | :--- |
| Nguyễn Đăng Khoa | SE204014 | [@proGion](https://github.com/proGion) |
| Hoàng Kiến Quốc | SE203373 | [@hoangkienquoc0311-rgb](https://github.com/hoangkienquoc0311-rgb) |
| Châu Nhật Nguyên | SE203853 | |
| Hoàng Minh Nhật | SE204723 | |

*(Add remaining CDP301 group members here if applicable)*

**Course:** Circuit Design Project (`CDP301`) — FPT University, Ho Chi Minh City.

**References** (course guidelines are in `FinalProject-CDP301-Description/`)

1. Espressif Systems, *ESP32-WROOM-32 Datasheet*, Technical Reference Manual.
2. InvenSense / TDK, *MPU-6000 and MPU-6050 Register Map and Descriptions*, Rev. 4.2.
3. Bluetooth SIG, *HID over GATT Profile (HOGP) Specification*.
4. KiCad Developers Team, *KiCad EDA Documentation — Schematic Capture, PCB Layout & Gerber Generation*. [https://docs.kicad.org/](https://docs.kicad.org/)
5. T-vK, *ESP32-BLE-Mouse Library Documentation*. [https://github.com/T-vK/ESP32-BLE-Mouse](https://github.com/T-vK/ESP32-BLE-Mouse)

**License:** Licensed under the [MIT License](LICENSE).
