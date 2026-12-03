# ⚡ Project 11: Hardware Switch Debouncer & Discrete Schmitt Trigger (74HC00 + RC + 74HC393)

> Two-phase "Before & After" hardware testbed demonstrating mechanical contact bounce (`5–20 ms`) on a `74HC393` binary counter and eliminating it completely using an RC low-pass network paired with a **discrete Schmitt Trigger** synthesized from standard `SN74HC00N` (`2-Input NAND`) gates via positive resistive feedback.

---

## 📋 Components Bill of Materials

| Component | Qty | Value / Specs | Purpose |
| :--- | :---: | :--- | :--- |
| `Quad 2-Input NAND IC` | 1 | `SN74HC00N` (DIP-14) | Two gates wired as a non-inverting buffer with hysteresis |
| `4-Bit Binary Counter` | 1 | `74HC393N` (DIP-14) | Falling-edge (`1 -> 0`) pulse counter & bounce detector |
| `Power Supply Module` | 1 | `MB102` (`+5.0V` rail, `9V` DC adapter) | Stable regulated `+5.0V` logic rail with on-board decoupling |
| `Pull-Up / Timing Resistor` | 1 | `10 kΩ`, 0.25W | Pull-up to `+5V` and RC charging path ($\tau = 10\text{ ms}$) |
| `Timing Capacitor` | 1 | `1 µF` ceramic (`105`) | Integrates contact chatter across the bounce window |
| `Input Resistor` ($R_{in}$) | 1 | `10 kΩ`, 0.25W | Connects the RC node to the Schmitt summing node |
| `Feedback Resistor` ($R_f$) | 1 | `47 kΩ`, 0.25W | Positive feedback path (`1 : 4.7` hysteresis ratio) |
| `Output HF Filter` | 1 | `10 nF` ceramic (`103`) | Suppresses high-frequency switching glitches on `CP0` |
| `Tactile Pushbutton` | 1 | 4-pin (Phase 1) / 2-pin (Phase 2) | Mechanical switch shorted to `GND` when pressed |
| `Binary Readout` | 4 + 4 | 4× 5mm Red LEDs + 4× `470 Ω` | Visual binary display of $Q_0\dots Q_3$ |
| `Prototyping Platform` | 1 | Solderless Breadboard `MB-102` | Modular layout with grounded unused CMOS inputs |

---

## ⚡ Circuit Architecture & Signal Flow

```mermaid
flowchart LR
    VCC["+5.0V (MB102)"] -->|"10 kΩ Pull-up"| RC["RC Node"]
    BTN["Pushbutton to GND"] --> RC
    C1["1 µF (105) to GND"] --- RC

    RC -->|"R_in = 10 kΩ"| SUM["Summing Node (Pins 1, 2)"]
    SUM --> G1["74HC00 Gate 1 (NOT, Pin 3)"]
    G1 --> G2["74HC00 Gate 2 (NOT, Pin 6)"]

    G2 -->|"R_f = 47 kΩ (Positive Feedback)"| SUM
    G2 -->|"10 nF (103) to GND"| SNUB["Glitch Filter"]
    G2 -->|"Falling Edge 1 -> 0"| CNT["74HC393 Pin 1 (CP0)"]
    CNT --> LEDS["4x LEDs (Q0..Q3) + 470 Ω"]
```

---

## 🔬 Core Physics & Operating Principles

### 1. Why Raw RC Filtering Alone Is Not Enough
Connecting a tactile button straight to a `74HC393` clock input (`Phase 1`) causes erratic jumps (`+2`, `+3`) because mechanical contacts physically bounce for `5–20 ms`, whereas `74HC` logic responds to nanosecond transitions. Adding an RC filter smooths the voltage curve, but creates a **slow transition ramp** across the CMOS threshold region ($\sim 2.5\text{ V}$). Standard CMOS gates spending milliseconds near their linear transition region amplify power-rail noise and self-oscillate.

### 2. Synthesizing a Schmitt Trigger from `74HC00`
Two `2-Input NAND` gates are converted into inverters (shorting `1A+1B` and `2A+2B`) and cascaded in series (`Pins 1,2 -> 3 -> 4,5 -> 6`) to obtain a **non-inverting** buffer. Feeding the output (`Pin 6`) back to the input (`Pins 1,2`) through $R_f = 47\text{ k}\Omega$ against $R_{in} = 10\text{ k}\Omega$ establishes two distinct switching thresholds around $V_{th} \approx 2.5\text{ V}$:

* **Upper Threshold (Rising Edge on Release):**
  $$V_{T+} = V_{th} \left(1 + \frac{R_{in}}{R_f}\right) = 2.5 \cdot \left(1 + \frac{10}{47}\right) \approx 3.03\text{ V}$$
* **Lower Threshold (Falling Edge on Press):**
  $$V_{T-} = \frac{V_{th}(R_{in} + R_f) - V_{CC} \cdot R_{in}}{R_f} = \frac{2.5 \cdot 57 - 5.0 \cdot 10}{47} \approx 1.97\text{ V}$$

The resulting **$\approx 1.06\text{ V}$ hysteresis deadband** snaps the gate decisively out of the transition zone, producing a single clean `1 -> 0` falling edge on `74HC393` upon each button press and zero spurious clocks upon release.

---

## 📸 Working Hardware Photos

### Phase 1: Unfiltered Button Connected Directly to `74HC393` (Contact Bounce Observed)
*Direct mechanical actuation causes missed counts and `+2 / +3` skips per click:*

![Phase 1 Top View](./img/proj11_phase1_debouncer_top.jpg)
![Phase 1 Angle View](./img/proj11_phase1_debouncer_angle.jpg)

### Phase 2: RC Filter + Discrete `74HC00` Schmitt Trigger + `MB102` Supply (Clean `+1` Count)
*Complete prototype with `10 kΩ / 47 kΩ` positive feedback, `1 µF` RC tank, `10 nF` clock line filter, and grounded unused CMOS inputs:*

![Phase 2 Top View](./img/proj11_phase2_debouncer_top.jpg)
![Phase 2 Angle View](./img/proj11_phase2_debouncer_angle.jpg)
![Phase 2 Full Board View](./img/proj11_phase2_debouncer_full.jpg)

---

## 🛠️ Hardware Debugging & Bench Insights

1. **9V Battery / Linear Regulator Brownout:** Initial Phase 2 runs powered via a depleted 9V PP3 battery through `L7805CV` sagged to `3.60–4.00 V` under LED load, destabilizing switching thresholds during rapid clicks. **Fix:** Migrated the breadboard rail to the regulated `MB102` power module fed by a `9V` wall adapter, restoring a rock-solid `+5.0 V` bus with on-board decoupling.
2. **Double-Triggering During Slow Release Ramp:** Early builds with `20 kΩ / 100 kΩ` feedback and long un-decoupled power leads occasionally clocked the counter on both press and release due to high-frequency oscillation near threshold. **Fix:** Halved the divider impedance to `10 kΩ / 47 kΩ` (preserving the `~1.06 V` hysteresis while doubling noise immunity) and added a `10 nF` (`103`) capacitor from `Pin 6` to `GND` to suppress nanosecond transients.
3. **CMOS Floating Input Discipline:** Unused gates on `SN74HC00N` (`Pins 9, 10, 12, 13`) and the unused second counter on `74HC393` (`Pins 12, 13`) were tied firmly to `GND`, eliminating touch-induced false triggers.

---

## 👤 Author
* **GitHub:** [@d1amantelz](https://github.com/d1amantelz)
* **Part of:** [Electronics Lab](../README.md)
