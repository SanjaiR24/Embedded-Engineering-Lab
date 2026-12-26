# Automatic Temperature-Controlled DC Fan

**Mission March 2027 — Project 01 | Unit 1: Basic & Analog Electronics**  
**Author:** Sanjai R. | **Date:** 26 December 2026  
**Status:** Core ON/OFF switching verified in Proteus simulation; physical hardware not tested.

## Overview

I designed a temperature-controlled 12 V DC motor/fan circuit using an LM35 analog temperature sensor, an LM393 comparator and an IRLZ44N N-channel MOSFET. The switching decision is made entirely in analog hardware: no microcontroller or firmware is needed. An adjustable potentiometer establishes the reference voltage, and the comparator controls the MOSFET gate.

The objective was to apply voltage-divider theory, analog sensing, comparison, transistor switching and inductive-load protection in one practical design.

## Circuit schematic

![Original Proteus schematic at 26°C](assets/circuit-schematic.png)

**Signal flow:** LM35 sensor → LM393 comparator (adjustable reference from RV1) → IRLZ44N gate → 12 V DC motor/fan.

The 5 V and 12 V circuits share a ground. The motor is switched on the low side; a diode across the motor provides a path for inductive current when the MOSFET switches off.

## Components

| Reference | Component / value | Purpose |
|---|---|---|
| U1 | LM35 | Analog temperature sensor; nominal sensitivity 10 mV/°C |
| U2:A | LM393 | Open-collector comparator |
| RV1 | 1 kΩ potentiometer | Adjustable reference voltage; shown at 7% |
| R2 | 10 kΩ | Output pull-up to the 5 V supply |
| R1 | 100 Ω | Series MOSFET gate resistor |
| Q1 | IRLZ44N | Logic-level N-channel MOSFET, low-side switch |
| D1 | 1N4007 | Flyback diode (cathode to +12 V) |
| B1 | 5 V supply | Sensor, comparator and reference circuit |
| B2 | 12 V supply | Motor supply |
| Load | DC motor | Simulated fan actuator |
| Instrument | DC voltmeter | Gate voltage relative to common ground |

## Working principle

1. The LM35 produces an analog voltage proportional to temperature.
2. RV1 divides the 5 V supply to set a reference voltage.
3. The LM35 is connected to the comparator's non-inverting input and the reference to its inverting input.
4. Below the reference, the comparator sinks current, holding the MOSFET gate low. The motor drive is disabled.
5. Above the reference, the comparator output transistor releases the output. R2 pulls the gate high through R1, enabling the MOSFET and motor drive from the 12 V supply.
6. At switch-off, D1 provides a freewheeling path for inductive current. Its suitability for real motor current and switching conditions still requires verification.

## Design calculations

- LM35 nominal transfer function: **V_sensor = 0.010 × T**, in volts with T in °C.
- Ideal reference at 7%: **V_ref = 5 × 0.07 = 0.35 V**.
- Nominal switching threshold: **T_threshold = 0.35 / 0.010 = 35°C**.

The potentiometer percentage is visible in the schematic. The 0.35 V reference and 35°C threshold are **calculated nominal values**, not independently measured values.

| Temperature | Calculated sensor voltage | Difference from nominal reference |
|---:|---:|---:|
| 34°C | 0.34 V | −0.01 V |
| 36°C | 0.36 V | +0.01 V |

For the LOW test, estimated pull-up current = (5 − 0.09) / 10,000 = **0.491 mA**, assuming negligible steady-state MOSFET gate current. This is a calculation, not an ammeter measurement. Gate-to-source voltage is approximately the measured gate-to-ground voltage because the source is connected to common ground.

## Simulation and results

**Tool:** Proteus  
**Method:** Vary the LM35 temperature setting and observe a DC voltmeter connected between the MOSFET gate and common ground.

| Test | LM35 setting | Expected gate | Observed gate voltage | Inferred drive state | Result |
|---|---:|---|---:|---|---|
| Below nominal threshold | 34°C | LOW | **0.09 V** | OFF | Pass |
| Above nominal threshold | 36°C | HIGH | **5.00 V** | ON | Pass |

### Test 01 — 34°C, gate LOW

![Proteus simulation at 34°C: gate voltmeter displays +0.09 V](assets/test-34c.png)

### Test 02 — 36°C, gate HIGH

![Proteus simulation at 36°C: gate voltmeter displays +5.00 V](assets/test-36c.png)

The measured gate levels agree with the expected comparator polarity at these two test points. The screenshots verify core switching behavior in simulation. They do **not** independently establish the exact transition temperature, motor current, RPM, thermal performance, transient behavior or hardware reliability.

## How to reproduce

1. Build the schematic in Proteus using the listed component and supply values.
2. Connect LM35 output to the non-inverting input and RV1 wiper to the inverting input.
3. Add the output pull-up and gate resistor, wire the MOSFET as a low-side switch, and connect the motor and flyback diode with correct polarity.
4. Set RV1 to 7%, start simulation, and vary the LM35 setting between 34°C and 36°C.
5. Measure gate voltage relative to the common ground; compare with the recorded results.

The original Proteus .pdsprj file is not included in this documentation package; add it to the repository when available.

## Limitations and future improvements

- No physical prototype or bench measurements have been performed.
- Add comparator hysteresis to reduce rapid switching near the threshold; calculate and verify the resulting ON/OFF temperatures.
- Consider a gate-to-source pull-down or suitable power-up bias network. Account for its interaction with the existing 10 kΩ pull-up to maintain adequate HIGH gate voltage.
- Add local supply decoupling and motor-rail filtering as appropriate.
- For hardware, verify motor start/stall current, diode current and reverse-voltage ratings, MOSFET on-resistance at actual gate drive, thermal dissipation and supply capacity.
- Measure gate voltage, motor current and transient voltage on hardware; sweep temperature in both directions to characterize switching accuracy.

## Learning outcomes

- Applied voltage-divider calculations to an adjustable analog threshold.
- Understood LM35 temperature-to-voltage conversion and comparator decision logic.
- Learned why an open-collector output needs a pull-up and why a MOSFET switches a higher-current load.
- Recognized the purpose of the flyback diode and a common voltage reference.
- Compared theoretical switching behavior with simulator readings and documented the distinction between simulation and hardware validation.

## Documentation and evidence

- [Engineering project report (PDF)](Project_01_Temperature_Controlled_DC_Fan.pdf)
- [Original circuit screenshot](assets/circuit-schematic.png)
- [34°C simulation screenshot](assets/test-34c.png)
- [36°C simulation screenshot](assets/test-36c.png)

## Component references

- Texas Instruments — [LM35 product information and datasheet](https://www.ti.com/product/LM35)
- Texas Instruments — [LM393 product information and datasheet](https://www.ti.com/product/LM393)
- Infineon — [IRLZ44N product information and datasheet](https://www.infineon.com/part/IRLZ44N)

---

**Sanjai R.** | Mission March 2027 — Learning embedded systems through practical projects.
