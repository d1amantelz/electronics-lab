# ⚡ Project 13: 1-Bit Full Adder (74HC86 XOR + 74HC08 AND + 74HC32 OR)

> Combinational arithmetic on discrete CMOS gates: two `74HC86` XOR gates compute the odd-parity sum, while a parallel `74HC08` / `74HC32` branch generates the carry from the shared `A ⊕ B` node. Three `10 kΩ` pull-ups with jumper selectors set `A`, `B` and `Cin`, and the result is read from two `470 Ω` LED channels. All `8` input combinations verified against the truth table on breadboard `MB-102`.

---

## 📋 Components Bill of Materials

| Component | Qty | Value / Specs | Purpose |
| :--- | :---: | :--- | :--- |
| `Quad 2-Input XOR IC` | 1 | `74HC86` (DIP-14) | `A ⊕ B` intermediate node and final `Sum = (A ⊕ B) ⊕ Cin` |
| `Quad 2-Input AND IC` | 1 | `74HC08` (DIP-14) | `A · B` and `Cin · (A ⊕ B)` product terms |
| `Quad 2-Input OR IC` | 1 | `74HC32` (DIP-14) | Carry merge: `Cout = A·B + Cin·(A ⊕ B)` |
| `Input Pull-Ups` | 3 | `10 kΩ` | Default logic `1` on `A`, `B`, `Cin`; jumper to `GND` forces `0` |
| `Bit Selectors` | 3 | Jumper wires (`+5V` / `GND`) | Single-handed static bit entry without buttons |
| `Sum / Carry Readout` | 2 + 2 | 2× 5mm Green LEDs + 2× `470 Ω` | Visual `Sum` and `Cout` indicators |
| `Power Supply Module` | 1 | `MB102` (`+5.0V` rail, `9V` DC adapter) | Regulated `+5.0V` logic rail across both breadboard buses |
| `Prototyping Platform` | 1 | Solderless Breadboard `MB-102` | Unified layout, three DIP-14 packages in a column |

---

## ⚡ Circuit Architecture & Signal Flow

```mermaid
flowchart LR
    A["Input A (10 kΩ pull-up + jumper)"] --> XOR1["74HC86 1Y = A ⊕ B"]
    B["Input B (10 kΩ pull-up + jumper)"] --> XOR1
    XOR1 --> XOR2["74HC86 2Y = Sum = (A ⊕ B) ⊕ Cin"]
    CIN["Input Cin (10 kΩ pull-up + jumper)"] --> XOR2
    XOR1 --> AND2["74HC08 1Y = Cin · (A ⊕ B)"]
    CIN --> AND2
    A --> AND1["74HC08 2Y = A · B"]
    B --> AND1
    AND1 --> OR1["74HC32 1Y = Cout"]
    AND2 --> OR1
    XOR2 -->|"470 Ω"| LED_S["Sum LED"]
    OR1 -->|"470 Ω"| LED_C["Cout LED"]
```

---

## 🔬 Core Physics & Engineering Principles

### 1. Sum Is Odd Parity, Not Addition
Binary addition of three bits is a parity problem: `Sum = 1` exactly when an odd number of inputs are high. A two-input XOR already outputs the parity of two inputs, so cascading a second XOR with `Cin` yields the parity of all three:

$$
\text{Sum} = A \oplus B \oplus C_{in}
$$

No single 2-input gate can express this — the sum path is only realisable as a cascade of two XOR stages.

### 2. Carry Reuses the `A ⊕ B` Node
The textbook sum-of-products form `Cout = A·B + B·Cin + A·Cin` needs three AND gates and two OR levels. Sharing the intermediate XOR output collapses it to two products plus one OR:

$$
C_{out} = A \cdot B + C_{in} \cdot (A \oplus B)
$$

This saves one gate and one propagation stage, and it is the reason the carry branch taps the XOR output instead of the raw inputs. `Cout` is `1` whenever at least two inputs are high.

