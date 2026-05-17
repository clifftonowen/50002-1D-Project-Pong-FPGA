# Ultimate Pong

A hardware-accelerated reimagining of the classic 1972 arcade game, built from the ground up on an **Alchitry Au FPGA** in **Lucid V2** HDL. The System consists of a 32-bit ALU, the register file, the finite state machine controlling game logic, and the WS2812B LED matrix driver.

Developed for **SUTD 50.002 Computation Structures** (1D & 2D Project, Team 31 — *0.5 GPA Interest Group*).

---

## Demo

The finished arcade cabinet features a 16×32 full-colour LED display, two 2.3" 7-segment score displays, and five 100 mm illuminated dome arcade buttons housed in a laser-cut plywood enclosure.

> *Cabinet, gameplay screens, and FSM diagrams are documented in the project report.*

---

## Highlights

- **Custom 32-bit ALU** with 14 operations — the standard 13 (ADD, SUB, MUL, AND, OR, XOR, LDR, SHL, SHR, SRA, CMPEQ, CMPLT, CMPLE) plus a hardware-efficient **ABS** unit that reuses the existing adder for single-cycle absolute value.
- **Five domain-specific ALU operations** (`WALCOL`, `PADCOLS`, `PADCOLU`, `PADCOLD`, `MOVBALX/Y`) that perform ball-direction-vector arithmetic in one cycle — eliminating a large branch tree from the FSM.
- **14-direction ball physics** with paddle-motion-dependent reflection angles (a moving paddle shifts the ball's exit trajectory, e.g. from 0° to 30°).
- **"Ultimate Move"** mechanic: pressing both up + down simultaneously freezes the paddle and teleports any incoming ball to centre court on contact.
- **Six selectable game modes:** Default, Shadow, Squash, Ghost, Lights Out, and Clone.
- **Single-data-line** drive for a 512-LED WS2812B matrix and **pin-multiplexed** dual 7-segment driver (16 → 9 output pins).

---

## Hardware

| Component | Qty | Role |
| --- | --- | --- |
| Alchitry Au FPGA (Xilinx Artix-7) | 1 | Main compute / control |
| WS2812B LED strip (5 m, 60 LED/m) | 5 | 16×32 main display (512 LEDs) |
| 2.3" 1-bit 7-segment display | 2 | Player 1 / Player 2 score |
| 100 mm illuminated dome arcade button | 6 | 4 directional + 1 start/reset + spare |
| Custom-cut plywood + acrylic | — | Cabinet enclosure |
| 9 V battery | 1 | Standalone power |

**Total BOM cost: SGD 107.14**

### I/O budget

| Signal | Pins | Notes |
| --- | --- | --- |
| Directional buttons (P1 ↑/↓, P2 ↑/↓) | 4 | Shared common ground |
| Start / Reset button | 1 | Shared common ground |
| WS2812B data line | 1 | Snake-routed 16×32 matrix on a single line |
| 7-segment segments (a–g) | 7 | Multiplexed across both digits |
| 7-segment digit select | 2 | One per display |
| **Total I/O** | **15** | |

> NPN/PNP transistor stages were added to bridge the 1.6 V gap between the Alchitry's output pins and the 7-segment display's operating voltage.

---

## Architecture

The system follows a classic **FSM + datapath** split:

```
                ┌──────────────────────┐
   Buttons ───► │  Game FSM            │
                │  (Control Unit)      │ ───► state_debug
                └──────────┬───────────┘
                           │ alufn[6], asel[4], bsel[4]
                           │ ra1, ra2, wa, we, wdsel
                           ▼
                ┌──────────────────────┐
                │  Game Datapath       │
                │  ┌────────────────┐  │
                │  │  Register File │  │   10 × 32-bit registers
                │  └────────────────┘  │
                │  ┌────────────────┐  │
                │  │  ALU (14 ops)  │  │
                │  └────────────────┘  │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │  Display Unit        │
                │  WS2812B driver  +   │
                │  Multi-7-seg driver  │
                └──────────────────────┘
```

### Register file

A 32-bit, 10-register file (4-bit addressing) holds all persistent game state:

| Reg | Hex | Contents |
| --- | --- | --- |
| R0 | 0x0 | `p1_score` |
| R1 | 0x1 | `p2_score` |
| R2 | 0x2 | `paddle_1_y` |
| R3 | 0x3 | `paddle_2_y` |
| R4 | 0x4 | `ball_x` |
| R5 | 0x5 | `ball_y` |
| R6 | 0x6 | `ball_dx_dy` (direction vector) |
| R7 | 0x7 | `ball_buffer` |
| R8 | 0x8 | Temporary / branch-condition register |
| R9 | 0x9 | `game_mode` |

### Game FSM

The FSM is organised into seven logical regions:

1. **Mode selection** — scroll through six game modes from IDLE.
2. **Initialisation** — seed scores, paddles, ball position, direction.
3. **Win checking** — detect score events and transition to WIN_P1 / WIN_P2.
4. **Paddle–ball collision** — bounding-box check followed by a paddle-state-dependent reflection (`PADCOLS` / `PADCOLU` / `PADCOLD` / Ultimate teleport).
5. **Wall–ball collision** — top/bottom wall bounce via `WALCOL`.
6. **Ball movement** — `MOVBALX` / `MOVBALY` update ball position from `ball_dx_dy`.
7. **Paddle movement** — bounded `±1` updates on rising edges of the directional buttons.

### Extended ALUFN

In addition to the standard MIT-style ALU operations, the ALU exposes the following Pong-specific opcodes:

| ALUFN | Mnemonic | Function |
| --- | --- | --- |
| `000100` | `ABS`     | Single-cycle absolute value (reuses adder + 2's complement) |
| `000100` | `NEGATE`  | Signed two's complement |
| `001000` | `WALCOL`  | Reflect `ball_dx_dy` after wall hit |
| `001001` | `PADCOLS` | Reflect after hit on a stationary paddle |
| `001010` | `PADCOLU` | Reflect after hit on an upward-moving paddle |
| `001011` | `PADCOLD` | Reflect after hit on a downward-moving paddle |
| `001100` | `MOVBALX` | Update `ball_x` using `ball_dx_dy` |
| `001101` | `MOVBALY` | Update `ball_y` using `ball_dx_dy` |

---

## Game Modes

| Mode | Twist |
| --- | --- |
| **Default**    | The original Ultimate Pong. |
| **Shadow**     | The mid-screen is covered — projection and prediction required. |
| **Squash**     | Paddles are back-to-back; ball wraps around the x-axis. |
| **Ghost**      | Paddles are invisible. |
| **Lights Out** | The screen pulses regularly, demanding focus. |
| **Clone**      | The paddles are fake. The balls are fake. Pure chaos. |

---

## Repository Layout

```
.
├── source/                       Lucid V2 source
│   ├── alchitry_top.luc          Top-level module: I/O routing, debug LEDs
│   ├── game_datapath.luc         Datapath: regfile + ALU wiring
│   ├── game_fsm.luc              Control FSM (~80 states)
│   ├── alu.luc                   32-bit ALU multiplexer
│   ├── adder.luc / rca.luc / fa.luc           Ripple-carry adder
│   ├── multiplier.luc                          32-bit multiplier
│   ├── boolean.luc / compare.luc               Bitwise + comparator units
│   ├── shifter.luc / left_shifter.luc / ...    Shift units
│   ├── negate.luc                              ABS / two's-complement
│   ├── padcol.luc / padcols.luc / padcolu.luc / padcold.luc
│   │                                           Paddle-collision direction logic
│   ├── walcol.luc                              Wall-collision direction logic
│   ├── movbal.luc                              Ball-movement arithmetic
│   ├── regfile_unit.luc / regfile_memory.luc   10-register, 32-bit regfile
│   ├── display_unit.luc / display_logic.luc
│   ├── display_color_encoding.luc
│   ├── display_static_frame.luc                Pre-rendered frames / sprites
│   ├── ws2812b_driver.luc                      Serial WS2812B protocol driver
│   ├── index_reverser.luc                      Snake-matrix index remap
│   ├── multi_seven_seg.luc / seven_seg.luc     Multiplexed 7-seg driver
│   └── testbenches/                            ALU / collision testbenches
├── constraint/
│   ├── alchitry10.acf            Board pin constraints
│   └── io_v1_pulldown.acf        Element board + button pinout
└── 2025-50002-1d.alp             Alchitry Lab V2 project file
```

---

## Building

This project is built with **Alchitry Lab V2** targeting the **Alchitry Au** development board.

1. Install [Alchitry Lab V2](https://alchitry.com/alchitry-labs).
2. Open `2025-50002-1d.alp`.
3. Connect the Alchitry Au with the Element board mounted; ensure the pinout in `constraint/io_v1_pulldown.acf` matches your wiring.
4. Build and load the bitstream.

The top module is `alchitry_top` in `source/alchitry_top.luc`.

---

## How to Play

The cabinet has two screens:

- **Main Menu** — choose a mode.
  - **Start** (centre button): begin the round in the selected mode.
  - **Any Up** button: cycle to the next mode.
  - **Any Down** button: cycle to the previous mode.
- **Game Screen** — actual gameplay.
  - **P1 ↑/↓ and P2 ↑/↓**: move each paddle vertically.
  - **Up + Down simultaneously**: trigger the **Ultimate Move** — paddle freezes, and the next hit teleports the ball to centre court.

First player to 5 points wins. Ball speed scales with rally length.

---

## Engineering Notes & Lessons Learned

- **Voltage mismatch on 7-segment displays.** The displays we sourced need 1.6 V above what the Alchitry's I/O can drive, so we added NPN/PNP transistors as low-side / high-side switches per segment.
- **Hand-soldered 16×32 WS2812B matrix.** Cutting and re-soldering 16 strips of 32 LEDs into a serpentine layout is tedious and creates a large debugging surface; a pre-fab matrix would be the right call for v2.
- **Pixel-art tooling.** Encoding 512-LED frames by hand was both error-prone and demoralising. We wrote a small Python pipeline that consumes images and emits the encoded bit-arrays the display driver expects.
- **Custom ALU ops paid off.** Folding direction-vector reflection (`WALCOL`, `PADCOL*`) and ball motion (`MOVBAL*`) into the ALU collapsed what would otherwise have been a sprawling branch tree in the FSM into single-cycle, single-state transitions.
- **Inclusivity, deliberately.** 100 mm dome buttons are operable with a palm — friendlier to limited fine-motor users than tactile switches — and the 67.5 cm cabinet width seats two players comfortably without crowding.

---

## Sustainability

- **Renewable enclosure:** custom-cut plywood instead of large 3D-printed plastics or acrylic shells.
- **Shared common ground** across all five buttons cuts copper/solder/insulation usage.
- **I/O multiplexing** on the 7-segment displays (16 → 9 pins) and **single-data-line WS2812B** drive minimise wiring.

---

## Team 31 — 0.5 GPA Interest Group

| Member | Contributions |
| --- | --- |
| Brian Wong Wei Xiang        | LED matrix, laser cutting/engraving, button hardware, display & hardware design, poster |
| **Cliffton Owen Gunawan**   | FSM ideation, new ALU operations, project report |
| Giorgio Remiel Pohar        | Datapath & display logic implementation, hardware assembly, game-mode ideation/implementation |
| Jeremy Leonard Purnomo      | 7-segment display, wiring, hardware assembly |
| Jovyan                      | Datapath ideation & schematic, project report |
| Vincent Alexander Yauvira   | FSM implementation, new ALU operations + testbenches, game-mode ideation/implementation, pixel-art tooling |

---

## References

- Natalie Agus — [WS2812B driver reference (`ram_mode.luc`)](https://github.com/natalieagus/ws2812b-v2/blob/main/source/ram_mode.luc)
- SUTD 50.002 FPGA notes — [fpga_3_2024](https://natalieagus.github.io/50002/fpga/fpga_3_2024), [ws2812b](https://natalieagus.github.io/50002/fpga/ws2812b)
- [Alchitry Lab V2 documentation](https://alchitry.com/tutorials/)

---

## License

This repository is released as coursework documentation for SUTD 50.002. Please credit Team 31 if you build on it.
