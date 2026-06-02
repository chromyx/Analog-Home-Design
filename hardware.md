# 🔌 HARDWARE.md — Pin-Level Hardware Reference

> Complete electrical documentation for the **Analog Smart Environment Monitor**.
>
> This document serves as the authoritative hardware reference for assembly, debugging, validation, maintenance, and future expansion of both custom PCBs.

---

# Overview

The Analog Smart Environment Monitor is implemented across two custom-designed printed circuit boards:

| PCB                             | Purpose                                                                |
| ------------------------------- | ---------------------------------------------------------------------- |
| **PCB1 — Power Board**          | Generates regulated 12 V and 5 V rails                                 |
| **PCB2 — Sensor & Logic Board** | Performs sensing, decision-making, alarm generation, and relay control |

All control logic is implemented entirely through analog electronics using:

* LM393 Comparator Networks
* LM324 Analog Processing Stages
* ULN2003 Darlington Drivers
* NE555 Timing Circuitry
* Diode Logic Networks
* Discrete Analog Design Techniques

No microcontroller, firmware, programmable logic, or software control is used anywhere in the system.

---

# Contents

1. Power Distribution
2. PCB1 — Power Board Reference
3. PCB2 — Sensor & Logic Board Reference
4. Sensor Connector Pinouts
5. Relay Driver Interface
6. Load Output Connectors
7. Signal Naming Conventions
8. Calibration Procedures
9. Design Notes

---

# ⚡ Power Distribution

The entire system operates from a regulated dual-rail architecture generated on PCB1.

| Rail  | Source              | Consumers                            |
| ----- | ------------------- | ------------------------------------ |
| +12 V | L7812 Regulator     | Relay contacts and external loads    |
| +5 V  | L7805 Regulator     | Sensors, comparators, ULN2003, NE555 |
| GND   | Common return plane | Entire system                        |

A dedicated bottom-layer copper pour provides a low-impedance ground reference for all circuitry.

---

# PCB1 — Power Supply Board

## Purpose

PCB1 converts an external 12 V DC supply into stable regulated rails used throughout the system.

### Features

✅ Input protection

✅ Dual linear regulation

✅ Power indication LEDs

✅ Bulk and high-frequency filtering

✅ Dedicated 12 V and 5 V output headers

---

## Functional Flow

```text
12 V Input
     │
     ▼
 Polyfuse Protection
     │
     ▼
 Bulk Filtering
     │
     ├────► L7812 ─────► +12 V Rail
     │
     └────► L7805 ─────► +5 V Rail
```

The +12 V rail powers external loads through relay contacts, while the +5 V rail powers all logic and sensing circuitry.

---

# PCB2 — Sensor & Logic Board

## Purpose

PCB2 forms the intelligence layer of the system.

It receives sensor inputs, performs threshold comparison, executes hardware decision logic, and drives external actuators through relay interfaces.

---

## Functional Architecture

```text
Sensors
   │
   ▼
Comparator Stages
   │
   ▼
Logic Aggregation
   │
   ▼
ULN2003 Driver Array
   │
   ▼
Relay Modules
   │
   ▼
External Loads
```

---

# 🔥 Fire Detection Subsystem

## Components

* U1A — Flame Comparator
* U1B — MQ-2 Gas Comparator

The outputs of both comparators are tied together through their open-collector outputs and a shared pull-up resistor.

This creates a true hardware AND condition:

```text
FLAME DETECTED
        AND
GAS DETECTED
        ↓
 FIRE_OUTPUT
```

The resulting signal activates:

* Fire Pump Relay
* Alarm Generator
* System Priority Override

---

# 🚨 Intrusion Detection Subsystem

## Sensors

* PIR Motion Detector
* Sound Sensor
* Vibration Sensor

Since LM324 outputs are push-pull devices, diode isolation is required before combining outputs.

```text
PIR ──► D1 ─┐
            │
SOUND ► D2 ─┼──► INTRUDER_ALERT
            │
VIB ───► D3 ┘
```

Any sensor can independently trigger an intrusion event.

---

# 🌡️ Comfort Control Subsystem

The comfort controller consists of:

### Temperature Comparator

Evaluates room temperature against RV3 threshold.

### Light Comparator

Evaluates ambient illumination against RV4 threshold.

Outputs drive:

* Cooling Fan Relay
* Automatic Lighting Relay

---

# 🌱 Garden Automation Subsystem

The irrigation controller uses:

* Soil Moisture Sensor
* Rain Sensor

---

## Rain Override Logic

A dedicated diode override prevents watering during rainfall.

```text
RAIN_DET
    │
    ▼
   D4
    │
    ▼
SOIL_DRY Override
```

When rain is detected:

* Irrigation is inhibited
* Soil moisture state is ignored
* Water conservation is enforced

---

# 🔊 Alarm Generator

An NE555 timer is configured as a 1 kHz astable oscillator.

Alarm activation is performed entirely through diode logic.

```text
FIRE_OUTPUT ──► D5 ─┐
                    │
                    ▼
                RESET PIN
                    ▲
                    │
INTRUDER_ALERT ► D6 ┘
```

Either alarm condition enables the oscillator.

---

# 📡 Sensor Connectors

All sensors interface through standard 2.54 mm headers.

Signal naming follows:

| Prefix | Meaning                                         |
| ------ | ----------------------------------------------- |
| AO     | Analog Output                                   |
| DO     | Digital Output                                  |
| SIG    | Sensor Signal                                   |
| HIGH   | Comparator Active High                          |
| LOW    | Comparator Active High (low-condition detected) |

---

# 🔄 Relay Interface

Five relay channels provide isolation between low-voltage logic and external loads.

| Driver     | Controlled Load |
| ---------- | --------------- |
| DRV_FIRE   | Water Pump      |
| DRV_FAN    | Cooling Fan     |
| DRV_ALARM  | Alarm           |
| DRV_LIGHT  | Lighting        |
| DRV_GARDEN | Irrigation Pump |

All channels are driven by the ULN2003AN Darlington array.

---

# 🎛 Threshold Calibration

Every sensing chain includes a dedicated 10 kΩ trimmer allowing field calibration.

General procedure:

1. Power the system.
2. Remove stimulus.
3. Measure sensor idle voltage.
4. Adjust threshold reference.
5. Apply stimulus.
6. Verify clean switching.
7. Fine tune sensitivity.

---

# 📝 Design Notes

### Comparator Topology

LM393 devices were selected for:

* Open-collector outputs
* Simple wired-AND implementation
* Noise immunity
* Low component count

### Driver Topology

ULN2003AN was selected for:

* Integrated flyback protection
* Direct relay drive capability
* Reduced PCB complexity

### Manufacturing

The design supports:

* Commercial PCB fabrication
* CNC isolation milling
* Through-hole hand assembly
* Educational laboratory replication

---

**Document Version:** 1.0

**Project:** Analog Smart Environment Monitor

**Last Updated:** June 2026