### 3. Static CMOS Input Discipline
`74HC` inputs are high-impedance MOSFET gates — a floating input drifts with leakage and capacitive pickup, producing intermittent, temperature-dependent output states. Each bit selector therefore sits behind a `10 kΩ` pull-up to `+5.0V` so that an open jumper reads a defined logic `1` (`≈5 µA` leakage current), while a jumper to `GND` overrides it with `≈0.5 mA`. Static, debounced-by-design levels mean no Schmitt trigger or RC filter is needed here, unlike Project 11.

### 4. Identical Pinouts, Different Truth Tables
`74HC86`, `74HC08` and `74HC32` are all quad 2-input DIP-14 devices with the same pin map (`1A`=1, `1B`=2, `1Y`=3, `GND`=7, `VCC`=14). Swapping the AND and OR packages therefore keeps the circuit powered and wired correctly while silently corrupting the carry logic — a failure that only the truth table exposes, not a multimeter continuity check.

### 5. Propagation Delay & LED Budget
The sum path is two gate delays deep, the carry path three (`≈10 ns` per gate at `+5 V`), so manual testing is nowhere near the limit. Each LED draws `(5.0 V - 2.0 V) / 470 Ω ≈ 6.4 mA`; two channels total `≈12.8 mA`, far inside the CMOS package limits.

---

## 🔢 Truth Table Verification

`S1 = A ⊕ B` is the shared intermediate node. All eight rows were checked on `MB-102` with the two LEDs:

| A | B | Cin | S1 = A⊕B | Sum | A·B | Cin·S1 | Cout |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | **0** | 0 | 0 | **0** |
| 0 | 0 | 1 | 0 | **1** | 0 | 0 | **0** |
| 0 | 1 | 0 | 1 | **1** | 0 | 0 | **0** |
| 0 | 1 | 1 | 1 | **0** | 0 | 1 | **1** |
| 1 | 0 | 0 | 1 | **1** | 0 | 0 | **0** |
| 1 | 0 | 1 | 1 | **0** | 0 | 1 | **1** |
| 1 | 1 | 0 | 0 | **0** | 1 | 0 | **1** |
| 1 | 1 | 1 | 0 | **1** | 1 | 1 | **1** |

Every row matched the predicted `Sum` / `Cout` pair on the first pass after the package mix-up was corrected.

---

## 📸 Working Hardware Photos

### Breadboard Layout (Three-Stage Logic Column)
*`MB102` power at the top, three DIP-14 packages stacked in the centre column (`74HC86` → `74HC08` → `74HC32`), three `10 kΩ` pull-ups with jumper selectors on the left, and the `Sum` / `Cout` LED pair at the bottom right:*

![Project 13 Top View](./img/proj13_full_adder_top.jpg)
![Project 13 Overview](./img/proj13_full_adder_overview.jpg)

### Gate Packages & Input Wiring
*Close-up of the cascaded XOR stage and the `A` / `B` / `Cin` jumper harness feeding the first gate pair:*

![Project 13 Gate Packages](./img/proj13_full_adder_chips.jpg)
![Project 13 Input Wiring](./img/proj13_full_adder_wiring.jpg)

---

## 🛠️ Bench Notes

1. **CRUMB → Iron Migration:** The adder was first assembled as a simulator model and then rebuilt on `MB-102`. Moving to real packages immediately exposed a wiring issue the simulator forgave: the `74HC08` and `74HC32` positions were swapped, so carry stayed low on `1 + 1` rows.
2. **Floating DuPont Cleanup:** Loose signal jumpers at the gate inputs caused intermittent LED states between tests. Re-seating the short solid-core links and keeping every selector on the pull-up rail eliminated the ghost readings.
3. **Full Sweep Check:** All `8` combinations of `A`, `B`, `Cin` were walked in binary order (`000` → `111`) and compared line by line with the truth table above — `Sum` and `Cout` matched on every row, closing the project audit.

---

## 👤 Author
* **GitHub:** [@d1amantelz](https://github.com/d1amantelz)
* **Part of:** [Electronics Lab](../README.md)
