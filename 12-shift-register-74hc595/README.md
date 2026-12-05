# ⚡ Project 12: 8-Bit Shift Register & Serial-to-Parallel Bridge (74HC595 + 74HC00 Debouncer)

> Standalone manual hardware testbed demonstrating serial-to-parallel data conversion on a `74HC595` 8-bit shift register without a microcontroller. Driven by a clean bounce-free clock (`SH_CP`) from the Project 11 discrete `SN74HC00N` Schmitt trigger, a single-hand jumper-selectable `DS` data line with `10 kΩ` pull-down, an independent `ST_CP` latch pushbutton, and an 8-LED bar safely budgeted within the `70 mA` IC package limit.

---

## 📋 Components Bill of Materials

| Component | Qty | Value / Specs | Purpose |
| :--- | :---: | :--- | :--- |
| `8-Bit Shift Register` | 1 | `74HC595` (DIP-16) | Dual-stage serial-in / parallel-out shift & storage register |
| `Quad 2-Input NAND IC` | 1 | `SN74HC00N` (DIP-14) | Discrete Schmitt trigger debouncer for `SH_CP` clock input |
| `Power Supply Module` | 1 | `MB102` (`+5.0V` rail, `9V` DC adapter) | Regulated `+5.0V` logic rail across both breadboard buses |
| `Decoupling Capacitors` | 2 | `0.1 µF` (`104`) + `10 nF` (`103`) | Local transient decoupling at `74HC595` and `SH_CP` glitch filter |
| `Debouncer RC & Feedback` | 4 + 1 | `10 kΩ`, `10 kΩ`, `47 kΩ`, `1 µF` (`105`), pushbutton | Clean `0 -> 1` rising edges on `SH_CP` (`~1.06 V` hysteresis) |
| `Latch & Data Control` | 1 + 2 | Pushbutton (`ST_CP`), jumper (`DS`), `2× 10 kΩ` | Pulled-down `ST_CP` latch strobe and `DS` (`+5V / GND`) bit selector |
| `Parallel LED Output` | 8 + 8 | 8× 5mm Red LEDs + 8× `470 Ω` | Visual 8-bit readout (`QA..QH`, left-to-right) |
| `Prototyping Platform` | 1 | Solderless Breadboard `MB-102` | Unified breadboard layout with unused CMOS gates grounded |

---

## ⚡ Circuit Architecture & Signal Flow

```mermaid
flowchart LR
    PWR["MB102 (+5.0V)"] -->|"Power + 0.1 µF"| REG["74HC595"]
    BTN_SH["Clock Button + RC (10 kΩ + 1 µF)"] --> SCHMITT["SN74HC00N Schmitt Trigger"]
    SCHMITT -->|"Bounce-Free Edge (0 -> 1)"| SHCP["74HC595 Pin 11 (SH_CP)"]

    WIRE_DS["DS Jumper (+5V / GND) + 10 kΩ Pull-Down"] -->|"Logic Level (0 / 1)"| DS["74HC595 Pin 14 (DS)"]
    BTN_ST["Latch Button + 10 kΩ Pull-Down"] -->|"Rising Edge (0 -> 1)"| STCP["74HC595 Pin 12 (ST_CP)"]

    CTRL["/MR = +5V, /OE = GND"] --> REG
    REG -->|"QA..QH via 8x 470 Ω"| LEDS["8x LEDs (Left-to-Right: QA..QH)"]
```

---

## 🔬 Core Physics & Engineering Principles

### 1. Dual-Register Isolation (Shift vs. Storage)
The `74HC595` contains two separate 8-bit registers:
* **Shift Register (`SH_CP`):** Samples the `DS` level on every rising edge (`0 -> 1`) and shifts all bits one stage down the chain (`DS -> QA -> QB -> ... -> QH -> QH'`).
* **Storage / Latch Register (`ST_CP`):** Holds the 8 parallel outputs (`QA..QH`) completely steady while new bits are shifted in, updating all 8 LEDs simultaneously on a single rising edge (`0 -> 1`) of `ST_CP`.

