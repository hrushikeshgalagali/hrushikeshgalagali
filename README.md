![Engineering portfolio: RTL verification, embedded systems, and battery digital twins](assets/engineering-banner.svg)

# Hrushikesh Galagali

**Final-year B.E. Electrical and Electronics Engineering student | DSATM, Bengaluru | Class of 2027**

Building towards a career in VLSI, RTL design, design verification and embedded systems. My engineering interests include digital hardware, reliable firmware, automotive electronics and battery management.

## Engineering experience

- **Battery Digital Twin:** academic team project on battery state estimation. Explore the published SoC implementation, simulation, trained model and reproducible verification evidence below.
- **BEV competition car:** team captain and project lead of a 27-member multidisciplinary team at SEVC 2026; worked on electrical integration, power distribution, high-voltage wiring and BMS integration. The team cleared electrical safety scrutineering and received three awards.
- **Industrial automation:** PLC and conveyor-control internship experience, including sequencing, interlocks and HMI fundamentals.

## Technical skills and learning

| Area | Tools and concepts |
|---|---|
| RTL / verification (developing) | Verilog, SystemVerilog, FIFO, CDC, simulation, synthesis |
| Embedded | C, Embedded C, ESP32, ARM7, GPIO, ADC, PWM, timers, interrupts, CAN |
| Engineering software | Python, MATLAB/Simulink, NumPy, Pandas, scikit-learn, Keras |
| Automation | CODESYS, ladder logic, counters, timers, interlocks |

Relevant learning and certifications: Python Bootcamp, Machine Learning A–Z, SAP Data & Analytics (Business Data Cloud).

## Featured projects

| Project | Engineering focus |
|---|---|
| [RISC-V RV32I Core](https://github.com/hrushikeshgalagali/riscv-rv32i-core) | SystemVerilog single-cycle processor, 222 signature checks, trap tests and Yosys synthesis |
| [AMBA APB Design and Verification](https://github.com/hrushikeshgalagali/apb-design-verification) | Register peripheral, randomized scoreboard, 2,889 verified transfers, synthesis, 18-step bounded formal verification |
| [Battery Digital Twin](https://github.com/hrushikeshgalagali/battery-digital-twin) | CNN–BiLSTM inference, RC battery model, Keras/NumPy parity, FastAPI, React |
| [Asynchronous FIFO RTL](https://github.com/hrushikeshgalagali/async-fifo-rtl) | SystemVerilog, Gray pointers, CDC, randomized regression, Yosys synthesis |
| [Embedded Firmware Controller](https://github.com/hrushikeshgalagali/embedded-firmware-controller) | C, state machines, fault diagnostics, HAL, host tests |
| [Satellite Telemetry Simulator](https://github.com/hrushikeshgalagali/satellite-telemetry-simulator) | Binary packets, CRC, heartbeat, sequence checking and fault recovery; [11 tests](https://github.com/hrushikeshgalagali/satellite-telemetry-simulator/actions/runs/51911428735) |
| [CAN Diagnostics](https://github.com/hrushikeshgalagali/can-diagnostics) | DBC decoding parity, candump/SocketCAN parsing and stale-signal alerts; [15 tests](https://github.com/hrushikeshgalagali/can-diagnostics/actions/runs/51911305695) |
| [Predictive Maintenance Lab](https://github.com/hrushikeshgalagali/predictive-maintenance-lab) | Group-disjoint model validation, threshold selection and sensor-shift analysis; [8 tests and measured results](https://github.com/hrushikeshgalagali/predictive-maintenance-lab/actions/runs/51913522943) |
| [Telemetry Analysis Workbench](https://github.com/hrushikeshgalagali/telemetry-analysis-workbench) | CLI and offline browser dashboard with threshold events; [Chromium verification](https://github.com/hrushikeshgalagali/telemetry-analysis-workbench/actions/runs/51913055910) |

## Verification and transparency

Each project documents its architecture, execution instructions, test evidence and limitations. The battery project is an academic group project. The APB UVM environment compiles with the pinned toolchain but has an unresolved initialization failure; only the independent baseline simulation and bounded formal results are claimed. Synthetic telemetry and ML results are not field or flight tests. Other repositories are AI-assisted educational portfolio implementations intended for study, extension and demonstration.

**Technical areas:** SystemVerilog · C · Python · MATLAB/Simulink · NumPy · scikit-learn · FastAPI · React

## Learning focus

RTL verification, clock-domain crossing, robust firmware architecture and reliable engineering data pipelines.
