# DE2-115 Nios II SoC Design

![Status](https://img.shields.io/badge/Part%201-Completed-brightgreen)
![Part 2](https://img.shields.io/badge/Part%202-Ongoing-yellow)
![Board](https://img.shields.io/badge/Board-Altera%20DE2--115-blue)
![FPGA](https://img.shields.io/badge/FPGA-Cyclone%20IV%20E%20EP4CE115F29C7-informational)
![Toolchain](https://img.shields.io/badge/Toolchain-Quartus%20II%2013.1%20%7C%20Qsys%20%7C%20Nios%20II%20SBT-orange)

**Author:** Sithum Vitharana  
**Course:** CO503 — Advanced Embedded Systems (Practical 1: SoC Design)  
**Target Platform:** Altera DE2-115 (`Cyclone IV E — EP4CE115F29C7`)  
**Tools:** Quartus II 64-Bit 13.1.0 Web Edition, Qsys, Nios II Software Build Tools (SBT) for Eclipse

---

## Project Overview

This repository contains my FPGA System-on-Chip (SoC) design work for **CO503 Practical 1** on the Altera DE2-115 development board:

- **Part 1 — LED Counter SoC (`Completed`):** A complete Nios II/s soft-core processor system built in Qsys with 256 KB on-chip memory, full-featured interval timer, JTAG UART, system ID peripheral, and an 8-bit PIO driving the board's green LEDs (`LEDG0`–`LEDG7`) as an autonomous binary counter (`0x00`–`0xFF`).
- **Part 2 — JPEG Encoder SoC (`Ongoing`):** Planned expansion adding an SDRAM controller, multi-output PLL (`100 MHz` / `10 MHz` / `-65°` phase-shifted SDRAM clock), clock-crossing bridge, and `altera_hostfs` for embedded JPEG encoding.

---

## SoC Hardware Architecture

The Qsys system (`SoC.qsys`) connects the following peripherals over the Avalon Memory-Mapped (Avalon-MM) interconnect, clocked from the DE2-115's 50 MHz oscillator:

```mermaid
flowchart LR
    CLK["clock (50 MHz)\nPIN_Y2"] --> CPU["cpu\nNios II/s\nHW Multiply: None"]
    CLK --> MEM["onchip_mem\n256 KB (262,144 B)"]
    CLK --> TMR["timer\nFull Featured\nIRQ 1"]
    CLK --> UART["jtag_uart\nIRQ 16"]
    CLK --> SYSID["sysid\nBase: 0x00000000"]
    CLK --> PIO["led_out\n8-bit Output PIO\nBase: 0x00081020"]

    CPU --- MEM
    CPU --- TMR
    CPU --- UART
    CPU --- SYSID
    CPU --- PIO
    PIO --> LEDS["LEDG[7:0]\nDE2-115 Green LEDs"]
```

| Qsys Component | Type / Configuration | Key Details |
| :--- | :--- | :--- |
| `clock` | Clock Source | `50 MHz` input (`INPUT_CLOCK` / `PIN_Y2`) |
| `cpu` | Nios II/s (`Standard`) | HW multiply: `None` |
| `onchip_mem` | On-Chip Memory (RAM) | `256 KB` (`262,144 B`) |
| `timer` | Interval Timer | Full Featured, `IRQ 1` |
| `jtag_uart` | JTAG UART | Debug console, `IRQ 16` |
| `sysid` | System ID Peripheral | Base address: `0x00000000` |
| `led_out` | PIO (Output) | 8-bit width, Base address: `0x00081020` |

---

## DE2-115 Pin Assignments

Exact pin locations from [`TopLevel.qsf`](part1-led-counter/hardware/TopLevel.qsf) (`2.5 V` I/O standard):

| Signal | FPGA Pin | DE2-115 Board Resource | Direction |
| :--- | :--- | :--- | :--- |
| `INPUT_CLOCK` | `PIN_Y2` | `CLOCK_50` (50 MHz oscillator) | Input |
| `LED[0]` | `PIN_E21` | `LEDG0` | Output |
| `LED[1]` | `PIN_E22` | `LEDG1` | Output |
| `LED[2]` | `PIN_E25` | `LEDG2` | Output |
| `LED[3]` | `PIN_E24` | `LEDG3` | Output |
| `LED[4]` | `PIN_H21` | `LEDG4` | Output |
| `LED[5]` | `PIN_G20` | `LEDG5` | Output |
| `LED[6]` | `PIN_G22` | `LEDG6` | Output |
| `LED[7]` | `PIN_G21` | `LEDG7` | Output |

---

## Resource Utilization & Timing Summary

Exact compilation results from [`TopLevel.fit.summary`](part1-led-counter/hardware/reports/TopLevel.fit.summary) and [`TopLevel.sta.summary`](part1-led-counter/hardware/reports/TopLevel.sta.summary) (Quartus II 64-Bit 13.1.0 Build 162, `EP4CE115F29C7`):

### Fitter Summary

| Resource | Usage |
| :--- | :--- |
| **Fitter Status** | Successful |
| **Total logic elements** | `2,676 / 114,480 (2%)` |
| **Total combinational functions** | `2,481 / 114,480 (2%)` |
| **Dedicated logic registers** | `1,488 / 114,480 (1%)` |
| **Total pins** | `9 / 529 (2%)` |
| **Total memory bits** | `2,143,232 / 3,981,312 (54%)` |
| **Embedded Multiplier 9-bit elements** | `0 / 532 (0%)` |
| **Total PLLs** | `0 / 4 (0%)` |

### TimeQuest Timing Summary (`Slow 1200mV 85C Model`)

| Metric (`altera_reserved_tck`) | Slack (ns) | TNS (ns) |
| :--- | :--- | :--- |
| **Setup** | `44.553` | `0.000` |
| **Hold** | `0.402` | `0.000` |
| **Recovery** | `47.946` | `0.000` |
| **Removal** | `1.405` | `0.000` |
| **Minimum Pulse Width** | `49.624` | `0.000` |

---

## Embedded Software Overview

The Nios II C application ([`counter.c`](part1-led-counter/software/counter/counter.c)) writes an 8-bit counter value (`0x00`–`0xFF`) directly to the `led_out` PIO base address using `IOWR_8DIRECT`:

- **Base address:** `LED_BASE 0x00081020`, `OFFSET 0x00000000`
- **Step delay:** `usleep(100000)` (~0.1 s per increment)
- **Rollover pause:** `usleep(1000000)` (~1 s pause when `count == 0xFF`) before resetting to `0` and incrementing.

---

## How to Rebuild & Run

1. **Open the Hardware Project**
   - Launch **Quartus II 13.1** and open `part1-led-counter/hardware/FirstSoC.qpf`.
2. **Generate the Qsys System**
   - Open **Tools → Qsys**, load `SoC.qsys`, and run **Generate → Generate** to recreate `SoC/synthesis/SoC.qip`.
3. **Compile & Program the FPGA**
   - Run **Processing → Start Compilation** in Quartus II.
   - Open **Tools → Programmer**, select the generated `output_files/TopLevel.sof`, and program the DE2-115 over USB-Blaster.
4. **Build & Run the Nios II Application**
   - Launch **Nios II Software Build Tools (SBT) for Eclipse** and select a workspace.
   - Import the application from `part1-led-counter/software/counter` and generate/import `counter_bsp` pointing to `part1-led-counter/hardware/SoC.sopcinfo`.
   - In **BSP Editor**, ensure `timestamp_timer` is set to `timer` (`sys_clk_timer` as `timer`), then regenerate the BSP.
   - Build both `counter_bsp` and `counter`, then run via **Run As → Nios II Hardware**.

---

## Demo Video

> Demo video of the working LED counter running on the Altera DE2-115 board will be uploaded to [`media/`](media/README.md).

---

## Part 2 Roadmap (Ongoing)

The next stage of CO503 Practical 1 extends this baseline Nios II SoC into an embedded **JPEG Encoder** platform:

- **SDRAM Controller** for external frame/image buffer storage
- **PLL** generating `100 MHz`, `10 MHz`, and `-65°` phase-shifted SDRAM clocks
- **Clock Crossing Bridge** between clock domains
- **`altera_hostfs`** host filesystem integration for image I/O over JTAG

---

## Repository Structure

```text
de2-115-nios2-soc-design/
├── README.md
├── .gitignore
├── media/
│   └── README.md
└── part1-led-counter/
    ├── hardware/
    │   ├── FirstSoC.qpf
    │   ├── TopLevel.qsf
    │   ├── TopLevel.bdf
    │   ├── SoC.qsys
    │   ├── SoC.sopcinfo
    │   ├── SoC.bsf
    │   ├── SoC.html
    │   └── reports/
    │       ├── TopLevel.fit.summary
    │       ├── TopLevel.sta.summary
    │       └── TopLevel.pin
    └── software/
        └── counter/
            ├── counter.c
            ├── Makefile
            ├── create-this-app
            ├── readme.txt
            ├── .project
            └── .cproject
```
