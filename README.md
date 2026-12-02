# Analog Motor Overload Sentinel

An all-analog motor overload protection circuit with a **time-delayed (inverse-time style) trip**. It watches the motor current through a shunt resistor, ignores short harmless surges, and cuts the motor off through a relay when an overload lasts too long.

Semester project for Analog Electronics (VIT Vellore).
**Team:** Srinivasa and Bhuvanesh A G

---

## Why this project?

A motor draws a large current for a moment when it starts, and a fixed-threshold protector can trip on that harmless surge (a *nuisance trip*). But if the protector waits too long, a real fault can damage the motor. This project looks at that trade-off between nuisance trips and fault detection, using an RC time delay so that:

- a short spike does **not** trip the circuit, and
- a sustained overload **does**.

This is the same idea as the inverse-time overcurrent characteristic used in real protection relays.

---

## How it works

```
Motor current → Shunt resistor → Op-amp amplifier → Comparator + RC delay → Latch → MOSFET → Relay → Motor
```

1. **Shunt resistor (1 Ω):** converts the motor current into a small voltage.
2. **Op-amp stage:** amplifies that voltage so it can be compared.
3. **Comparator (LM393) with RC network:** the RC network adds the time delay, so the trip happens only if the overload lasts.
4. **Trip latch:** once tripped, the circuit stays tripped until reset.
5. **MOSFET + relay:** the MOSFET drives the relay, which disconnects the motor.

### Design fix: relay chatter

In simulation the relay chattered on and off, because the comparator input hovered around 2.3 V when the overload tripped. Adding a **diode in series with the RC resistor** (anode towards the LM393 output) fixed it, and the trip now latches cleanly.

---

## Components

| Part | Role |
|---|---|
| 741 op-amp (Tinkercad) / LM358 or TL072 (hardware) | Current-sense amplifier |
| LM393 | Comparator |
| 1 Ω shunt resistor | Current sensing |
| RC network + diode | Trip delay and chatter fix |
| NMOS MOSFET (replaced the BC547 in the Tinkercad build) | Relay driver |
| LU-5-R relay | Disconnects the motor |
| DC motor | Load (ungeared, about 9800 rpm and 78 mA running in simulation) |
| 9 V battery + 5 V regulator (simulation) | Power |
| 3.7 V Li-ion pack + MT-series boost converter to 5 V (hardware) | Power |

---

## Build stages

1. **Simulation:** built and tested in Tinkercad Circuits.
2. **Hardware:** the base fixed-threshold circuit is built on real components first.
3. **Planned extension:** automatic calibration (an Arduino Nano, or an analog sample-and-hold) to replace the manual threshold potentiometer.

---

## Repository contents

| Path | What it is |
|---|---|
| `docs/` | Project report (PDF/DOCX) |
| `images/` | Circuit and test screenshots (see below) |

### Screenshots

> Replace each file name and caption below with the real ones.

| Image | What it shows |
|---|---|
| `images/<file-1>.jpg` | Tinkercad circuit |
| `images/<file-2>.jpg` | _caption_ |
| `images/<file-3>.jpg` | _caption_ |

---

## Results

> Fill in with your own measurements from the report.

- Motor running current: ~78 mA (simulation)
- Trip threshold: _TBD_
- Trip delay: _TBD_
- Behaviour on a short surge vs. a sustained overload: _TBD_

---

## Future work

- Automatic threshold calibration (Arduino Nano or analog sample-and-hold)
- Quantifying the nuisance-trip vs. fault-detection trade-off
- Characterizing the inverse-time overcurrent curve
- Patentability discussion (see the report)

---

## Author

Srinivasa-3-Ramanujan
