# Hi there, I'm Tegar Bayu Segara 👋

**Electrical Engineering Graduate (Universitas Sebelas Maret) | Industrial Automation, Embedded Control & Mechatronics Engineer**

Experienced in designing and validating end-to-end industrial automation and mechatronic systems—from **PLC Programming (Omron, Allen-Bradley & CODESYS)** and **SCADA/HMI integration** to **STM32 FreeRTOS embedded firmware**, **custom PCB design**, and **mechanical CAD**.

![STM32](https://img.shields.io/badge/MCU-STM32F401%20%7C%20FreeRTOS-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![Omron PLC](https://img.shields.io/badge/PLC-Omron%20CX--One-005EB8?style=flat-square&logo=omron&logoColor=white)
![Allen-Bradley](https://img.shields.io/badge/PLC-Allen--Bradley%20RSLogix%205000-D32F2F?style=flat-square&logo=rockwellautomation&logoColor=white)
![CODESYS](https://img.shields.io/badge/Soft--PLC-CODESYS%20V3%20%7C%20Factory%20I%2FO-1976D2?style=flat-square)
![Modbus](https://img.shields.io/badge/Protocol-Modbus%20RTU%20%7C%20OPC%20UA-F57C00?style=flat-square)
![C/C++](https://img.shields.io/badge/Language-C%2FC%2B%2B%20%7C%20Ladder%20Logic-2E7D32?style=flat-square&logo=cplusplus&logoColor=white)

---

### 🛠️ Technical Skills & Engineering Stack

- **Industrial Automation & PLC:** Omron (`CX-Programmer`, `CX-Designer`, `CX-Simulator`), Allen-Bradley (`RSLogix 5000` / Studio 5000), Soft-PLC (`CODESYS V3`), Virtual Commissioning (`Factory I/O`, `OPC UA`), Haiwell Cloud SCADA HMI, Burner Management Systems (BMS), Closed-Loop PID Control, State-Machine Sequential Logic (*Integer Step*), and Safety Interlocking
- **Embedded Systems & Firmware:** STM32 (ARM Cortex-M4), `STM32CubeIDE` (HAL), `FreeRTOS` (CMSIS-RTOS), C/C++ (MISRA-style static allocation, `Cppcheck`), Modbus RTU (RS-485) Slave/Master, Hardware Timers, IWDG Watchdog, and I2C EEPROM Persistence
- **Hardware, PCB & Mechanical CAD:** Custom 2-Layer PCB & Schematic Design (`EasyEDA`), Galvanic Isolation (Optocouplers `6N137`/`PC817`), Stepper Motion Control & Pneumatics, and 3D Mechanical Design (`Autodesk Fusion`)

---

### 🚀 Featured Engineering Projects

#### 1. 🔋 Automated Battery Spot Welding Machine (Capstone Project)
> *S1 Electrical Engineering Capstone Project, Universitas Sebelas Maret (2026) — Full-Stack Mechatronics, Embedded Firmware & HMI Product*

<img width="540" alt="Automated Battery Spot Welding Machine Overview" src="https://github.com/user-attachments/assets/38f92ba0-b8f0-4d25-97ee-73e730a2df13" />

- **Overview:** Designed and built a moving-bed, 3-axis automated spot welding machine for assembling 18650/21700 Li-ion battery packs, integrating mechanical CAD, custom 2-layer PCB, pneumatics, **STM32F401 (FreeRTOS)** firmware, and a **Haiwell B7H 7" HMI** over **Modbus RTU (RS-485)**.
- **Key Engineering Highlights:**
  - **Real-Time Embedded Firmware:** Engineered deterministic step-pulse generation, FSM weld sequencing, zero-array on-the-fly matrix path calculation, backlash compensation, and I2C EEPROM parameter persistence under FreeRTOS with MISRA-compliant static allocation.
  - **Hardware Safety & EMI Immunity:** Implemented layered safety interlocks (Z-Down/Z-Up reed switches, hardware watchdog gating, emergency stop) and full galvanic isolation (`6N137`/`PC817`) across 3.3 V / 5 V / 24 V rails to survive high-current weld pulses without MCU resets.
  - **Validated Performance:** Achieved **±0.1 mm** positioning accuracy/repeatability, **3.303 mΩ** spot-weld internal resistance, and **100% Modbus transaction reliability** across 44 HMI parameters.
- **Tech Stack:** `STM32F401` `FreeRTOS` `C/C++` `Modbus RTU (RS-485)` `Haiwell HMI` `EasyEDA PCB` `Autodesk Fusion`
- 👉 **[View Repository & Full Documentation](https://github.com/TegarBS/Capstone-Automated-Battery-Spot-Welding-Machine)**

---

#### 2. 🔥 Boiler Combustion Control Automation (BMS + PID)
> *Field Internship (PKL) Project at PPSDM Migas Cepu — Dual-Fuel (Residue Oil & Diesel) Industrial Steam Boiler Simulation*

<img width="420" alt="Allen-Bradley PLC Trainer HIL Setup" src="https://github.com/user-attachments/assets/d17f8ab3-10ef-406a-91e3-f9516a76f15e" />

- **Overview:** Automated the safety-critical startup/shutdown sequence (**Burner Management System**) and closed-loop steam pressure regulation (**PID**) with an operator HMI, validated via **Software-in-the-Loop (SIL)** and **Hardware-in-the-Loop (HIL)** testing.
- **Key Engineering Highlights:**
  - **BMS Safety Sequence:** Implemented start permissives (drum water level, false-flame check, atomization pressure, residue temp > 90 °C), 60 s Pre-Purge, 5 s Trial for Ignition (TFI) with flame latching, Warming-Up low-fire hold (> 1.5 bar), and 60 s Post-Purge aligned with NFPA 85 / JIS B-8201 standards.
  - **Dual-Platform SIL & HIL Validation:** Verified safety interlocks virtually in **Omron CX-Simulator** (SIL) and validated closed-loop proportional PID execution inside a 250 ms Periodic Task on a physical **Allen-Bradley RSLogix 5000 trainer** (HIL) using 0–10 V analog I/O rigs.
- **Tech Stack:** `Omron CX-One` `Allen-Bradley RSLogix 5000` `Ladder Diagram` `PID Control` `BMS` `SIL & HIL`
- 👉 **[View Repository & Full Documentation](https://github.com/TegarBS/BMS-Combustion-Control-Boiler)**

---

#### 3. 🔄 Automated Turntable Sorting System (CODESYS V3 & Factory I/O)
> *3D Virtual Commissioning — IEC 61131-3 Integer Step Programming (`GVL.InState : INT`) via OPC UA*

<img width="640" height="293" alt="Screenshot 2026-12-17 165714" src="https://github.com/user-attachments/assets/4e7fbbe3-5e7b-44d6-9458-927a6d250d81" />

- **Overview:** Developed and simulated an automated **turntable sorting system** using **CODESYS V3 (Ladder Diagram)** integrated with a 3D virtual plant in **Factory I/O** over **OPC UA (`opc.tcp://localhost:4840`)** to detect and sort high and low boxes into separate exit lanes.
- **Key Engineering Highlights:**
  - **Integer Step Programming (FSM):** Structured 14 rungs of Ladder Logic around a single integer state variable (`GVL.InState`: `0`, `10`, `20`, `30`, `40`, `50`), eliminating *double-coil* conflicts and simplifying online debugging.
  - **Optical Height Classification & Branching:** Evaluated `HighBox` and `LowBox` sensors at `State 20`, latched classification flags (`HighState`/`LowState`), rotated the turntable at `State 30`, and routed parts to separate exits (`State 40` via `Load` vs `State 50` via `Unload`).
  - **OPC UA Real-Time Co-Simulation:** Mapped 21 I/O and control tags between `CODESYS Control Win V3` and `Factory I/O`, featuring fail-safe NC `Stop` reset and closed-loop cycle restarting on falling-edge exit detection (`AtLeftExit`/`AtRightExit`).
- **Tech Stack:** `CODESYS V3` `Factory I/O` `Ladder Diagram` `OPC UA` `Integer Step (FSM)` `Virtual Commissioning`
- 👉 **[View Repository & Full Documentation](https://github.com/TegarBS/Automated-Turntable-Sorting-System)**

---

### 📊 Engineering Portfolio Summary

| Project | Core Controller / Platform | Control & Communication | Validation / Outcome |
| :--- | :--- | :--- | :--- |
| **Automated Battery Spot Welder** | STM32F401 (FreeRTOS) + Haiwell B7H HMI | 3-Axis Stepper + Pneumatics + Modbus RTU | Full Physical Prototype (±0.1 mm accuracy, 3.303 mΩ weld) |
| **Boiler Combustion Control** | Omron CP-Series & Allen-Bradley Logix 5000 | BMS Safety Sequence + Closed-Loop PID | SIL (CX-Simulator) & HIL (Allen-Bradley PLC Trainer) |
| **Automated Turntable Sorting** | CODESYS V3 (Soft-PLC) & Factory I/O 3D | Integer Step FSM (`GVL.InState : INT`) + OPC UA | 3D Virtual Commissioning (Real-Time Closed-Loop Sorting) |

---

### 📫 Connect With Me

- **GitHub:** [github.com/TegarBS](https://github.com/TegarBS)
- **LinkedIn:** [linkedin.com/in/tegar-bayu-segara-069422243](https://www.linkedin.com/in/tegar-bayu-segara)
- **Email:** segarabayu41@gmail.com
