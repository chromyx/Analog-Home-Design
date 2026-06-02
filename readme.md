Analog Smart Environment Monitor
A purely analog, microcontroller-free environment monitoring and safety system built around comparator logic. The system continuously monitors fire, intrusion, comfort, and garden conditions, and autonomously drives actuators (water pump, fan, alarm buzzer, lighting, and irrigation) based on prioritized sensor input.
Designed and fabricated as a second-year university electronics project.

Project Philosophy
This project deliberately avoids the use of microcontrollers, opting instead for a fully analog signal-processing architecture based on operational amplifier comparators (LM393, LM324), driver ICs (ULN2003), and discrete logic constructed through diode networks and wired-AND topologies. The goal is to demonstrate that practical, multi-sensor, multi-actuator control systems can be implemented entirely in the analog domain — emphasizing fundamental electronics design over abstracted software-driven solutions.

System Overview
The monitor processes four independent sensing chains, each implemented as a comparator stage with an adjustable threshold (trimpot reference) and pull-up output. The resulting digital alarm signals are aggregated through a ULN2003 Darlington array, which drives external relay modules connected to mains-level or higher-current loads.
Sensing chains and priority
PriorityChainSensorsActuator1 (highest)FireMQ-2 gas + flame sensor (wired-AND)Water pump + alarm buzzer2IntruderPIR + sound + vibration (diode-OR)Alarm buzzer + indicator3ComfortNTC temperature, LDR lightCooling fan, automatic lights4GardenSoil moisture, rain sensor (override)Irrigation pump
The rain sensor implements a particularly elegant diode override: when rain is detected, a 1N4148 diode pulls the soil moisture threshold node high, inhibiting the irrigation pump regardless of soil dryness.
The fire chain takes absolute priority by directly driving the water pump and overriding the comfort fan, ensuring the alarm condition cannot be masked by other system states.

Hardware Architecture
The project is split across two physical PCBs.
PCB1 — Power Supply Board
A linear dual-rail regulator providing protected 12 V and 5 V outputs from a single 12 V DC input.
StageComponentsInput protectionBarrel jack J1, polyfuse F1Bulk filteringC1 (470 µF), C2 (100 nF)12 V regulationU1 (L7812) + C3 (10 µF), C4 (100 nF)5 V regulationU2 (L7805) + C5 (10 µF), C6 (100 nF)Power indicatorsR1+D1 (12 V LED), R2+D2 (5 V LED)OutputJ18 (12 V), J19 (5 V) screw-style headers
Routing uses 1 mm power traces and a full GND copper pour on the bottom layer.
PCB2 — Sensor and Logic Board
The main processing board carrying all comparator chains, the Darlington driver, the NE555 alarm-tone generator, and all external connectors.
Key blocks:

U1 (LM393): Fire chain — flame and gas comparators tied in wired-AND configuration on a single pull-up (R5) for FIRE_OUTPUT
U2 (LM393): Temperature comparator (U2A) and LDR comparator (U2B) sharing a single package
U3 (LM324): Three-input intruder chain (PIR, sound, vibration) with diode-OR aggregation through D1/D2/D3 onto INTRUDER_ALERT, R13 pulldown
U4 (LM393): Soil moisture and rain comparators, with D4 rain-override diode injecting into the soil threshold node
U5 (ULN2003AN): Five-channel high-side relay driver, COM tied to +5 V for back-EMF protection
U6 (NE555): Astable tone generator (~1 kHz) for the alarm buzzer, enabled via diode-OR (D5/D6) from FIRE_OUTPUT and INTRUDER_ALERT

Signal traces are 0.5 mm, power traces 1 mm, with a full GND copper pour on the bottom layer.

Repository Structure
ANALOG HOME DESIGN 22/
├── Project/
│   ├── PowerSystem/                  # PCB1 — Power supply board
│   │   ├── Project.kicad_sch         # Schematic
│   │   ├── Project.kicad_pcb         # Board layout
│   │   ├── Project.kicad_pro         # Project file
│   │   ├── Gerbers/                  # Fabrication outputs
│   │   ├── gcodes/                   # CNC milling toolpaths
│   │   ├── Project-backups/          # KiCad auto-backups
│   │   └── .history/                 # Version history
│   │
│   └── smarthomepcb2logic/           # PCB2 — Sensor and logic board
│       ├── smarthomepcb2logic.kicad_sch
│       ├── smarthomepcb2logic.kicad_pcb
│       ├── smarthomepcb2logic.kicad_pro
│       ├── smarthomepcb2logic.csv    # Bill of materials
│       ├── gerbers/                  # Fabrication outputs
│       ├── gcode/                    # CNC milling toolpaths
│       ├── smarthomepcb2logic-backups/
│       └── .history/

Fabrication Outputs
Gerbers
Both boards include complete Gerber and drill files generated from KiCad's Fabrication Output utility, suitable for direct submission to standard PCB manufacturers (JLCPCB, PCBWay, OSHPark, etc.).
Each Gerber set contains:

F.Cu — Top copper
B.Cu — Bottom copper (ground plane)
F.Silkscreen, B.Silkscreen — Component designators and labels
F.Mask, B.Mask — Soldermask openings
Edge.Cuts — Board outline
.drl — Excellon drill file

G-code (CNC Milling)
G-code files are provided for in-house fabrication via CNC isolation milling. The toolpaths cover trace isolation, drill operations, and board-edge cutout, allowing the boards to be milled directly from copper-clad FR4 stock as an alternative to commercial PCB fabrication. This was the chosen fabrication route for this project's physical prototype.

Bill of Materials
The complete BOM is included as smarthomepcb2logic.csv and covers both boards. Major active components:

LM393 dual comparators ×3
LM324 quad comparator ×1
ULN2003AN Darlington array ×1
NE555 timer ×1
L7812, L7805 linear regulators
5 V SPDT relays ×5 (off-board modules)
1N4148 signal diodes ×6
10 kΩ trimpots ×7

All resistors are 1/4 W through-hole, all capacitors through-hole electrolytic or ceramic. The design is fully THT to support hand soldering and CNC milling.

Validation
Each comparator chain was prototyped and validated on breadboard before PCB layout, confirming threshold-adjustable behavior, correct wired-AND fire logic, diode-OR intruder aggregation, and ULN2003-driven actuator switching of a 5 V fan and water pump.

Status
ItemStatusPCB1 schematic✅ CompletePCB1 layout & routing✅ CompletePCB1 Gerbers✅ ExportedPCB1 G-code✅ GeneratedPCB2 schematic✅ CompletePCB2 layout & routing✅ CompletePCB2 Gerbers✅ ExportedPCB2 G-code✅ GeneratedBreadboard validation✅ CompleteCNC milling🔄 In progressFinal assembly photographs🔄 Pending

Tools Used

KiCad 9.0 — Schematic capture, PCB layout, Gerber/drill export
FlatCAM (or equivalent) — Gerber-to-G-code conversion for CNC milling
CNC mill — In-house PCB fabrication
Multimeter, breadboard, bench supply — Validation


License
Educational / academic project. Free to study and adapt for non-commercial use.

Author
Submitted as a second-year electronics engineering project, 2026.