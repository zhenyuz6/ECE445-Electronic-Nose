# Lab Notebook — Haotian Li

**Project:** Electronic Nose for Fruit Condition Monitoring
**Course:** ECE 445, Fall 2026 — Team 29
**Team:** Haotian Li, Haoran (Torres) Zhang, Zhenyu Zhang
**TA:** Shengkun Cui

My parts of the project: power and sensor subsystems, the rest of the PCB, hardware sections of the design doc, breadboard demo hardware, soldering and bring-up, and support for data collection, modeling and the final report.

---

## Week of Sep 7 — Architecture and power subsystem

### 2026-09-08

**Objective:** Settle the architecture and choose sensors.

We decided to use an array of four MQ gas sensors instead of one sensor, since none of them is selective enough alone. The combined response works like a fingerprint. The four sensors are MQ-3B (ethanol), MQ135 (NH₃ / general VOCs), MQ136 (H₂S) and MQ138 (other VOCs). We added an SHT31 to log temperature and humidity, because MQ readings drift with both.

I took the power subsystem.

![Figure 1](block_diagram.png)
*Figure 1. Board-level block diagram.*

— H.L.

### 2026-09-10

**Objective:** Power design.

Everything runs from USB-C 5 V. The heaters are the main load, around 0.65 A for all four, so I set the budget at under 1 A. The heaters run directly from 5 V. A ferrite bead separates them from the "clean" 5 V that the sensors are measured against, so heater switching noise doesn't show up in the gas reading. An LDO makes 3.3 V for the MCU.

For protection I used a resettable fuse and a TVS diode at the input. I put the TVS right after the fuse and close to the connector. That way a spike is clamped before it spreads across the board, and if the TVS has to conduct for a long time, the fuse opens first instead of the TVS burning. I also added the 5.1 kΩ CC resistors, without which a USB-C charger won't give any power.

![Figure 2](schematic_power.png)
*Figure 2. Power subsystem schematic.*

— H.L.

---

## Week of Sep 14 — Sensor subsystem

### 2026-09-15

**Objective:** Design one sensor channel and copy it four times.

The sensor side is at 5 V but the ADC only takes 3.3 V, so I scaled the signal down to about 3 V with a resistor divider and then buffered it with an op-amp before the ADC. I kept the divider resistors large so they barely load the sensor. I also added a small capacitor to remove fast noise, since the gas response takes seconds anyway.

— H.L.

### 2026-09-17

**Objective:** Heater control.

Each heater is switched by its own MOSFET so the firmware can turn heaters on and off. I added a pull-down on each gate. Without it, the heaters could turn on by themselves while the MCU is in reset or being programmed. I also added test points on the power rails and the four ADC inputs for bring-up later.

![Figure 3](schematic_channel.png)
*Figure 3. One channel (CH0): (a) heater switch, (b) sensing, scaling and buffering into the ADC.*

— H.L.

---

## Week of Sep 21 — PCB layout

### 2026-09-22

**Objective:** Placement and routing.

The four sensors go in a row along the top. Each channel's parts sit directly below its sensor with the same layout, so all four channels behave the same. Power entry is in one corner and the MCU is in the middle. Heater and power traces are wider than signal traces.

I put the temperature/humidity sensor in the opposite corner from the heaters and cut slots around it. Otherwise it would read the warm board instead of the air.

![Figure 4](pcb_revA_layout.png)
*Figure 4. Rev A placement.*

— H.L.

---

## Week of Sep 28 — First PCB order and design document

### 2026-09-29

Ran DRC and went through the schematic with Torres, checking the sensor pinouts twice because they are easy to swap. Submitted the Rev A order.

### 2026-10-01

Wrote the hardware sections of the design document. The main requirements for my parts: under 1 A total, 3.3 V within 5%, ADC input never above 3.3 V, and surfaces at or below 45 °C.

— H.L.

---

## Week of Oct 5 — Design review and breadboard hardware

### 2026-10-06

At the design review we were asked to be clear about what runs on the MCU vs. the PC, and how we'd split training and test data. Parts ordered.

While waiting for the PCB, I built a breadboard version with three sensor modules (MQ-3, MQ-135, MQ-136) on an Arduino, to check that the sensors actually respond to fruit.

— H.L.

---

## Week of Oct 12 — Breadboard demo

### 2026-10-13

All three sensors responded to fruit in a closed container, each with a different shape. Two things I noticed here mattered later:

- The baseline was different every power-up and drifted with the room, so absolute voltage isn't reliable. We need to compare against a baseline taken in each trial.
- Opening the container and putting the fruit in causes a quick bump before the real response.

### 2026-10-15

Breadboard demo with the TA went well.

— H.L.

---

## Week of Oct 19 — PCB assembly

### 2026-10-20

