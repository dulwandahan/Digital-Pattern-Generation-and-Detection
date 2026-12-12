# Digital Pattern Generation & Detection System

**IE3004 · Digital Systems Design · SLIIT · Year 3, Semester 1**

A TTL logic-based system that generates four-bit pseudorandom patterns, converts them to a serial bitstream, and detects the sequence **`1100`** using a Mealy finite-state machine. A dedicated controller coordinates the stages and an output flip-flop registers the detection signal. This project uses digital logic ICs, **not a microcontroller**.

![Original architecture](assets/architecture.svg)

## Core modules

| Block | Design purpose |
| --- | --- |
| **PRSG** | Generate a repeating 4-bit sequence using D flip-flops, multiplexing, and feedback |
| **PISO** | Parallel-in, serial-out shift register |
| **TSCU** | Five-state timing and synchronization control |
| **Mealy FSM** | Detect serial pattern **1100** |
| **Registered output** | Clock-aligned pattern detection output |

The controller uses the five-clock control sequences **Y1 = `00001`** (PRSG update) and **Y2 = `01111`** (PISO load/shift). The report records a 15-state nonzero PRSG sequence starting from `0001` and a repetition interval of 75 system clocks, excluding start-up.

## Original Proteus design

*Original Proteus simulation — original photograph or simulation image included in the prepared media package.*

**Open the Proteus project file (native Proteus source in prepared package)** — the native `.pdsprj` design supplied with this project. Open it using a compatible version of Proteus Design Suite and the relevant digital simulation libraries.

## Physical breadboard prototype

*Actual breadboard implementation — original photograph or simulation image included in the prepared media package.*

The report documents breadboard implementation and functional hardware testing after simulation of the main digital logic modules.

## Pattern detector FSM

*Original FSM state diagram — original photograph or simulation image included in the prepared media package.*

The detector processes the PISO serial output and identifies the seed pattern **1100**. An additional flip-flop registers the raw Mealy output to reduce short glitches and provide a synchronous detection signal.

## PCB design

*PCB layout artwork — original photograph or simulation image included in the prepared media package.*

The assignment includes this PCB layout. **The image still shows connection/airwire indicators**, so it should be treated as PCB-design documentation rather than independent proof of complete routing, fabrication, or final-board testing.

## Development workflow

1. Designed PRSG, PISO, timing-control FSM, and pattern-detection FSM.
2. Derived and simplified state-transition logic.
3. Simulated the stages using **Proteus Design Suite**.
4. Integrated and assembled the circuit on breadboards.
5. Examined PCB layout for hardware implementation.

## Implementation notes

- Main topics: **74xx logic, D flip-flops, multiplexers, Karnaugh maps, sequential logic, synchronized clocking, Mealy FSM design, and hardware prototyping**.
- The original report inconsistently describes the PRSG feedback as **OR** and **XOR**. Check the native Proteus circuit when examining the exact feedback implementation; this README does not silently choose one interpretation.
- Simulation and prototype tests are documented, but the report does not provide independently measured timing or error-rate data.
- The full original report is not included because it contains student identification details and was prepared by a group.

## Contributors

**Group 04 · IE3004 · Sri Lanka Institute of Information Technology**

- J. A. P. D. Dahan
- U. S. T. Perera
- M. T. M. Dushan

## Original photographs, PCB and demonstration

The project has verified original photos of the **fabricated PCB component side**, **jumper-wired solder side**, and **working breadboard** as well as a recorded hardware demonstration. The media files are prepared for upload; this README will display the actual images after they are published.

## Repository layout

```text
assets/       architecture and original FSM illustrations
simulation/   Proteus circuit screenshot
hardware/     original breadboard and PCB layout images
proteus/      original .pdsprj project
docs/        notes and provenance
README.md     project overview
```