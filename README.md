# Digital Pattern Generation & Detection System

**IE3004 · Digital Systems Design · SLIIT · Year 3, Semester 1**

A hardware-based digital system that generates four-bit pseudorandom sequences, converts the parallel data into a serial stream, and detects the pattern **`1100`** using a Mealy finite-state machine. A timing controller coordinates the modules and a D flip-flop registers the detection output.

<p align="center"><img src="assets/media/fabricated-pcb-front.jpg" alt="Actual fabricated PCB component side with 74-series logic ICs" width="620"></p>

<p align="center"><em>Actual PCB assembled for the group project — no microcontroller or firmware.</em></p>

## System architecture

![PRSG, PISO, controller, Mealy FSM and registered output architecture](assets/architecture.svg)

| Module | Purpose |
| --- | --- |
| **4-bit PRSG** | Generates a repeating pseudorandom sequence using flip-flops and feedback logic |
| **PISO register** | Converts parallel data to a serial bitstream |
| **TSCU** | Synchronizes sequence generation with serial data transmission |
| **Mealy FSM** | Recognizes the serial pattern **1100** |
| **Registered output** | Synchronizes the detector output to the clock |

The timing controller generates **Y1 = `00001`** for PRSG updates and **Y2 = `01111`** for PISO loading and shifting. The report describes a 15-state nonzero sequence from the PRSG, with a 75-clock repetition period excluding initialization.

## Original Proteus simulation

![Original Proteus digital pattern detection simulation](simulation/proteus-simulation.png)

The individual modules were simulated in **Proteus Design Suite** before being assembled on a physical breadboard.

**[Open the original Proteus project](proteus/Optimized.pdsprj)** · Native `.pdsprj` source file.

## Hardware implementation

### Breadboard testing

<p align="center"><img src="assets/media/breadboard-testing.jpg" alt="Original powered breadboard test of the digital logic circuit" width="680"></p>

<p align="center"><em>Real breadboard testing with 74-series logic ICs, interconnected stages and indicator LEDs.</em></p>

### Fabricated PCB — component side

<p align="center"><img src="assets/media/fabricated-pcb-front.jpg" alt="Component side of the hand-fabricated PCB with TTL integrated circuits" width="570"></p>

### Fabricated PCB — solder side

<p align="center"><img src="assets/media/fabricated-pcb-solder-side.jpg" alt="Solder side showing copper tracks and manually soldered jumper wires" width="570"></p>

The PCB photographs show the **physical build**, including jumper wires used to complete connections. The separate PCB-layout illustration below is a design artifact; visible unrouted connection indicators in that image should not be interpreted as a verified completed layout.

### PCB design artwork

<p align="center"><img src="hardware/pcb-layout.jpeg" alt="PCB layout artwork from the original assignment report" width="630"></p>

## Hardware demonstration

**[▶ View the original prototype demonstration video](assets/media/hardware-demo.mp4)**

The MP4 is linked as a repository file because inline video playback is not guaranteed in GitHub README previews.

## Pattern detection logic

![Mealy FSM state diagram for the pattern 1100](assets/fsm-state-diagram.png)

The **Mealy FSM** processes bits from the PISO serial output. A further D flip-flop registers its raw detection signal for clock-synchronized output.

## Engineering workflow

1. Designed the four-bit PRSG, PISO shift register, TSCU and Mealy FSM.
2. Derived state transitions and combinational logic using Boolean expressions and Karnaugh maps.
3. Simulated the modules using Proteus.
4. Assembled and connected the stages on breadboards.
5. Designed PCB artwork and built a physical PCB prototype.
6. Inspected timing, serial transfer and detection behavior during testing.

## Tools and components

`Proteus Design Suite` · `74xx TTL logic` · `D flip-flops` · `Multiplexers` · `Sequential logic` · `FSM` · `PCB fabrication` · `Hardware prototyping`

## Technical notes

- The original report inconsistently calls the PRSG feedback logic **OR** and **XOR**; consult the provided Proteus design for the exact circuit implementation.
- Hardware photographs document assembly and testing, but are not calibrated timing or performance measurements.
- This is a **group engineering project**. Original full-report distribution is omitted here because it includes student IDs.

[Read the technical notes](docs/PROJECT-NOTES.md)

## Contributors

**Group 04 — IE3004 Digital Systems Design, Sri Lanka Institute of Information Technology**

- **J. A. P. D. Dahan**
- **U. S. T. Perera**
- **M. T. M. Dushan**
