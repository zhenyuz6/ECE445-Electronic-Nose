# ECE 445 Lab Notebook — Haoran (Torres) Zhang (`torresz2`)

**Project:** Electronic Nose for Fruit Condition Monitoring  
**Course:** ECE 445 Senior Design Laboratory, Fall 2026 (UIUC)  
**Team:** Team 29 — Haoran (Torres) Zhang (`torresz2`), Haotian Li (`hl109`), Zhenyu Zhang (`zhenyuz6`)  
**TA:** Shengkun Cui  

**Primary Hardware Scope:** STM32F072CBT6 microcontroller minimum system (`U1`), power-on/manual reset circuit (`SW1`, `R29`, `C20`), `BOOT0` selection (`R30`, `J4`), SWD debug interface (`J2`), status LED (`D2`, `R31`), `SHT31-DIS` temperature/humidity circuit (`U8`, `R32`, `R33`, `C15`) and milled PCB thermal-isolation island, shared $\text{I}^2\text{C}1$ bus (`R27`, `R28`) with off-board `SSD1306` OLED display, ESD-protected `USART1` telemetry interface (`J3`, `D3`, `D4`), and board-level digital verification.

---

## Table of Contents

| Date | Session Summary | Hours |
| :--- | :--- | :---: |
| [2026-09-08](#2026-09-08--project-kickoff-architecture-and-mcu--sht31-selection) | Project kickoff, architecture, and MCU / SHT31 selection | 4.5 |
| [2026-09-15](#2026-09-15--mcu-minimum-system-reset-i2c1-and-uart-schematics) | MCU minimum system, reset, I2C1, and UART schematics | 6.0 |
| [2026-09-22](#2026-09-22--pcb-floorplan-sht31-thermal-island-and-afe-interface-check) | PCB floorplan, SHT31 thermal island, and AFE interface check | 5.5 |
| [2026-09-30](#2026-09-30--rev-a-pcb-drc-netlist-audit-and-design-document) | Rev A PCB DRC, netlist audit, and Design Document | 5.0 |
| [2026-10-06](#2026-10-06--design-review-bom-check-and-parts-ordering) | Design review, BOM check, and parts ordering | 3.5 |
| [2026-10-13](#2026-10-13--breadboard-mcu-sht31-and-uart-bring-up-demo) | Breadboard MCU, SHT31, and UART bring-up demo | 5.0 |
| [2026-10-20](#2026-10-20--rev-a-pcb-inspection-and-smd-soldering) | Rev A PCB inspection and SMD soldering | 6.0 |
| [2026-10-27](#2026-10-27--rev-a-bring-up-and-uart-d3-esd-diode-debugging) | Rev A bring-up and UART D3 ESD diode debugging | 5.5 |
| [2026-11-03](#2026-11-03--modular-bench-verification-progress-demo-and-rev-b-study) | Modular bench verification, Progress Demo, and Rev B study | 6.5 |
| [2026-11-10](#2026-11-10--mq138-installation-4-heater-power-check-and-chamber-update) | MQ138 installation, 4-heater power check, and chamber update | 4.5 |
| [2026-11-17](#2026-11-17--fault-injection-tests-and-fruit-headspace-data-collection) | Fault-injection tests and fruit headspace data collection | 5.0 |
| [2026-11-24](#2026-11-24--initial-transient-analysis-hardware-checks-and-pc-classifier-split) | Initial transient analysis, hardware checks, and PC classifier split | 4.5 |
| [2026-12-01](#2026-12-01--six-hour-thermal-safety-test-and-final-system-verification) | Six-hour thermal safety test and final system verification | 5.0 |
| [2026-12-07](#2026-12-07--final-demonstration-presentation-outline-and-final-report) | Final demonstration, presentation outline, and Final Report | 3.5 |
| **Total** | **14 Weeks (Fall 2026)** | **70.0** |

---

## 2026-09-08 — Project Kickoff, Architecture, and MCU / SHT31 Selection

### Objectives
- Align on the project motivation, high-level requirements, and subsystem boundaries across Team 29.
- Compare candidate microcontrollers and temperature/humidity sensors for the control and environment blocks.
- Draft the initial MCU pin assignment map.

### Record of Work

#### 1. Project Proposal Motivation and Scope
We met as a team to lock down the core idea from our proposal. Household fruit (especially climacteric fruit like bananas stored in closed containers or refrigerators) continues ripening and deteriorating out of sight [1]. Commercial gas chromatographs measure volatile organic compounds down to ppb levels, but they cost over $10,000 and are destructive. Our goal is a compact, low-cost electronic nose using four heated metal-oxide ($\text{SnO}_2$) gas sensors with overlapping sensitivities (`MQ-3B`, `MQ135`, `MQ136`, `MQ138`) [2], [3] plus a digital temperature/humidity sensor inside a closed chamber.

We agreed on three high-level requirements:
1. Distinguish at least two condition stages of one fruit type (e.g., fresh vs. spoiled).
2. Show distinct spoilage-response patterns for at least two fruit types (bananas and apples).
3. Classify at least 70% of independently tested specimens labeled beforehand under the same controlled test procedure.

We also set a clear ethical boundary early: this device screens fruit condition from volatile response patterns, and it does **not** identify individual chemical concentrations or certify microbiological food safety (such as *Salmonella* or *E. coli*) [10].

![Figure 1: Initial concept sketch of the closed fruit chamber and external PC monitor](images/fig01_concept_sketch.png)
*Figure 1. Early concept sketch of the closed measurement chamber with sensor board, purge fan concept, and external PC link.*

![Figure 2: System block diagram showing subsystem boundaries and signal interfaces](images/fig02_design_doc_block_diagram.png)
*Figure 2. Initial system block diagram dividing power, gas sensing, signal conditioning, control, environment, and interface subsystems.*

#### 2. Microcontroller Selection: `STM32F072CBT6` vs. `STM32F103C8T6`
I compared the `STM32F103C8T6` against the `STM32F072CBT6` (48-pin LQFP, 128 kB Flash, 16 kB SRAM) [5]:
- The `STM32F103` requires an external 8 MHz quartz crystal, two load capacitors, and an external 1.5 k$\Omega$ pull-up on USB D+ for accurate full-speed clocking. Adding a high-frequency crystal oscillator consumes board area and creates a clock-noise source close to the analog gas-sensor ADC pins (`PA0`–`PA3`).
- The `STM32F072CBT6` includes an internal 48 MHz RC oscillator (`HSI48`) with hardware Clock Recovery System (CRS) ($\pm 0.25\%$ accuracy) and stores a factory-calibrated internal voltage reference word (`VREFINT_CAL` at address `0x1FFFF7BA`, measured at 3.30 V and $30\ ^\circ\text{C}$) [5].
- Sampling internal channel `ADC_IN17` alongside `PA0`–`PA3` lets the firmware compute the true `VDDA` voltage on every scan, removing measurement error from small load-dependent dips in the 3.3 V LDO rail when the four MQ heaters switch on.

**Decision:** Selected `STM32F072CBT6` (`U1`).

#### 3. Environmental Sensor Selection: `SHT31-DIS-B2.5KS`
Surface chemisorption on $\text{SnO}_2$ gas sensors depends heavily on ambient temperature and water vapor [3]. A 15–20% swing in room RH can shift the gas-sensor baseline almost as much as a fruit sample. I selected the Sensirion `SHT31-DIS-B2.5KS` (`U8`, 2.5 mm $\times$ 2.5 mm DFN-8) over cheaper DHT-series sensors because it provides factory-calibrated $\pm 0.2\ ^\circ\text{C}$ and $\pm 2\%$ RH accuracy over standard $\text{I}^2\text{C}$ and appends an 8-bit CRC (polynomial `0x31`) to every 16-bit reading [6].

#### 4. Initial Pin Assignment Map (`U1`, LQFP-48)

| Functional Group | `U1` Pins | Net Names | Interface / Target Block |
| :--- | :--- | :--- | :--- |
| Analog gas inputs | 10, 11, 12, 13 | `GAS_ADC1`..`GAS_ADC4` (`PA0`–`PA3`) | From `U6` (`MCP6004`) via `R15`–`R18` (100 $\Omega$) and `TP4`–`TP7` |
| Heater enables | 18, 19, 20, 21 | `HEAT_EN1`..`HEAT_EN4` (`PB0`–`PB2`, `PB10`) | To `Q1`–`Q4` (`PMV16XN`) gates via `R19`–`R22` (100 $\Omega$) |
| Shared $\text{I}^2\text{C}1$ bus | 42, 43 | `I2C_SCL` (`PB6`), `I2C_SDA` (`PB7`) | `4.7 kOhm` pull-ups `R27`/`R28`; drives `U8` (`0x44`) and OLED (`0x3C`) |
| `USART1` telemetry | 30, 31 | `UART_TX` (`PA9`), `UART_RX` (`PA10`) | To `J3` (1x3 header) with ESD diodes `D3`/`D4` (115,200 baud 8N1) |
| Boot & reset | 44, 7 | `BOOT0`, `NRST` | `BOOT0`: `R30` (10 k$\Omega$) to GND, `J4` to 3V3; `NRST`: `SW1`, `R29`, `C20` |
| SWD & status LED | 34, 37, 39, 2 | `SWDIO`, `SWCLK`, `SWO`, `PC13` | `PA13`/`PA14`/`PB3` to 10-pin `J2`; `PC13` via `R31` (1 k$\Omega$) to `D2` |
| Power & analog ref. | 1, 24, 36, 48, 9 | `3V3` (`VBAT`/`VDD`), `VDDA` | `C6`–`C9` (4x100 nF) + `C10` (4.7 uF); `VDDA` via `FB2` + `C11`/`C12` |

---

## 2026-09-15 — MCU Minimum System, Reset, I2C1, and UART Schematics

### Objectives
- Complete KiCad schematic sheets for the `STM32F072CBT6` core, reset/boot/LED circuits, `SHT31-DIS`, shared $\text{I}^2\text{C}1$ bus, SWD header, and `USART1` header.
- Derive component values for reset timing, LED current limiting, $\text{I}^2\text{C}$ pull-ups, and UART ESD loading.

### Record of Work

#### 1. Power Decoupling Network
To suppress high-frequency switching transients from the 48 MHz Cortex-M0 core, I placed one 100 nF ceramic capacitor (`C6`–`C9`, 0805) next to each digital supply pin (`Pin 1 VBAT`, `Pins 24, 36, 48 VDD`) plus one 4.7 $\mu\text{F}$ bulk capacitor (`C10`, 1206). The filtered analog reference rail `VDDA` (`Pin 9`, supplied from `3V3` through ferrite bead `FB2`) is decoupled locally by `C11` (100 nF) in parallel with `C12` (1 $\mu\text{F}$).

#### 2. `NRST` Reset Hold-Time Derivation
On `NRST` (`Pin 7`), external pull-up `R29` (10 k$\Omega$) sits in parallel with the STM32's internal pull-up ($R_{\text{pu,int}} = 40\text{ k}\Omega$ typical [5]), giving an equivalent charging resistance $R_{\text{eq}} = 10\text{ k}\Omega \parallel 40\text{ k}\Omega = 8.00\text{ k}\Omega$ into `C20` (100 nF). After releasing push button `SW1` (`PTS810`), $V_{\text{NRST}}(t) = V_{\text{DD}}(1 - e^{-t/(R_{\text{eq}}C_{20})})$. Using the conservative upper Schmitt-trigger release threshold $V_{\text{IH,NRST}} = 0.70\,V_{\text{DD}} = 2.31\text{ V}$ at $V_{\text{DD}} = 3.30\text{ V}$ [5]:

$$
t_{\text{hold}} = -R_{\text{eq}}\,C_{20}\ln\!\left(1 - \frac{V_{\text{IH,NRST}}}{V_{\text{DD}}}\right) = -(8.00\text{ k}\Omega)(100\text{ nF})\ln(0.30) = 0.963\text{ ms} \tag{1}
$$

This 0.963 ms low pulse exceeds the STM32F072's minimum reset pulse ($t_{\text{rst,min}} = 20\ \mu\text{s}$ [5]) by a factor of 48, ensuring the 3.3 V rail is settled before firmware starts. On `BOOT0` (`Pin 44`), `R30` (10 k$\Omega$) pulls the pin to GND for normal flash boot, while 2-pin header `J4` can strap `BOOT0` to `3V3` if the system bootloader is needed.

#### 3. Status LED Current Limiting (`PC13`)
Green 0805 LED `D2` ($V_F \approx 2.05\text{ V}$) connects to `PC13` (`Pin 2`). Because `PC13` is a backup-domain pin, the STM32F072 datasheet limits its maximum source current to 3.0 mA [5]. Choosing `R31 = 1.0 kOhm`:

$$
I_{\text{D2}} = \frac{V_{\text{DD}} - V_F}{R_{31}} = \frac{3.30\text{ V} - 2.05\text{ V}}{1.0\text{ k}\Omega} = 1.25\text{ mA} < 3.0\text{ mA} \tag{2}
$$

This leaves a 58% safety margin below the pin limit while remaining clearly visible on the bench.

#### 4. `SHT31-DIS` Strapping and Conversion Equations
On `U8` (`SHT31-DIS-B2.5KS`), `R32` (10 k$\Omega$) pulls active-low `nRESET` (`Pin 6`) to `3V3`, `R33` (10 k$\Omega$) pulls `ADDR` (`Pin 2`) to GND to lock the 7-bit $\text{I}^2\text{C}$ address at `0x44`, and `C15` (100 nF) decouples `VDD` (`Pin 5`) [6]. Each measurement returns two 16-bit unsigned words ($S_T$, $S_{\text{RH}}$) with CRC-8 bytes (polynomial `0x31`), converted via [6]:

$$
T\ [^\circ\text{C}] = -45.0 + 175.0\,\frac{S_T}{2^{16}-1}, \qquad \text{RH}\ [\%] = 100.0\,\frac{S_{\text{RH}}}{2^{16}-1} \tag{3}
$$

#### 5. Shared $\text{I}^2\text{C}1$ Bus Pull-Up Sizing (400 kHz Fast Mode)
`PB6` (`SCL`) and `PB7` (`SDA`) are pulled up to `3V3` via `R27` and `R28` and shared between `U8` (`0x44`) and an external `SSD1306` 128x64 OLED display (`0x3C` [8]) with no address collision. Per NXP UM10204 Fast-Mode $\text{I}^2\text{C}$ specs ($I_{\text{OL}} = 3.0\text{ mA}$ at $V_{\text{OL,max}} = 0.40\text{ V}$; 30%–70% rise time $t_{r,\max} = 300\text{ ns}$ [7]), summing pin/trace/lead capacitances of `U1` (8 pF), `U8` (7 pF), PCB traces (10 pF), and OLED module/leads (25 pF) gives $C_{\text{bus}} \approx 50\text{ pF}$:

$$
R_{p,\min} = \frac{3.30\text{ V} - 0.40\text{ V}}{3.0\text{ mA}} = 0.967\text{ k}\Omega, \qquad R_{p,\max} = \frac{300\text{ ns}}{0.8473 \cdot C_{\text{bus}}} = 7.08\text{ k}\Omega \tag{4}
$$

Selecting `R27 = R28 = 4.7 kOhm` yields a calculated rise time well inside the 300 ns limit:

$$
t_r = 0.8473 \cdot R_{27} \cdot C_{\text{bus}} = 0.8473 \times (4.7\text{ k}\Omega) \times (50\text{ pF}) = 199\text{ ns} < 300\text{ ns} \tag{5}
$$

#### 6. `USART1` Header (`J3`), ESD Diodes (`D3`, `D4`), and SWD Header (`J2`)
- `J3` is a 1x3 2.54 mm header (`Pin 1 GND`, `Pin 2 UART_TX` from `PA9`, `Pin 3 UART_RX` to `PA10`) running at 115,200 baud (bit period $T_{\text{bit}} = 8.68\ \mu\text{s}$). Bidirectional TVS diodes `D3` and `D4` (`PESD3V3S1BA`, SOD-323) clamp $\pm 30\text{ kV}$ IEC 61000-4-2 strikes while adding only $C_d = 11\text{ pF}$ [9]; against a 50 $\Omega$ driver impedance, $\tau_{\text{ESD}} = 0.55\text{ ns}$, causing zero signal distortion.
- `J2` is a standard 10-pin 1.27 mm Cortex Debug SWD header (`FTSH-105-01-L-DV-K`) carrying `3V3`, `SWDIO` (`PA13`), `SWCLK` (`PA14`), `SWO` (`PB3`), `NRST`, and `GND`.

---

## 2026-09-22 — PCB Floorplan, SHT31 Thermal Island, and AFE Interface Check

### Objectives
- Integrate my control/interface schematics with Haotian Li's power tree and 4-channel analog front-end (AFE) on a single 120 mm $\times$ 95 mm two-layer PCB.
- Verify ADC input voltage margins across the AFE-to-MCU boundary.
- Design a PCB thermal-isolation island for `U8` (`SHT31-DIS`) to minimize conductive heat transfer from the four MQ sensor heaters.

### Record of Work

#### 1. AFE-to-MCU Voltage-Scaling Interface Check
Reviewed Haotian's 4-channel divider and buffer schematic (`R7`–`R10` = 100 k$\Omega$ $\pm 1\%$, `R11`–`R14` = 150 k$\Omega$ $\pm 1\%$, `C16`–`C19` = 100 nF, `U6` `MCP6004T-I/ST` unity-gain buffers [4], `R15`–`R18` = 100 $\Omega$ isolation resistors into `PA0`–`PA3` with test pads `TP4`–`TP7`), shown in Figure 3.

![Figure 3: Analog voltage-scaling and unity-gain buffering path per gas channel](images/fig04_voltage_divider_afe.png)
*Figure 3. Single-channel voltage-scaling and buffering circuit interfacing the 0–5 V MQ sensor output to the 3.3 V STM32 ADC input.*

Verified nominal and worst-case attenuation ratios (1% resistor limits, 5.0 V rail +2% high to 5.10 V):

$$
K_{\text{nom}} = \frac{150\text{ k}\Omega}{100\text{ k}\Omega + 150\text{ k}\Omega} = 0.600, \qquad K_{\max} = \frac{1.01 \times 150\text{ k}\Omega}{0.99 \times 100\text{ k}\Omega + 1.01 \times 150\text{ k}\Omega} = 0.6048 \tag{6}
$$

$$
V_{\text{ADC,max}} = K_{\max} \cdot V_{\text{sensor,max}} = 0.6048 \times 5.10\text{ V} = 3.084\text{ V} \tag{7}
$$

This leaves 216 mV of margin below nominal 3.30 V (and 51 mV below the 3.135 V lower $\pm 5\%$ rail bound), preventing ADC clipping or forward-biasing of STM32 internal ESD clamp diodes. Also checked heater control safety: my `PB0`, `PB1`, `PB2`, `PB10` outputs drive `Q1`–`Q4` (`PMV16XN`) through 100 $\Omega$ gate resistors (`R19`–`R22`) with 100 k$\Omega$ pull-downs (`R23`–`R26`), keeping all four heaters strictly OFF while `U1` is in reset.

#### 2. `SHT31-DIS` Milled PCB Thermal-Isolation Island
The four MQ heaters (`R_H` $\approx 29\ \Omega$ at 5 V, $I_H \approx 0.69\text{ A}$) dissipate roughly 3.5 W along the top edge of the board. To avoid using a fragile flying-lead cable for `U8` while still limiting conductive heating through the PCB, I placed `U8` in the bottom-right corner—maximally distant from `U2`–`U5`—and drew two L-shaped milled air slots on the `Edge.Cuts` layer around `U8`, leaving a narrow FR-4 neck of width $w = 4.0\text{ mm}$, length $L = 18.0\text{ mm}$, and thickness $d = 1.6\text{ mm}$ ($k_{\text{FR4}} \approx 0.30\text{ W/(m}\cdot\text{K)}$):

$$
R_{\theta,\text{FR4}} = \frac{L}{k_{\text{FR4}}\,w\,d} = \frac{18.0\text{ mm}}{0.30\text{ W/(m}\cdot\text{K)} \times 4.0\text{ mm} \times 1.6\text{ mm}} = 9.38 \times 10^3\text{ K/W} \tag{8}
$$

Even accounting for the four 0.25 mm-wide 1 oz copper signal/power traces crossing the bridge in parallel, the effective conductive thermal resistance remains $> 1.1 \times 10^3\text{ K/W}$ (more than 35x higher than an unslotted ground pour).

#### 3. Rev A PCB Zone Layout
Figure 4 shows the completed 120 mm $\times$ 95 mm two-layer Rev A assembly layout:
- **Top edge:** `U2`–`U5` heated gas sensors and `Q1`–`Q4` MOSFET heater switches.
- **Middle band:** `R3`–`R18` dividers/filters, `U6` (`MCP6004`), and test pads `TP4`–`TP7`.
- **Lower left:** `J1` USB-C input, `F1`/`D1`/`FB1`, and `U7` (`LD1117S33TR`).
- **Lower center:** `U1` (`STM32F072CBT6`), decoupling bank `C6`–`C12`, `FB2`, `TP2`/`TP3`, `SW1`, `J4`, `J2`, and `J3`.
- **Bottom right:** `U8` (`SHT31-DIS`), `R27`/`R28`, `R32`/`R33`, `C15` inside the milled thermal-isolation slots.

![Figure 4: Rev A 120 mm x 95 mm PCB assembly drawing from KiCad](images/fig05_pcb_assembly_revA.png)
*Figure 4. Top assembly drawing of the Rev A two-layer PCB showing all four subsystems, test pads (`TP1`–`TP7`), and the bottom-right `U8` milled thermal-isolation slots.*

---

## 2026-09-30 — Rev A PCB DRC, Netlist Audit, and Design Document

### Objectives
- Complete a pin-by-pin netlist audit and KiCad Design Rule Check (DRC) before ordering Rev A PCBs.
- Finalize the Control/Interface hardware sections and measurement state-machine specification for the Design Document (due Oct 2).

### Record of Work

#### 1. Pre-Fabrication Netlist & DRC Audit
- Audited all 48 pins of `U1` against `DS9826` [5], verifying `VDDA` (`Pin 9`) connects through `FB2` (not shorted directly to `3V3`), `VSSA` (`Pin 8`) ties to GND, `NRST` (`Pin 7`) reaches both `SW1` and `J2 Pin 10`, and `PA0`–`PA3` map sequentially to `MQ-3B` (`CH0`), `MQ135` (`CH1`), `MQ136` (`CH2`), and `MQ138` (`CH3`).
- Verified package footprints for `U1` (`LQFP-48`), `U8` (`DFN-8` with exposed thermal pad), `U6` (`TSSOP-14`), `Q1`–`Q4` (`SOT-23`), `J2` (`2x5 1.27 mm`), and `D3`/`D4` (`SOD-323`).
- Ran KiCad DRC: **0 unrouted nets**, **0 clearance violations**, and verified edge-cut clearance around the `U8` thermal slots and M3 mounting holes (`H1`–`H4`).
- Placed fabrication order for five 2-layer Rev A boards ($35.00).

#### 2. Measurement Cycle State Machine & Fault Specification (Design Document)
With Zhenyu Zhang, I documented the initial measurement state machine (Figure 5) and fault-monitoring rules for Section 2.3.4 and Section 2.5 of the Design Document:
- Planned sequence: `START` $\rightarrow$ `CHECK SENSORS` $\rightarrow$ `WARM-UP` $\rightarrow$ `BASELINE` (60 s) $\rightarrow$ `EXPOSURE` (300 s) $\rightarrow$ `EXTRACT & CLASSIFY` $\rightarrow$ `SEND RESULT` $\rightarrow$ `PURGE` until baseline restores.
- Real-time validity checks: flag `INVALID` (and suppress fruit classification) if any active channel reads open/shorted (`ADC code < 20`, pulled down by `R3`–`R6`), saturated (`ADC code > 3800`), `VREFINT` out of bounds, or `SHT31` CRC-8 fails.
- Submitted the Team 29 Design Document on Oct 2, 2026.

![Figure 5: Initial measurement cycle finite state machine from the Design Document](images/fig07_measurement_fsm.png)
*Figure 5. Initial measurement cycle state machine specifying warm-up, baseline, exposure, classification, UART output, and purge states.*

---

## 2026-10-06 — Design Review, BOM Check, and Parts Ordering

### Objectives
- Incorporate feedback from Design Review with TA Shengkun Cui and course staff.
- Finalize BOM quantities and order control/interface components.
- Prepare a staged power-up and verification checklist for breadboard and Rev A bring-up.

### Record of Work

#### 1. Design Review Takeaways
- **Chemical safety:** Confirmed we must **not** generate toxic $\text{H}_2\text{S}$ or concentrated ammonia in lab to verify `MQ136`/`MQ135`; we will verify sensor response trends using actual fruit headspace inside the closed chamber.
- **Thermal safety:** Accessible enclosure and sensor guard surfaces must remain $\le 45\ ^\circ\text{C}$, and fruit must never physically touch the heated sensor cans.
- **Local readout upgrade:** Discussed adding an off-board `SSD1306` 128x64 $\text{I}^2\text{C}$ OLED module (`0x3C`) on the existing `PB6`/`PB7` $\text{I}^2\text{C}1$ bus so live channel voltages and T/RH can be checked standalone without a PC.

#### 2. Parts Order Verification (My Subsystems)
Confirmed procurement of:
- `U1`: `STM32F072CBT6` (LQFP-48), `U8`: `SHT31-DIS-B2.5KS` (DFN-8)
- `J2`: Samtec `FTSH-105-01-L-DV-K` (2x5 1.27 mm SWD header), `J3` (1x3 UART header), `J4` (1x2 BOOT0 header)
- `SW1`: `PTS810` tactile reset switch, `D2`: green 0805 LED, `D3`/`D4`: `PESD3V3S1BA` SOD-323 ESD diodes
- 0805/1206 passives (`C6`–`C12`, `C15`, `C20`, `R27`–`R33`) and off-board `SSD1306` OLED module ($6.00)
- Development tools: ST-Link programmer and 3.3 V USB-to-UART adapter ($33.00 combined)

#### 3. Planned Bench Verification Checklist
Defined four test groups using lab bench equipment (DMM, 20 MHz oscilloscope, ST-Link):
1. Unpowered continuity / pull-up resistance check (`3V3`–`GND`, `VDDA`–`GND`, `R27`/`R28`).
2. Current-limited 5 V bring-up: `3V3`/`VDDA` DC voltage & AC ripple, `SW1` reset waveform (`t_hold`), SWD connect/flash, `PC13` LED current.
3. Shared $\text{I}^2\text{C}1$ waveform (`V_OL`, `t_r`), `SHT31` strapping and breath test, `OLED` coexistence.
4. `USART1` baud/waveform, `PB0`–`PB2`/`PB10` heater-enable logic levels, open-channel fault flag.

---

## 2026-10-13 — Breadboard MCU, SHT31, and UART Bring-Up Demo

### Objectives
- Bring up the STM32 microcontroller, `SHT31` sensor, `SSD1306` OLED, and UART telemetry stream on a breadboard prototype for the Breadboard Demo.

### Record of Work
- Wired the STM32 minimal circuit on a breadboard alongside Haotian's power/gas-sensor breadboard setup.
- Connected ST-Link over SWD (`SWDIO`, `SWCLK`, `NRST`, `GND`, `3V3`), flashed initial bring-up code via `STM32CubeProgrammer`, and confirmed stable 48 MHz internal `HSI48` operation without an external crystal.
- Verified `SHT31` polling at address `0x44` on `I2C1` (`PB6`/`PB7` with 4.7 k$\Omega$ pull-ups) with CRC-8 checking; confirmed room readings responded immediately when blowing warm humid breath near the sensor.
- Wired the `SSD1306` OLED (`0x3C`) in parallel on `I2C1` and confirmed both devices operated concurrently without address conflict or bus lockup.
- Connected the USB-to-UART adapter (`115200 baud, 8N1`) to `PA9`/`PA10` and verified clean 1 Hz CSV output on the PC serial terminal.
- Passed the Breadboard Demo with TA Shengkun Cui.

---

## 2026-10-20 — Rev A PCB Inspection and SMD Soldering

### Objectives
- Inspect incoming Rev A fabricated PCBs for manufacturing defects.
- Solder the control, environmental sensing, and digital interface components onto Rev A and perform unpowered continuity/resistance checks.

### Record of Work
- Received the five 2-layer Rev A boards (120 mm $\times$ 95 mm). Inspected under microscope: silkscreen legible, solder mask clean, L-shaped milled slots around `U8` cut cleanly without cracking the FR-4 neck.
- Unpowered bare-board continuity check (DMM beep mode): confirmed no shorts between `HEATER_5V`, `ANALOG_5V`, `3V3`, `VDDA`, and `GND`.
- **Staged Soldering Sequence:**
  1. Soldered `U8` (`SHT31-DIS`, DFN-8) first using solder paste and hot air while the surrounding area was clear; verified pin alignment and no bridging under microscope.
  2. Tacked and drag-soldered `U1` (`STM32F072CBT6`, LQFP-48) with liquid flux; inspected all four sides pin-by-pin with microscope and verified continuity from `U1` pins to adjacent decoupling pads and headers.
  3. Populated decoupling caps `C6`–`C12`, `C15`, `C20`, resistors `R27`–`R33`, green LED `D2`, TVS diodes `D3`/`D4`, reset switch `SW1`, and headers `J2`, `J3`, `J4`.
- **Post-Solder Unpowered DMM Checks:**
  - `3V3` to `GND`: high resistance (no short).
  - `VDDA` to `GND`: high resistance (no short).
  - `R27` (`I2C_SCL` pull-up): measured **4.69 k$\Omega$** (target $4.70\text{ k}\Omega \pm 1\%$).
  - `R28` (`I2C_SDA` pull-up): measured **4.71 k$\Omega$** (target $4.70\text{ k}\Omega \pm 1\%$).

---

## 2026-10-27 — Rev A Bring-Up and UART D3 ESD Diode Debugging

### Objectives
- Perform initial current-limited power-up of the assembled Rev A board.
- Verify MCU boot, SWD flashing, reset, shared $\text{I}^2\text{C}1$ (`SHT31` + `OLED`), and `USART1` telemetry link.
- Diagnose and fix any bring-up hardware faults.

### Record of Work

#### 1. Initial Power-Up, SWD, and $\text{I}^2\text{C}1$ Bring-Up
- Powered Rev A from a bench supply at 5.00 V with current limit set to 0.30 A (heaters disabled). Board drew low quiescent current with zero thermal hotspots; `3V3` at `TP2` came up cleanly.
- Connected ST-Link to 10-pin SWD header `J2`: `STM32CubeProgrammer` detected `STM32F072xB` immediately, erased, flashed, and verified Zhenyu's firmware without error.
- Verified `SHT31` (`U8`) and wired `SSD1306` OLED initialized cleanly on `I2C1` and displayed live readings on screen.

#### 2. Debugging Log — Garbled `USART1` Output (`D3` ESD Diode Loading)
- **Symptom:** Connecting the USB-to-UART adapter to `J3` (`Pin 1 GND`, `Pin 2 TX`, `Pin 3 RX`) at 115,200 baud 8N1 produced only garbled characters in the PC serial terminal.
- **Checks Performed:**
  1. Verified baud rate (115,200), framing (8N1), TX/RX crossover, and common GND on `J3` — all correct.
  2. Probed `J3 Pin 2` (`UART_TX`) with a logic analyzer: observed periodic 1 Hz burst transitions, confirming the STM32 `USART1` peripheral was actively transmitting.
  3. Measured idle DC voltage on `J3 Pin 2` (`UART_TX`) with a DMM: read only **~0.8 V** instead of the expected **~3.3 V** idle-high UART level.
- **Root-Cause Analysis:** On the `UART_TX` net (`PA9` $\rightarrow$ `J3 Pin 2`), the only shunt element to ground is bidirectional ESD diode `D3` (`PESD3V3S1BA`, SOD-323). Pulling an active 3.3 V CMOS push-pull output down to ~0.8 V indicated severe low-impedance loading in the `D3` branch (either a damaged ESD part, assembly fault, or solder bridge under the SOD-323 pads).
- **Corrective Action & Retest:** Desoldered `D3` from `UART_TX` and remeasured `J3 Pin 2` with the DMM. Idle voltage immediately jumped to **3.25 V**. Reconnected the USB-to-UART adapter to the PC: clean, readable 1 Hz CSV telemetry frames streamed immediately with zero framing errors.
- **Follow-up Note:** Removing `D3` isolated the fault to the protection branch and unblocked development; documented this issue for the Final Report (Section 2.9 & 5.3) so any future PCB revision inspects the assembly/component and restores ESD protection on `UART_TX`.

---

## 2026-11-03 — Modular Bench Verification, Progress Demo, and Rev B Study

### Objectives
- Execute complete modular bench verification (MCU rails, reset timing, LED current, $\text{I}^2\text{C}1$ waveforms, `SHT31` & OLED coexistence, `USART1` waveform, heater GPIOs, open-channel fault) on Rev A prior to Progress Demo.
- Record Rev B hardware upgrade study for the Nov 4 Individual Progress Report and evaluate whether to migrate hardware mid-semester.

### Record of Work

#### 1. Rev A Modular Bench Verification Results (3 Sensors Installed: `MQ-3B`, `MQ135`, `MQ136`)
At this milestone, `U5` (`MQ138`, channel 4) had not yet arrived, so `CH4` (`PA3`) was pulled down by `R6 = 10 kOhm`, allowing direct verification of open-sensor fault flagging alongside active channels 1–3. Instruments: bench DMM, 20 MHz digital storage oscilloscope, ST-Link debugger, and PC serial monitor.

| ID | Requirement / Check | Bench Procedure & Test Point | Target | Measured Result (Rev A) | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| M1 | `3V3` and `VDDA` stay within $3.30\text{ V}\pm 5\%$ (<30 mV p-p ripple) and match firmware `vdda_mv` | 5 V USB-C adapter, 3 heaters ON; DMM at `C6`–`C10` (`3V3`) and `C11`–`C12` (`VDDA`), 20 MHz AC-coupled scope, compare with UART `vdda_mv` | 3.135–3.465 V; diff $\le 20$ mV; ripple <30 mV p-p | `3V3` = **3.246 V DC**, `VDDA` = **3.246 V DC** (0 mV diff); firmware `vdda_mv` = **3246 mV**; ripple $\approx$ **10 mV p-p** | PASS |
| M2 | `NRST` holds low $\ge 20\ \mu\text{s}$ upon releasing `SW1` and cleanly reboots `U1` | DMM on `J2 Pin 10` (`NRST`) released/pressed; scope across `C20` (100 nF) over 10 consecutive resets | 3.25 V / 0.00 V; $t_{\text{hold}} \approx 0.96$ ms; 10/10 clean | **3.246 V** released, **0.002 V** pressed; exponential rise $t_{\text{hold}} \approx$ **0.95 ms** (matches Eq. 1); **10/10** clean reboots | PASS |
| M3 | SWD header `J2` supports repeatable flash & debug | Flash firmware via `STM32CubeProgrammer` + ST-Link, verify flash, confirm boot | Flashes & verifies cleanly | Connects, flashes, verifies every cycle; immediate startup | PASS |
| M4 | Status LED `D2` (`PC13`) draws <3.0 mA and is clearly visible | Drive `PC13` high; measure DC drop across `R31` (1.0 k$\Omega$) with DMM | $I_{\text{D2}} \approx 1.25$ mA (<3.0 mA) | $V_{R31} =$ **1.24 V** $\Rightarrow I_{\text{D2}} =$ **1.24 mA** (58% margin); bright green | PASS |
| I1 | $\text{I}^2\text{C}1$ pull-ups `4.7 kOhm` $\pm 1\%$; Fast-Mode rise time $t_r \le 300$ ns | Unpowered DMM on `R27`/`R28`; scope on `PB6`/`PB7` with `U8` + `SSD1306` active | 4.70 k$\Omega \pm 1\%$; $V_{\text{OL}} < 0.4$ V; $t_r \le 300$ ns | **4.69 k$\Omega$ / 4.71 k$\Omega$**; $V_{\text{OL}} =$ **0.14 V**, high **3.25 V**, $t_r \approx$ **210 ns** | PASS |
| I2 | `U8` strapping correct and realistic T/RH response | DMM on `U8 Pin 6` (`nRESET`) & `Pin 2` (`ADDR`); room air then warm humid breath | Pin 6 = 3.25 V, Pin 2 = 0 V; positive breath response | Pin 6 = **3.246 V**, Pin 2 = **0.001 V**; room **23.6 °C / 48.5% RH** $\rightarrow$ breath **>28 °C / >75% RH** in seconds | PASS |
| I3 | `SSD1306` OLED (`0x3C`) coexists with `U8` (`0x44`) on `I2C1` | Run full sampling firmware for 15 min; compare OLED readings vs. PC UART | No bus freeze or corruption | Clean 1 Hz updates for 15 min, exact match with UART, zero bus conflict | PASS |
| I4 | Milled thermal island limits parasitic heater self-heating on `U8` | Log `U8` temperature before enabling 3 heaters and after 10 min continuous run | Documented repeatable offset | `U8` rose by **~1.8 °C** over 10 min with 3 heaters ON | PASS |
| S1 | `USART1` (`J3`, after `D3` removal) outputs clean 115,200 baud frames matching DMM | Scope on `J3 Pin 2` (`UART_TX`); compare CSV mV vs. DMM at `TP4`–`TP7` | Bit width 8.68 $\mu\text{s}$; match within 10 mV | Bit width **8.69 $\mu\text{s}$**, sharp **0–3.25 V** edges; CSV matched DMM within **6 mV** | PASS |
| S2 | Heater-enable GPIOs (`PB0`–`PB2`, `PB10`) stay at 0 V in reset, $\ge 3.0$ V active | DMM on `Q1`–`Q4` gates during power-up, held reset (`SW1`), and active run | 0.0 V reset; $\ge 3.0$ V enabled | **0.00 V** during power-up & reset; **3.24 V** when enabled by firmware | PASS |
| S3 | Unpopulated channel reads <20 ADC codes to trigger open-sensor flag | Observe unpopulated `CH4` (`PA3`) and active `CH1`–`CH3` over 60 s CSV log | `adc3 < 20` codes | `CH4` read **0 ADC codes (0 mV)**; active `CH1`–`CH3` baseline std dev **<0.05%** over 60 s | PASS |

Completed the Progress Demo with live multi-channel CSV streaming and working standalone `I2C` OLED readout.

#### 2. Rev B Exploration Study (Individual Progress Report, Nov 4) & Platform Decision
For my Nov 4 Individual Progress Report, I also drafted a 4-layer Rev B board design (`ElectronicNose_RevB.kicad_pcb`) to explore three quality-of-life upgrades: (1) native USB-C DFU flashing by routing `J1` `D+`/`D-` to `PA12`/`PA11` with tactile button `SW2`, (2) a dedicated 4-pin `J5` header for the OLED, and (3) a 4-layer stackup (`F.Cu / GND / GND / B.Cu`) to preserve unbroken return planes beneath the USB differential pair (Figures 6 and 7).

![Figure 6: Rev B study schematic diagram of control and interface subsystems](images/fig03_mcu_subsystems_schematic.png)
*Figure 6. Block schematic from the Nov 4 Rev B hardware expansion study showing reset, boot, SWD, shared I2C1, and UART blocks.*

![Figure 7: Rev B PCB floorplan study showing thermal-isolation island coordinates](images/fig06_pcb_floorplan_thermal_island.png)
*Figure 7. Floorplan plot from the Rev B layout study illustrating top-row sensor/MOSFET placement, middle AFE zone, lower-center MCU core, and bottom-right SHT31 thermal island.*

**Engineering Decision:** Because Rev A passed every core functional and bench requirement (M1–M4, I1–I4, S1–S3) and SWD `J2` already handled firmware flashing reliably, the team decided **not** to block November data collection waiting on Rev B assembly and bring-up. We committed to Rev A as our final demonstration hardware so we could maximize fruit dataset collection and end-to-end validation time.

---

## 2026-11-10 — MQ138 Installation, 4-Heater Power Check, and Chamber Update

### Objectives
- Install the fourth gas sensor `U5` (`MQ138`) on Channel 4 (`PA3`) of the Rev A board.
- Re-verify total power draw, 3.3 V rail regulation, and 4-channel analog scaling under full 4-heater load.
- Finalize the physical chamber and trial timing procedure for high-throughput fruit data collection.

### Record of Work

#### 1. Full 4-Heater Power & Channel-4 Verification
- Soldered `U5` (`MQ138`) into the top-right sensor socket and powered the board from a regulated 5 V USB-C supply.
- Measured full-system electrical parameters during 10-minute continuous operation (all 4 heaters ON, 10 Hz ADC acquisition, 1 Hz SHT31/OLED/UART active):
  - **5 V input rail:** `5.0 V`
  - **Total input current:** **0.76 A** (below the 1.0 A specification; matches the nominal 4-heater calculation $I_H = 4 \times 5.0\text{ V} / 29\ \Omega \approx 0.69\text{ A}$ plus ~70 mA logic/OLED load).
  - **3.3 V logic rail at `TP2`:** **3.28 V** (0.6% below nominal 3.30 V, well inside the $\pm 5\%$ tolerance of 3.135–3.465 V).
- Disconnected each sensor output in turn and injected bench DC voltages from 0 V to 5.0 V into each conditioning channel, recording `TP4`–`TP7`: confirmed all four channels followed the $K = 0.600$ scaling within 0–3.3 V, and changing one channel's input caused zero reading shift on the other three channels (zero crosstalk).

#### 2. Practical Iteration: Chamber Geometry & Measurement Timing
Testing the original 60 s baseline + 300 s exposure schedule (6+ minutes per sample plus purge) severely restricted how many independent fruit specimens we could collect in a lab session. We tested a simpler physical fixture and shorter timing:
- **Chamber:** Switched from a custom rectangular box + manual purge fan to a compact **plastic bowl with a removable lid** (Figure 8). The PCB mounts on the underside of the lid with sensors facing down into the enclosed air above the fruit (zero physical contact), and the `SSD1306` OLED sits on top of the lid for immediate viewing.
- **Timing & Recovery:** After a routine ~60 s warm-up, each trial uses **~10 s empty-chamber baseline** and **~60 s fruit exposure**, followed by removing the fruit and **hand-fanning the open chamber for ~10 s**. Bench traces showed channels began returning toward baseline within **2–3 s** of opening and fanning, making the separate purge fan unnecessary.

![Figure 8: Plastic bowl chamber with removable lid and top-mounted OLED display](images/fig08_chamber_setup.png)
*Figure 8. Final physical test chamber during a banana trial, showing the removable lid and top-mounted SSD1306 OLED readout.*

---

## 2026-11-17 — Fault-Injection Tests and Fruit Headspace Data Collection

### Objectives
- Verify end-to-end data logging completeness and `INVALID` fault-blocking behavior between STM32 firmware and the Windows host program.
- Collect labeled fruit headspace recordings across banana, apple, and pear specimens.

### Record of Work

#### 1. Data-Logging & Fault-Injection Verification
- Verified saved CSV trial files against transmitted 1 Hz UART packets: every file recorded elapsed time, cycle state, all four gas channel voltages (mV), `SHT31` temperature ($^\circ\text{C}$), relative humidity (% RH), specimen ID, pre-assigned visual label, and validity status.
- Executed deliberate hardware/data fault injections with Zhenyu:
  1. Disconnected `SHT31` (`U8`) / corrupted environment reading.
  2. Forced an open/out-of-range ADC channel (`< 20` or `> 3800` codes).
  3. Interrupted UART records mid-trial.
- **Result:** In every fault case, the firmware flagged the record invalid and the Windows host application refused to output a fruit classification, displaying `INVALID` with the corresponding fault reason.

#### 2. Fruit Headspace Data Collection Protocol
- Collected repeatable headspace recordings across **banana**, **apple**, and **pear** specimens (building up to 45 training recordings per fruit type plus separate held-out test sets).
- Enforced strict pre-measurement visual labeling (never relabeling specimens after seeing gas voltages):
  - Bananas: non-rotten vs. rotten reference conditions (for binary validation) and three display categories (`Fresh`, `Normal`, `Suspected Spoiled`).
  - Apples: fresh vs. visibly oxidized (positive reference for `Suspected Spoiled`).
- Handled spoiled fruit wearing gloves in the closed chamber and disposed of spoiled specimens in sealed waste.

---

## 2026-11-24 — Initial Transient Analysis, Hardware Checks, and PC Classifier Split

### Objectives
- Diagnose initial response spikes observed in recorded banana traces.
- Recheck hardware voltage ranges across recorded fruit trials and finalize the MCU-vs-PC processing split.

### Record of Work

#### 1. Lid-Opening Initial Transient Observation
Inspecting raw banana CSV replays in the Windows GUI (Figure 9) revealed a sharp, short-lived spike on the alcohol channel (`CH0`, `MQ-3B`) immediately after lifting the lid and inserting the fruit. As plotted in Figure 10 (`banana_20261120_130511_d3b0c177.csv`, baseline 984.5 mV), the raw opening transient reached **+68.5 mV** (records 13–23), which is **69% higher** than the sustained smoothed peak of **+40.5 mV** over records 23–52.

To prevent lid-handling speed from distorting peak features, the banana pipeline detects a sustained rise on at least two channels, **skips the first 10 records** after onset, and extracts features from the next 30 records. For apples (whose volatile response is roughly 4–5x smaller than bananas), analysis begins immediately after the 10-second baseline without skipping.

![Figure 9: Windows host GUI replaying a fresh banana recording](images/fig09_gui_replay_banana.png)
*Figure 9. Windows host program replaying a recorded fresh banana trial (score 0.314, `Fresh`), showing live 4-channel traces and the shaded skipped initial transient.*

![Figure 10: Alcohol-channel response showing excluded initial transient window](images/fig10_transient_window.png)
*Figure 10. Alcohol-channel (`CH0`) response illustrating why records 13–23 (raw peak +68.5 mV) are excluded in favor of the smoothed window records 23–52 (+40.5 mV).*

#### 2. Architecture Decision: PC Logistic Regression vs. STM32 Onboard Classifier
Originally, our Design Document planned fixed thresholds in STM32 flash. During November testing, keeping feature extraction and classification in the Windows C#/Python host proved far better for engineering verification: we could inspect raw traces, verify outlier filtering, and retrain quickly without reflashing the MCU.

For channel $c$, the baseline $b_c$ is the median of the first 8 valid records, giving $r_c(n) = v_c(n) - b_c$. After outlier removal and smoothing, standardized peak rise $P_c$, raw slope $S_c^{\text{raw}}$, and smoothed slope $S_c^{\text{sm}}$ are blended:

$$
x_c = 0.90\,z(P_c) + 0.05\,z(S_c^{\text{raw}}) + 0.05\,z(S_c^{\text{sm}}) \tag{9}
$$

Channel weights are `(0.8, 0.1, 0.1)` across Alcohol / Organic / Sulfides for banana and `(0.25, 0.25, 0.25, 0.25)` across all four channels for apple, normalized by training-set RMS to produce a single scalar $q$, mapped via logistic regression (fitted with L2 penalty 0.25 via Newton's method):

$$
s = \frac{1}{1 + \exp[-(\beta_0 + \beta_1 q)]} \tag{10}
$$

Because the final classifier fits only **two parameters** ($\beta_0, \beta_1$) rather than an overparameterized 49-parameter MLP, it resists overfitting on our dataset and can be ported directly onto the STM32F072 flash in a future revision with zero hardware changes.

#### 3. Hardware Dynamic-Range Recheck
Reviewed recorded channel voltages across fresh and spoiled fruit trials: ADC voltages stayed between **0.80 V and 2.43 V**, comfortably inside the 0–3.3 V linear conversion range with zero saturation or clipping.

---

## 2026-12-01 — Six-Hour Thermal Safety Test and Final System Verification

### Objectives
- Conduct an extended thermal safety test exceeding the 30-minute requirement.
- Run live end-to-end classification trials and compile final verification metrics against all High-Level Requirements.

### Record of Work

#### 1. Six-Hour Extended Thermal Safety Verification
Operated the fully assembled Rev A board continuously inside the closed chamber fixture for **6 hours** (12x the 30-minute Design Document target) with all four MQ heaters active and acquisition/UART running.
- Measured the sensor metal mesh caps and all accessible exterior surfaces: highest measured accessible surface temperature was **~35 °C**, leaving a **10 °C safety margin** below the 45 °C requirement.
- Confirmed physical separation: fruit at the bottom of the bowl cannot touch the heated sensor cans mounted under the lid.

#### 2. Live End-to-End Test & Final Classification Verification
Ran live spoiled-banana bench demonstrations (Figure 11) confirming real-time plotting, CSV saving, and accurate classification (`Suspected Spoilage`, score `1.000`).

![Figure 11: Live spoiled banana test result on host laptop](images/fig11_live_spoilage_test.png)
*Figure 11. Live end-to-end bench test of a spoiled banana producing a score of 1.000 (`Suspected Spoilage`) with elevated responses across all four channels.*

Compiled final sensor-response and classification results across the held-out test sets (Figure 12 and Table below):
- **Distinct Fruit & Stage Responses (HLR 1 & HLR 2):** Rotten bananas increased the alcohol channel median peak rise by ~2.0x (**186.3 mV vs. 93.2 mV**), organic-vapor by ~1.7x (**120.9 vs. 71.7 mV**), and sulfides by ~1.6x (**94.3 vs. 60.5 mV**). Oxidized apples increased all four channels by **1.9x–2.3x** over fresh apples (alcohol **41.6 vs. 17.9 mV**), with noticeably smaller absolute amplitudes than bananas.
- **Classification Accuracy at 0.5 Cutoff (HLR 3, Target $\ge 70\%$):**

| Fruit | Training Set | Independent Test Set | Correct / Total | Accuracy | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Banana | 45 | 44 (21 non-rotten, 23 rotten) | 38 / 44 | **86.4%** | 20/21 non-rotten, 18/23 rotten (21.7% missed-spoilage rate); UI maps $s$ into 3 classes (`<0.35`, `0.35–0.55`, `>=0.55`) |
| Apple | 45 | 20 distinct apples (10 fresh, 10 oxidized) | 17 / 20 | **85.0%** | 9/10 fresh, 8/10 oxidized; exceeds 70% specimen-level target; UI maps $s$ into 2 classes (`<0.5`, `>=0.5`) |
| Pear | 45 | 2 (1 good, 1 spoiled) | — | Exploratory | Response spot check only; no accuracy claim |

![Figure 12: Median smoothed peak rise across banana and apple test sets](images/fig12_median_peak_rise.png)
*Figure 12. Final median smoothed peak rise by condition for (a) 44 banana test recordings and (b) 20 distinct apple test specimens.*

All subsystem and high-level requirements in the Requirement and Verification (R&V) table passed.

---

## 2026-12-07 — Final Demonstration, Presentation Outline, and Final Report

### Objectives
- Complete the Final Lab Demonstration and Oral Presentation.
- Finalize Team 29's Final Report (including my weekly schedule and verification review) and upload this lab notebook to GitHub.

### Record of Work

#### 1. Final Demonstration
Demonstrated the complete Rev A electronic nose system live to TA Shengkun Cui and course staff:
- Showed 5 V USB-C power-up (0.76 A draw, 3.28 V logic rail), standalone `SSD1306` OLED readout (`I2C1` shared with `SHT31`), 1 Hz CSV telemetry over `USART1`, `INVALID` fault blocking, and live fruit-headspace classification on the Windows host application.

#### 2. Final Presentation & Written Report Outline
Organized our oral presentation and Final Report (`ECE445_Team29_Final_Report_v62.pdf`) into the following structure:
1. **Introduction:** Household fruit-spoilage problem, electronic-nose concept, 4 core functions, 3 high-level requirements, top-level block diagram, and changes since Design Review.
2. **Design:** Bowl chamber & 10 s / 60 s procedure, 2-layer Rev A PCB, power tree (Eq. 1), gas sensing (Eq. 2), signal conditioning (Eq. 3–4), `STM32F072` control & `VREFINT` calibration (Eq. 5), interface & host GUI, signal processing & logistic regression (Eq. 6–8), and key trade-offs/debugging (`D3` UART fault, lid transient, PC classifier).
3. **Verification:** Power (`0.76 A`, `3.28 V`), 6-hour thermal safety (`~35 °C`), sensor response trends (Figure 12), signal conditioning, data logging / `INVALID` handling, and test-set accuracy (`86.4%` banana, `85.0%` apple).
4. **Costs & Schedule:** Labor (`3 x 70 h x $45/h x 2.5 = $23,625`), retail parts (`$221.30`, total `$23,846.30`), and 14-week team schedule (Table 8).
5. **Conclusion, Ethics & Future Work:** Accomplishments, 21.7% banana missed-spoilage limitation, restoring `D3` UART ESD protection, testing in cold/humid refrigerator environments, automating cycle timing, porting the 2-parameter classifier to STM32 flash, and IEEE Code of Ethics compliance.

#### 3. Final Report & Repository Sign-Off
- Verified my 14-week schedule entries in Section 4.4 (Table 8), total 70-hour labor estimate (Table 6), and Rev A BOM (Appendix B).
- Reviewed the final compiled report (`ECE445_Team29_Final_Report_v62.pdf`, 18 pages of main body text, within the 20-page ECE 445 limit) and prepared this Markdown lab notebook and `images/` assets for upload to the team GitHub repository.

---

## References

[1] T. Wang, Y. Song, L. Lai, D. Fang, W. Li, F. Cao, and E. Su, "Sustaining freshness: Critical review of physiological and biochemical transformations and storage techniques in postharvest bananas," *Food Packaging and Shelf Life*, vol. 46, Art. no. 101386, Dec. 2024, doi: `10.1016/j.fpsl.2024.101386`.  
[2] J. W. Gardner and P. N. Bartlett, "A brief history of electronic noses," *Sensors and Actuators B: Chemical*, vol. 18, no. 1–3, pp. 211–220, Mar. 1994, doi: `10.1016/0925-4005(94)87085-3`.  
[3] Zhengzhou Winsen Electronics Technology Co., Ltd., "MQ Sensor Series," [Online]. Available: https://www.winsen-sensor.com/mq-sensor.html  
[4] Microchip Technology Inc., *MCP6001/1R/1U/2/4: 1 MHz, Low-Power Op Amp*, Datasheet DS20001733L. [Online]. Available: https://ww1.microchip.com/downloads/aemDocuments/documents/MSLD/ProductDocuments/DataSheets/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf  
[5] STMicroelectronics, *STM32F072x8/STM32F072xB Arm-Based 32-Bit MCU Datasheet*, Document DS9826, Rev. 6, Sep. 2019. [Online]. Available: https://www.st.com/resource/en/datasheet/stm32f072cb.pdf  
[6] Sensirion AG, *Datasheet SHT3x-DIS: Humidity and Temperature Sensor*, Version 7, Dec. 2022. [Online]. Available: https://sensirion.com/media/documents/213E6A3B/63A5A569/Datasheet_SHT3x_DIS.pdf  
[7] NXP Semiconductors, *UM10204: I2C-Bus Specification and User Manual*, Rev. 7.0, Oct. 2021. [Online]. Available: https://www.nxp.com/documents/user_manual/UM10204.pdf  
[8] Solomon Systech Limited, *SSD1306: Advance Information — 128 x 64 Dot Matrix OLED/PLED Segment/Common Driver with Controller*, Rev. 1.1, Apr. 2008. [Online]. Available: https://www.solomon-systech.com/en/product/SSD1306  
[9] Nexperia B.V., *PESD3V3S1BA: Low Capacitance Bidirectional ESD Protection Diode*, Product Data Sheet. [Online]. Available: https://www.nexperia.com/product/PESD3V3S1BA  
[10] IEEE, "IEEE Code of Ethics." [Online]. Available: https://www.ieee.org/about/corporate/governance/p7-8.html
