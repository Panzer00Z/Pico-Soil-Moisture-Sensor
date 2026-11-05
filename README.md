<div align="center">

# Pico Soil Moisture Sensor

**A breadboard prototype that reads a capacitive soil probe and reports the moisture level.**

<p>![Prototype%20-%20working%20on%20the%20bench](https://img.shields.io/badge/Prototype%20-%20working%20on%20the%20bench-57606a) &nbsp; ![Little%20Project](https://img.shields.io/badge/Little%20Project-0969da)</p>

<p>![Raspberry%20Pi%20Pico](https://img.shields.io/badge/Raspberry%20Pi%20Pico-0969da) ![ADC](https://img.shields.io/badge/ADC-0969da) ![Sensor](https://img.shields.io/badge/Sensor-0969da) ![Breadboard](https://img.shields.io/badge/Breadboard-0969da) ![KiCad](https://img.shields.io/badge/KiCad-0969da)</p>

<img src="photos/01-breadboard-probe-reading.jpg" width="880" alt="The capacitive soil moisture probe on a solderless breadboard with the controller and jumper wiring">

</div>

---

## At a glance

|  |  |
|---|---|
| **Category** | Little Project &middot; Sensor and signal conditioning |
| **Started** | Date to be confirmed |
| **Status** | Prototype - working on the bench |
| **Core hardware** | Capacitive soil moisture probe v2.0, SPI ADC breakout, Raspberry Pi Pico |
| **Design tools** | KiCad, breadboarding, soldering |
| **Scope** | Schematic capture, signal conditioning and bench bring-up |

## Overview

A small sensor node: a capacitive soil moisture probe read through an ADC and reported by a microcontroller. Capacitive probes are used instead of the resistive ones because they do not corrode in wet soil and they do not put a DC path through the probe.

The work here is mostly in the signal conditioning. The probe's output sits in a range that has to be brought into the ADC's input window, with a resistor divider setting the reference and a potentiometer providing an adjustable calibration point for dry and wet soil.

Everything is currently on a solderless breadboard, with the schematic captured alongside it.

### Goals

- Read a capacitive soil moisture probe reliably rather than chasing drift.
- Condition the probe output into the ADC's input range.
- Provide a calibration point so the reading means something in a real pot of soil.
- Keep the whole thing on one breadboard so it can be reconfigured quickly.

### Planning and design

The probe's output is fed into a resistor divider that sets the ADC's reference, which in turn is what makes the reading interpretable.

A potentiometer in the divider gives an adjustable threshold, so the dry and wet endpoints can be set for the actual soil rather than assumed.

The decoupling capacitors close to the ADC were the subject of a second pass; without them the readings picked up enough noise to make the calibration unstable.

An indicator LED on the board gives a quick visual confirmation that the node is alive without needing a serial terminal attached.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Capacitive probe rather than a resistive one | Resistive probes corrode in wet soil and inject a DC current into it. The capacitive version lasts far longer and does not affect what is growing. |
| Resistor divider to set the ADC reference | It adapts the probe's output to the ADC's input range and makes the reading adjustable. |
| Adjustable potentiometer for calibration | Soil type changes the readings far more than any fixed divider can accommodate. |
| Breadboard rather than a PCB | The circuit is still being tuned, and the breadboard makes each change a matter of moving one jumper. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Capacitive soil moisture sensor v2.0 | Two-probe capacitive sensor | 1 |
| ADC breakout | SPI ADC, read by the microcontroller | 1 |
| Raspberry Pi Pico | Reads the ADC over SPI | 1 |
| Resistors | 1 kOhm and 10 kOhm divider | 2 |
| Capacitors | 10 nF and 100 nF decoupling | 2 |
| Indicator LED | Power and activity indicator | 1 |
| Potentiometer | Calibration trim | 1 |
| Solderless breadboard | Prototype platform | 1 |

### Build and testing

Two views of the breadboard prototype, and the schematic that goes with it.

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/02-breadboard-reverse-view.jpg" width="93" alt="The same breadboard from the other side, showing the ADC breakout and the wiring"><br><sub>Reverse view of the breadboard</sub></td>
<td width="3100%" align="center"><img src="photos/03-schematic.jpg" width="93" alt="Schematic showing the probe feeding the ADC, with the reference divider, the calibration potentiometer and the indicator LED"><br><sub>Schematic</sub></td>
</tr>
</table>
</div>

### Results

**What worked**

- The capacitive probe reads far more repeatably than a resistive one - the readings settle instead of drifting with time.
- The calibration potentiometer makes the output usable across different soils without re-soldering anything.
- Building the schematic alongside the breadboard caught two connection errors before they cost an afternoon of debugging.
- The whole node fits on a single breadboard, so it moves between the bench and a pot of soil easily.

**What did not work**

- The first divider value made the readings bunch up in the middle of the range, so the usable span was narrow.
- Without the decoupling capacitors the readings were noisy enough that calibration would not hold.
- The probe is sensitive to the probe-to-probe spacing, so readings move when the probes are re-inserted.
- There is no enclosure, so the board is exposed and the connector is easy to knock.

**What I would change in the next iteration**

- Move the circuit onto a small PCB once the divider values are settled.
- Add a second probe so the reading can be compensated for soil temperature.
- Average multiple samples to cut the remaining noise.
- Add a small enclosure so the node can sit in soil safely.
- Report the reading over serial or a wireless link so it can be logged.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/02-breadboard-reverse-view.jpg" width="93" alt="The same breadboard from the other side, showing the ADC breakout and the wiring"><br><sub>Reverse view of the breadboard</sub></td>
<td width="3100%" align="center"><img src="photos/03-schematic.jpg" width="93" alt="Schematic showing the probe feeding the ADC, with the reference divider, the calibration potentiometer and the indicator LED"><br><sub>Schematic</sub></td>
</tr>
</table>
</div>

### Credits and references

- The capacitive soil moisture probe v2.0 is a common off-the-shelf sensor module.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
