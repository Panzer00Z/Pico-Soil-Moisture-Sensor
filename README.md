<div align="center">

# Pico Soil Moisture Sensor

**A breadboard prototype that reads a capacitive soil probe and reports the moisture level.**

<p><img src="https://img.shields.io/badge/Prototype%20-%20working%20on%20the%20bench-57606a" alt="Prototype - working on the bench" height="20"></p>

<p><img src="https://img.shields.io/badge/Raspberry%20Pi%20Pico-0969da" alt="Raspberry Pi Pico" height="20"> <img src="https://img.shields.io/badge/KiCad-0969da" alt="KiCad" height="20"> <img src="https://img.shields.io/badge/ADC-0969da" alt="ADC" height="20"> <img src="https://img.shields.io/badge/Sensor-0969da" alt="Sensor" height="20"> <img src="https://img.shields.io/badge/OLED-0969da" alt="OLED" height="20"> <img src="https://img.shields.io/badge/Breadboard-0969da" alt="Breadboard" height="20"></p>

<img src="photos/01-probe-pico-and-display.jpg" width="880" alt="The capacitive soil moisture probe, the Raspberry Pi Pico and the display module on a solderless breadboard, wired with jumper leads">

</div>

---

## At a glance

|  |  |
|---|---|
| **Focus** | Sensor and signal conditioning |
| **Started** | Not recorded |
| **Status** | Prototype - working on the bench |
| **Core hardware** | Raspberry Pi Pico, capacitive soil moisture sensor, SH1106 OLED |
| **Design tools** | KiCad, breadboarding, soldering, bench instrumentation |
| **Scope** | Schematic capture, signal conditioning and bench bring-up |

## Overview

A small sensor node: a capacitive soil moisture probe read by a Raspberry Pi Pico and reported on a local display. Capacitive probes are used instead of the resistive ones because they do not corrode in wet soil and they do not put a DC path through the probe.

The work here is mostly in the signal conditioning and the calibration. The probe hangs off the breadboard on a four-wire connector, its analog output is conditioned and trimmed, and the Pico's own 12-bit ADC does the reading - no external converter needed.

A 1.3&nbsp;inch SH1106 OLED on I2C gives the node a local readout, and everything is currently on a solderless breadboard with the circuit diagram captured alongside it.

### Goals

- Read a capacitive soil moisture probe reliably rather than chasing drift.
- Condition the probe output into the ADC's input range.
- Provide a calibration point so the reading means something in a real pot of soil.
- Give the node a local display so it can be read without a serial terminal.
- Keep the whole thing on one breadboard so it can be reconfigured quickly.

### Planning and design

The probe's analog output is conditioned before it reaches the ADC: a series resistor and a trimmer set the level, which is what makes the reading interpretable rather than just a number.

A second trimmer and the surrounding network cover the supply side, with an inductor and bulk capacitors filtering each rail so the reading does not move when the supply does.

The decoupling close to the ADC was the subject of a second pass; without it the readings picked up enough noise to make the calibration unstable.

The OLED sits on I2C, which keeps the display bus separate from the analog side of the circuit, so the two do not have to be multiplexed in software.

The Pico's status LED gives a quick visual confirmation that the node is alive without needing a serial terminal attached.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Capacitive probe rather than a resistive one | Resistive probes corrode in wet soil and inject a DC current into it. The capacitive version lasts far longer and does not affect what is growing. |
| Use the Pico's own ADC instead of an external converter | The RP2040 already has a 12-bit ADC, so adding a separate ADC module would only add cost and another bus to share. |
| Adjustable trimmers for calibration | Soil type changes the readings far more than any fixed divider can accommodate. |
| SH1106 OLED on I2C for the readout | A local display means the node can be used without a laptop, and I2C keeps the display bus off the analog side of the board. |
| Breadboard rather than a PCB | The circuit is still being tuned, and the breadboard makes each change a matter of moving one jumper. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Raspberry Pi Pico | Reads the probe output over its own ADC | 1 |
| Capacitive soil moisture sensor | Corrosion-resistant probe, 3.3-5.5 V | 1 |
| SH1106 OLED module | 1.3 inch, 128x64, I2C | 1 |
| Trimmer potentiometer | Calibration trim, RV1 and RV2 | 2 |
| Resistor | 1 kOhm series resistor on the analog output | 1 |
| Capacitors | 100 uF bulk and 100 nF decoupling | 2 |
| Inductor | 27 uH supply filtering | 2 |
| Solderless breadboard | Prototype platform | 1 |
| Jumper wire | Interconnect and the probe lead | as needed |

