# ⚡ Project 14: 4-Bit Controlled Adder–Subtractor (74HC283 + 74HC86)

> A supervised 4-bit ALU core: one `SN74HC283N` ripple-carry adder does the arithmetic, and one `SN74HC86N` quad XOR turns it into a reversible block — `SUB = 0` passes operand `B` straight through (`A + B`), while `SUB = 1` inverts all four `B` bits and injects a `1` into `C0`, which is exactly two's-complement subtraction (`A - B`). Eight `6×6 mm` tactile buttons with `10 kΩ` pull-downs enter both operands, five LEDs (`S4–S1` + `C4`) display the result, and all nine verification scenarios passed on two interlocked `MB-102` boards.

---

## 📋 Components Bill of Materials

| Component | Qty | Value / Specs | Purpose |
| :--- | :---: | :--- | :--- |
| `4-Bit Binary Full Adder` | 1 | `SN74HC283N` (DIP-16) | Adds `A1..A4` with `B1..B4` and `C0`, produces `S1..S4` + carry `C4` |
| `Quad 2-Input XOR IC` | 1 | `SN74HC86N` (DIP-14) | Conditionally inverts operand `B` when `SUB = 1` |
| `Tactile Push Buttons` | 8 | `6×6 mm`, 4-pin | Bit entry for `A1..A4` and `B1..B4` (active-high) |
| `Pull-Down Resistors` | 9 | `10 kΩ` | Hold every released button input and the `SUB` jumper at a defined logic `0` |
| `Mode Jumper` | 1 | DuPont to `+5 V` / removed | `0` — addition, `1` — subtraction |
| `Result LEDs` | 5 | 4× Red (`S1–S4`) + 1× Green (`C4`) | Binary result readout plus carry / borrow flag |
| `Current-Limiting Resistors` | 5 | `470 Ω` | LED protection (`≈6–7 mA` at `5 V`) |
| `Ceramic Decoupling Caps` | 2 | `0.1 µF` (`104`) | Local supply reservoir right at each IC's `VCC`/`GND` pins |
| `Power Supply Module` | 1 | `MB102` (`+5.0V` rail, `9V` DC adapter) | Regulated logic rail for both boards |
| `Prototyping Platform` | 2 | Interlocked `MB-102` breadboards | Front control panel + rear ALU core |

---

## 🔌 Two-Board Power Node & Architecture

Eight buttons, five LEDs and two logic packages do not fit around one usable control area, so the build is split across **two interlocked `MB-102` boards**:

- **Front board (control panel):** the eight tactile buttons `A1..A4` / `B1..B4` (one side to `+5 V`, the other to the IC input and through `10 kΩ` to `GND`) plus the `S1..S4` / `C4` LED row via `470 Ω` to `GND`.
- **Rear board (ALU core):** `SN74HC86N` (DIP-14) and `SN74HC283N` (DIP-16), the `SUB` jumper with its `10 kΩ` pull-down, and the `MB102` supply module.

> **Power warning:** the plastic `MB-102` latches join the boards **mechanically only** — the supply rails are not connected across the seam. Both `+5 V` and `GND` must be stitched with jumpers between the two boards, and the `0.1 µF` capacitors go as close as possible to pin `14/7` (`74HC86`) and pin `16/8` (`74HC283`) so the switching edge has a local current reservoir.

---

## ⚡ Circuit Architecture & Signal Flow

```mermaid
flowchart LR
    B["Operand B1-B4 (buttons + 10 kΩ pull-down)"] --> XOR["74HC86 (4× XOR)"]
    SUB["Mode SUB (0 = ADD, 1 = SUB)"] --> XOR
    A["Operand A1-A4 (buttons + 10 kΩ pull-down)"] --> ADD["74HC283 (4-bit adder)"]
    XOR -->|"B or NOT B"| ADD
    SUB -->|"C0 (Cin)"| ADD
    ADD --> S["Sum S4-S1 (4 LED + 470 Ω)"]
    ADD --> C4["Carry flag C4 (1 LED + 470 Ω)"]
```

---

## 🔬 Core Physics & Engineering Principles

### 1. There Is No Subtractor — Only Addition and Two's Complement
Unsigned subtraction is rewritten as addition with the **two's complement** (additional code: inverted operand plus one):

$$
A - B = A + \overline{B} + 1
$$

The adder hardware never changes. Only the operand path and the carry input change, which is why one datapath can serve both operations.

### 2. An XOR Is a Controllable Inverter
`XOR` outputs the parity of its inputs, so a control line wired to every `B_i` gate acts as a per-bit inversion switch:

- `SUB = 0`: `B_i ⊕ 0 = B_i` — operand passes unchanged, and `C0 = 0`.
- `SUB = 1`: `B_i ⊕ 1 = B̄_i` — all four bits flip, and `C0 = 1` supplies the `+1` of the formula.

Driving `C0` from the same `SUB` line keeps the operation and the `+1` physically inseparable — no second control signal to lose sync.

### 3. The Carry Flag Inverts Its Meaning Under Subtraction
At `SUB = 0`, `C4 = 1` is plain overflow (`A + B > 15`). At `SUB = 1` the adder physically computes `16 + A - B`, so:

- `A ≥ B` → result `≥ 16` → carry into the 5th bit → **`C4 = 1`**, no borrow, `S4–S1` holds the positive difference;
- `A < B` → result `< 16` → **`C4 = 0`**, a borrow occurred, and `S4–S1` holds the negative result in two's complement.

Reading `C4` as "overflow" in subtraction mode is therefore wrong; it is an active-low borrow indicator there.

### 4. Active-High Buttons Demand Pull-Downs
Every button and the `SUB` jumper sit above a `10 kΩ` resistor to `GND`. A released button or a pulled jumper cannot leave a high-impedance CMOS input floating — leakage and capacitive pickup would otherwise produce drifting, temperature-dependent levels. `≈0.5 mA` through the pressed contact wins easily against `≈5 µA` through the pull-down, so the state is unambiguous, and the mechanical contacts are slow enough that no debouncer is needed for a static readout.

### 5. Current Budget and Propagation Delay
Each LED draws `(5.0 V - 2.0 V) / 470 Ω ≈ 6.4 mA`; five channels total `≈32 mA`, under the `±50 mA` rail limit of the packages and far under the `±25 mA` per-output absolute maximum — although it runs above the `4 mA` point where `VOH` is specified, so the output high level sags slightly while still driving the LEDs. The critical path is `XOR` + carry ripple, a few tens of nanoseconds at `+5 V`, which manual button testing never approaches.

---

## 🔢 Verification Table (Bench-Measured)

| `SUB` | Buttons Pressed | Operation | Expected `S4 S3 S2 S1` | `C4` | Result on Board |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `0` | — | `0 + 0` | `0000` (`0`) | `0` | Passed |
| `0` | `A1..A4` / `B1..B4` one at a time | Bit routing check | `0001` / `0010` / `0100` / `1000` | `0` | Passed |
| `0` | `A2 + B2` | `2 + 2` | `0100` (`4`) | `0` | Passed |
| `0` | `A4 + B4` | `8 + 8` | `0000` (`0`, carry `16`) | `1` | Passed |
| `0` | `A3 + B1 + B3` | `4 + 5` | `1001` (`9`) | `0` | Passed |
| `1` | — | `0 - 0` | `0000` (`0`) | `1` | Passed |
| `1` | `A3 + B2` | `4 - 2` | `0010` (`2`) | `1` | Passed |
| `1` | `A2 + B3` | `2 - 4` | `1110` (`-2` in two's complement) | `0` | Passed |
| `1` | `A2 + B2 + B3` | `2 - 6` | `1100` (`-4` in two's complement) | `0` | Passed |

### Worked Examples

- **`4 - 2`:** `74HC86` inverts `0010` into `1101`; the adder evaluates `0100 + 1101 + 1 = 10010`. Output `S4..S1 = 0010` (`2`), `C4 = 1`.
- **`2 - 6`:** `74HC86` inverts `0110` into `1001`; the adder evaluates `0010 + 1001 + 1 = 01100`. Output `S4..S1 = 1100` (`12`, i.e. `-4` in two's complement), `C4 = 0`.

---

## 📸 Working Hardware Photos

### Labelled Control Panel
*Front board with `A1–A4`, `B1–B4`, the `S4–S1` row and the `Cout` indicator lit under `SUB = 1` at `0 - 0`:*

![Project 14 Labelled Panel](./img/proj14_alu_panel_labeled.jpg)

### Bit Routing Check
*Button `B4` pressed — the highest bit of operand `B` drives `S4` through the XOR bypass path:*

![Project 14 B4 Test](./img/proj14_alu_test_b4.jpg)

### ALU Core Packages
*`SN74HC86N` and `SN74HC283N` close-up with their decoupling capacitors and inter-board supply stitching:*

![Project 14 Chips Top](./img/proj14_alu_chips_top.jpg)
![Project 14 Chips Side](./img/proj14_alu_chips_side.jpg)

### Overall Layout
*Side view towards the `MB102` supply module and the `SUB` mode jumper:*

![Project 14 Overview](./img/proj14_alu_overview.jpg)

---

## 🛠️ Bench Notes

1. **Simulator Pinout Typo:** the `CRUMB` model of the `74HC283` mislabels the right-hand side of the package — pins `15, 14, 13` are drawn as `B3, A3, S3` and `12, 11, 10` as `A2, B2, S2`. On the real `SN74HC283N` those groups are bit `3` and bit `4` (`MSB`) respectively. Wiring strictly to the datasheet instead of the simulator symbol made the hardware migration work on the first attempt.
2. **Two Boards, Duplicated Rails:** because the `MB-102` latches are purely mechanical, both `+5 V` and `GND` were stitched with jumpers across the seam, and each IC got its own `0.1 µF` capacitor at the supply pins.
3. **Nothing Floating:** all eight buttons and the `SUB` jumper are referenced to `GND` through `10 kΩ`, so no CMOS input can float when a button is released or the DuPont is pulled.
4. **Four-Pin Button Orientation:** every `6×6 mm` tactile switch was continuity-checked with the `DT9205A` before power-up — the permanently bridged pair goes along one line, and the switched contact connects `+5 V` to the input only while pressed, which rules out a rail short.

---

## 👤 Author
* **GitHub:** [@d1amantelz](https://github.com/d1amantelz)
* **Part of:** [Electronics Lab](../README.md)