### 2. Package Current Budget vs. Per-Pin Rating
While a single `74HC595` output pin is rated up to `35 mA`, the **total continuous current through `VCC` and `GND` is capped at `70 mA`**. Using `+5.0 V` supply and red LEDs ($V_F \approx 2.0\text{ V}$):
* **`220 Ω` (unsafe for 8 channels):** $\frac{3.0\text{ V}}{220\ \Omega} \approx 13.6\text{ mA} \times 8 \approx 109\text{ mA} > 70\text{ mA}$
* **`470 Ω` (chosen):** $\frac{3.0\text{ V}}{470\ \Omega} \approx 6.4\text{ mA} \times 8 \approx 51.1\text{ mA} < 70\text{ mA}$ — bright readout with a ~`19 mA` safety margin.

### 3. Level Sensitivity vs. Edge Sensitivity
`DS` is sampled only when `SH_CP` rises, so manual jumper transitions on `DS` (kept non-floating by a `10 kΩ` pull-down) do not require debouncing. `SH_CP`, however, responds to nanosecond rising edges and relies on the discrete `SN74HC00N` Schmitt trigger (`10 kΩ / 47 kΩ`) to guarantee exactly one shift per click.

---

## 📸 Working Hardware Photos

### Breadboard Layout (Power, Debouncer & `74HC595` Stage)
*Integrated layout on Breadboard #2 showing `MB102`, `SN74HC00N` Schmitt debouncer, `74HC595` with local `0.1 µF` decoupling, pulled-down `DS` jumper & `ST_CP` button, and 8× `470 Ω` LED channels:*

![Project 12 Top View](./img/proj12_shift_register_top.jpg)
![Project 12 Front View](./img/proj12_shift_register_front.jpg)
![Project 12 Side View](./img/proj12_shift_register_side.jpg)
![Project 12 Close-up](./img/proj12_shift_register_closeup.jpg)

### Hardware Verification: `10110010` and `10000000`
*Bit-by-bit serial entry (`0,1,0,0,1,1,0,1` for `10110010`, and `0,0,0,0,0,0,0,1` for `10000000`) latched cleanly onto `QA..QH` on the very first power-up:*

![Pattern 10110010 Full Board](./img/proj12_pattern_10110010_full.jpg)
![Pattern 10110010 LEDs](./img/proj12_pattern_10110010_leds.jpg)
![Pattern 10000000 LEDs](./img/proj12_pattern_10000000_leds.jpg)

### Logic Analyzer Verification (`Saleae Logic 2`, `4 MS/s`)
*Captured on an 8-channel USB logic analyzer (`D0` -> `DS`, `D1` -> `SH_CP` after the `SN74HC00N` Schmitt trigger, `D2` -> `ST_CP`): clean rectangular `SH_CP` clock pulses without contact bounce, level transitions on `DS`, and the final `ST_CP` latch strobe updating the `10101010` LED pattern:*

![Project 12 Logic Analyzer Setup](./img/proj12_logic_analyzer_setup.jpg)
![Project 12 Logic Analyzer Waveform](./img/proj12_logic_analyzer_waveform.png)

---

## 🛠️ Bench Notes

1. **Single-Handed Data Entry:** Using a `10 kΩ` pull-down resistor on `DS` paired with a movable jumper wire (`+5V / GND`) eliminated the need to hold down a data button while clicking `SH_CP`, while guaranteeing `DS` never floats during switching.
2. **Active-LOW Control Discipline:** `/MR` (Pin 10) is tied firmly to `+5.0 V` and `/OE` (Pin 13) to `GND`, preventing unintended register resets or `Hi-Z` output floating.
3. **Zero-Glitch First Run:** Reusing the verified Project 11 `SN74HC00N` Schmitt debouncer directly for `SH_CP` resulted in accurate 8-bit shifts on the very first run (`10110010` and `10000000`).

---

## 👤 Author
* **GitHub:** [@d1amantelz](https://github.com/d1amantelz)
* **Part of:** [Electronics Lab](../README.md)