### Software and tools

A breadboard prototype, so the schematic and the wiring were developed together and each change was a matter of moving a jumper.

| Tool | Category | What it was used for |
|---|---|---|
| KiCad | EDA | Schematic capture for the signal-conditioning chain - the series resistor, the calibration trimmers, the inductor and the bulk and decoupling capacitors - drawn alongside the breadboard. Drawing it at the same time caught two connection errors before they cost an afternoon of debugging. |
| Solderless breadboard and jumper wire | Assembly | The prototype platform itself. The circuit was still being tuned, so every change was a jumper rather than a re-solder. |
| Soldering station | Assembly | The probe lead and the four-wire connector to the probe. |
| Bench instrumentation | Test and measurement | Watching the probe's analog output and the supply rails while the calibration trimmers were adjusted - the readings were not stable until the decoupling was right. |

### Build and testing

Two views of the breadboard prototype, and the circuit diagram that goes with it.

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/02-breadboard-with-readout.jpg" width="280" alt="The same breadboard with the display module lit, showing the moisture-level graphic"><br><sub>The readout</sub></td>
<td width="33%" align="center"><img src="photos/03-schematic.jpg" width="280" alt="The circuit diagram for the node, with the probe, the calibration trimmers, the filtered supplies and the microcontroller"><br><sub>Schematic</sub></td>
</tr>
</table>
</div>

### Results

**What went well**

- The capacitive probe reads far more repeatably than a resistive one - the readings settle instead of drifting with time.
- The calibration trimmers make the output usable across different soils without re-soldering anything.
- Using the Pico's own ADC removed a whole module from the breadboard and one bus from the firmware.
- Building the schematic alongside the breadboard caught two connection errors before they cost an afternoon of debugging.
- The whole node fits on a single breadboard, so it moves between the bench and a pot of soil easily.

**What went wrong**

- The first trimmer value made the readings bunch up in the middle of the range, so the usable span was narrow.
- Without the decoupling capacitors the readings were noisy enough that calibration would not hold.
- The probe is sensitive to the probe-to-probe spacing, so readings move when the probes are re-inserted.
- The four-wire lead to the probe is long and unshielded, so it picks up noise when it is moved.
- There is no enclosure, so the board is exposed and the connector is easy to knock.

**What I would change in the next iteration**

- Move the circuit onto a small PCB once the trimmer values are settled.
- Add a second probe so the reading can be compensated for soil temperature.
- Average multiple samples to cut the remaining noise.
- Add a small enclosure so the node can sit in soil safely.
- Report the reading over serial or a wireless link so it can be logged.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/02-breadboard-with-readout.jpg" width="280" alt="The same breadboard with the display module lit, showing the moisture-level graphic"><br><sub>The readout</sub></td>
<td width="33%" align="center"><img src="photos/03-schematic.jpg" width="280" alt="The circuit diagram for the node, with the probe, the calibration trimmers, the filtered supplies and the microcontroller"><br><sub>Schematic</sub></td>
</tr>
</table>
</div>

### Credits and references

- The capacitive soil moisture sensor module and the reference circuit this build follows are from [TheEngineeringProjects](https://www.theengineeringprojects.com/) - the schematic here is a redraw of their design.
- The Raspberry Pi Pico and the SH1106 OLED are off-the-shelf modules; the breadboard build and its wiring are my own.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