Rev A boards arrived. I checked for shorts on the bare board, then soldered the power section first and powered it up before placing the MCU. If something is wrong in the power section, I only lose cheap parts.

### 2026-10-22

Soldered the MCU and the analog section. The MCU was detected over SWD and Zhenyu loaded the bring-up firmware.

— H.L.

---

## Week of Oct 26 — Bring-up

### 2026-10-27

Soldered the sensors and heaters, then turned the heaters on one at a time and watched the current step up. The 3.3 V rail measured 3.28 V. With all four heaters on, the board drew 0.76 A. The hottest surfaces are the sensor mesh caps, at about 40 °C after warm-up. That's under the 45 °C limit, but not by much.

### 2026-10-29

**Problem:** The MCU was running and the PC found the COM port, but the UART data was unreadable.

A COM port showing up only proves the adapter is plugged in, not that the board signal reaches it. The logic analyzer showed TX was toggling, so the MCU was sending. But the idle line measured only about 0.8 V instead of 3.3 V. The only path to ground on that line was the ESD diode D3, so it had to be leaking. After I removed D3, the link worked. Next revision needs ESD protection on UART again, with a part whose leakage is checked first, plus test points directly on TX/RX.

![Figure 5](revA_bringup.jpg)
*Figure 5. Rev A during bring-up.*

— H.L.

---

## Week of Nov 2 — Progress demonstration

### 2026-11-03

Showed the full chain at the progress demo: board, four channels plus temperature/humidity, UART, then plots on the PC. We ordered Rev B with USB programming and an OLED connector. Rev A stays as the data-collection board.

— H.L.

---

## Week of Nov 9 — Data collection

### 2026-11-10

We fixed a procedure so every trial is done the same way. First warm up until the empty chamber is stable. Then record about 10 s without fruit, put the fruit in and record about 60 s. Finally remove the fruit and fan the open chamber (a plastic bowl with a lid) by hand for about 10 s. The readings usually came back to baseline within 2–3 s, so we didn't need the purge fan we had planned.

### 2026-11-12

Recorded bananas (green, ripe, rotten).

**Problem:** Samples of the same condition looked very different, and even the same banana recorded twice could differ. I think the causes are differences between individual fruits, room temperature and humidity changing between sessions, how the fruit was put in, and the chamber not being fully cleared after a rotten sample. The conclusion was that raw voltages can't be compared between trials. We need to look at how much and how fast each channel rises from its own baseline.

— H.L.

---

## Week of Nov 16 — Data collection and features

### 2026-11-17

Worked with Zhenyu on the features. We subtract each trial's own baseline, which removes most of the session-to-session offset. We skip the insertion bump and only use a fixed window after the real rise starts. Spikes are removed and the curve is smoothed. Each channel then gives a peak rise and early slope.

We also found that one channel in older recordings had an extra scaling factor from an earlier logger version. We recomputed it from the raw ADC values so all channels are consistent.

### 2026-11-19

Collected more bananas, plus apples (fresh vs. oxidized) and a few pears. The apple response is much weaker than the banana response, so the apple model uses all four channels. I labeled every recording with which physical fruit it came from, not only its condition.

— H.L.

---

## Week of Nov 23 — Model training

### 2026-11-24

We trained one logistic-regression model per fruit, which outputs a score from 0 to 1.

The main issue was that many recordings come from only a few fruits. With a random split, the same banana ends up in both training and testing, and accuracy looks better than it really is. So we held out one whole fruit group at a time. Banana came out at 38/44 correct (86.4%). Most of the mistakes were rotten bananas called non-rotten.

Apple got 17/20 (85%), but there were only two physical apples. That means it is not a test on new apples, and we need to say so clearly in the report.

— H.L.

---

## Week of Nov 30 — Integration and live tests

### 2026-12-01

The whole flow now runs in one Windows program. You pick the fruit and start, insert the fruit, then press finish, and the score is shown and the CSV is saved. I tested bad cases too. Invalid data is not classified. Starting a new trial before the chamber recovers gives unreliable results, so the GUI tells the user to wait.

![Figure 6](gui_apple_replay.png)
*Figure 6. Detector GUI (replay of an existing apple recording).*

### 2026-12-03

Did live runs with banana and apple, and the results matched the offline numbers. Wrote a short demo-day checklist: proper 5 V adapter, warm-up, fan the chamber between trials.

— H.L.

---

## Week of Dec 7 — Final demo, presentation, report

### 2026-12-08

Worked on the final slides and report (hardware, verification, challenges, conclusion). What I'd change in a redesign:

- Data quality matters more than the model. Baseline subtraction, a fixed response window and grouping by fruit helped far more than any change to the classifier.
- We need more fruits across more days, especially apples.
- On the hardware side: UART test points and ESD protection again, a longer thermal test, and an automatic measurement cycle in firmware.
- The score is a condition estimate, not a food-safety test.

— H.L.

