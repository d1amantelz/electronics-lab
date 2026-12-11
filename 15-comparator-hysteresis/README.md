# ⚡ Project 15: Light-Level Comparator with Hysteresis (LM358N + 2N3904 + HK19F)

> A first analog-to-digital threshold node: one half of a dual op-amp `LM358N` works as a comparator, and a `100 kΩ` resistor from `OUT1` back to the **non-inverting** input adds positive feedback, turning a single noisy threshold into a Schmitt trigger with two separate switching levels. A `GL5528` photoresistor divider drives the sensor input, a `10 kΩ` potentiometer sets `V_ref ≈ 4.59 V`, and a `2N3904` low-side switch drives a `9 V` `HK19F` relay. Measured window: `V_TH ≈ 5.0 V` on darkening, `V_TL < 4.0 V` on brightening — about `1.0 V` of hysteresis, and the relay clicks exactly once per crossing instead of chattering around dusk.

---

## 📋 Components Bill of Materials

| Component | Qty | Value / Specs | Purpose |
| :--- | :---: | :--- | :--- |
| `Dual Op-Amp` | 1 | `LM358N` (DIP-8) | Comparator with hysteresis (channel 1) + tied-off unity buffer (channel 2) |
| `Photoresistor` | 1 | `GL5528` | Lower leg of the light-sensor divider |
| `Potentiometer` | 1 | `10 kΩ` (`X 103`) | Adjustable reference threshold `V_ref` on `-IN1` |
| `Resistors` | 3 | `10 kΩ` | Divider upper leg, hysteresis input resistor `R_in` |
| `Feedback Resistor` | 1 | `100 kΩ` | Positive feedback `R_f`, sets the hysteresis window |
| `Base Resistor` | 1 | `2.2 kΩ` | Limits `2N3904` base current (`I_B ≈ 3.09 mA`) |
| `Load Resistor` | 1 | `1 kΩ` | Current limiting for the indicator LED |
| `NPN Transistor` | 1 | `2N3904` (TO-92) | Low-side power switch for the relay coil |
| `Flyback Diode` | 1 | `1N4148` | Clamps the coil's inductive kickback |
| `Relay` | 1 | `HK19F DC9V-SHG` | Switches the output load (`COM` / `NO` contacts) |
| `Ceramic Capacitor` | 1 | `0.1 µF` (`104`) | Supply decoupling at `LM358N` pins `8` and `4` |
| `LED` | 1 | White / blue, 5 mm | Visual confirmation that the relay has pulled in |

---

## 🔌 Power Node & LM358N Limits

The board runs from a single `+9 V` source feeding both `MB-102` rails (`GND` and `+9 V` stitched together). A `0.1 µF` (`104`) ceramic sits right at pins `8` (`VCC`) and `4` (`GND`) to absorb the rail sag when the relay coil (`~30–40 mA`) pulls in.

> **Critical `LM358N` datasheet limits**
> 1. **Not rail-to-rail at the top:** `V_OH ≈ V_CC - 1.5 V ≈ +7.5 V` at a `+9 V` rail (`V_OL ≈ 0.03 V`).
> 2. **Input common-mode range `V_ICR`:** `0 … (V_CC - 1.5 V)`. Above `+7.5 V` the op-amp enters a blind zone and no longer compares its inputs correctly.
> 3. **Second channel must not float:** an open unused amplifier self-oscillates and heats up. Channel 2 is wired as a unity buffer — `OUT2` (pin `7`) tied to `-IN2` (pin `6`), `+IN2` (pin `5`) to `GND`.

---

## ⚡ Circuit Architecture & Signal Flow

```mermaid
flowchart LR
    DIV["Divider: 10 kΩ (+9 V) + GL5528 (GND)"] -->|"R_in = 10 kΩ"| PIN3["LM358N +IN1 (pin 3)"]
    POT["10 kΩ pot (V_ref = 4.59 V)"] --> PIN2["LM358N -IN1 (pin 2)"]
    PIN3 --> CMP["Comparator (channel 1)"]
    PIN2 --> CMP
    CMP -->|"OUT1 (pin 1)"| RF["R_f = 100 kΩ (positive feedback)"]
    RF --> PIN3
    CMP -->|"R_B = 2.2 kΩ"| Q1["2N3904 low-side switch"]
    Q1 -->|"Collector"| COIL["HK19F coil + 1N4148"]
    COIL -->|"NO contact"| LED["LED + 1 kΩ"]
```

---

## 🔬 Core Physics & Engineering Principles

### 1. A Comparator Beats a Potentiometer by Positive Feedback, Not by Precision
A plain comparator compares `V_in` with one fixed `V_ref`. Around dusk the `GL5528` signal crawls through that single level at millivolt scale, and any ripple makes the relay rattle. Feeding `100 kΩ` from `OUT1` back into `+IN1` shifts the threshold depending on the output state, producing two distinct trip points:

$$
V_{TH} = V_{ref}\left(1 + \frac{R_{in}}{R_f}\right) - V_{OL}\frac{R_{in}}{R_f}, \qquad
V_{TL} = V_{ref}\left(1 + \frac{R_{in}}{R_f}\right) - V_{OH}\frac{R_{in}}{R_f}
$$

### 2. Where the `~1 V` Window Comes From
With `R_in = 10 kΩ` (plus the divider's own source resistance) and `R_f = 100 kΩ`, the textbook span works out to:

$$
\Delta V = V_{TH} - V_{TL} \approx V_{OH}\frac{R_{in}}{R_f} \approx 7.5\,\text{V} \cdot 0.1 \approx 0.75\,\text{V}
$$

The bench measured roughly `1.0 V`, because the `10 kΩ` sensor leg is not an ideal source — its `GL5528` resistance varies from a few `kΩ` in light to `~1 MΩ` in darkness, so the effective `R_in` of the positive-feedback summation is larger than the nominal resistor alone.

### 3. The Signal Must Rise on Darkening
The sensor divider is `10 kΩ` to `+9 V` on top and `GL5528` to `GND` on the bottom, so the midpoint voltage **increases** as light drops and the photoresistor climbs toward `~1 MΩ`. Swapping the legs inverts the logic and the comparator then latches the wrong way — a mistake that cost one debugging round here.

### 4. Low-Side Switching and Deep Saturation
`OUT1` high is `+7.5 V`, so the base current is `I_B ≈ (7.5 V - 0.7 V) / 2.2 kΩ ≈ 3.09 mA`. With `β ≥ 50` the `2N3904` can sink well over `150 mA` against a coil draw of `30–40 mA`, keeping `V_CE(sat)` low and the transistor cold. The `HK19F` coil is inductive, so the `1N4148` must sit antiparallel across it (cathode to `+9 V`) to give the collapsing field a path that bypasses the collector.

### 5. Inputs Above `V_ICR` Are Silent Failures
If `-IN1` ever climbs above `+7.5 V` — a floating pot ground was enough to do it (`8.18 V` measured) — the `LM358N` stops comparing and `OUT1` parks at `V_OL`. The circuit looks "stuck low" while being electrically intact, which is why the `V_ref` measurement belongs to the first step of every troubleshooting pass.

---

## 🔢 Verification Table (Bench-Measured, `DT9205A`)

| State / Node | Measured | Expected / Note |
| :--- | :---: | :--- |
| Reference `V_ref` (`-IN1`, pin 2) | `4.59 V` | Inside the valid `LM358N` range (`< 7.5 V`) |
| Upper threshold `V_TH` (darkening) | `~5.0 V` | Relay pulls in with one clean click |
| Lower threshold `V_TL` (brightening) | `< 4.0 V` (`3.x V`) | Releases without chatter |
| Actual hysteresis window `ΔV` | `~1.0 V` | Wider than the calculated `0.75 V` due to divider resistance |
| `OUT1` (pin 1) at rest | `0.03 V` | Healthy `V_OL` |
| Thermal state of `LM358N` / `2N3904` | Cold | Channel-2 tie-off and switch saturation both work |

---

## 📸 Working Hardware Photos

### Darkness — Relay Pulled In
*Photoresistor shadowed: `+IN1 > V_TH`, `OUT1` jumps to `+7.5 V`, the `2N3904` saturates, the `HK19F` clicks and the indicator LED lights:*

![Project 15 Dark On](./img/proj15_comparator_dark_on.jpg)

### Light — Relay Released
*Ambient light on the `GL5528`: the divider falls below `V_TL`, the comparator returns to `V_OL`, the relay drops out and the LED goes dark:*

![Project 15 Light Off](./img/proj15_comparator_light_off.jpg)

---

## 🛠️ Troubleshooting Log

1. **Reversed supply rail.** The circuit was dead on `+9 V`: the red crocodile clip reached the blue (`-`) rail through a white jumper, where the `2N3904` emitter and `LM358N` pin `4` lived. Fixed by metering polarity with the `DT9205A` and re-routing `+9 V` / `GND` to both rails.
2. **Flyback diode backwards.** The relay never pulled in: the `1N4148` had its cathode (black band) at the collector and its anode at `+9 V`, so it conducted and shorted the coil. Flipped to cathode `+9 V`, anode collector.
3. **Potentiometer without ground.** `-IN1` sat at `8.18 V` and `OUT1` stayed at `0.03 V` — the pot's `GND` lead was not making contact, pushing the input into the `V_ICR` blind zone. Restoring the ground and re-trimming to `V_ref = 4.59 V` fixed it.
4. **Sensor divider inverted.** `+IN1` read `6.20 V` in light and `3.0 V` in darkness: `GL5528` was on top toward `+9 V` with the `10 kΩ` below. Swapping the legs (`10 kΩ` to `+9 V`, `GL5528` to `GND`) restored the expected rise on darkening.
5. **`NC` instead of `NO`, plus a reversed LED.** The LED was either always on or anti-phase with the relay clicks: the load was wired to the normally-closed group of the two-pole `HK19F`, and the LED polarity was reversed. Continuity-checked `COM–NO` on one contact group and re-fitted the LED with its anode through `1 kΩ` to `+9 V` and cathode to the switched `NO` contact.

---

## 👤 Author
* **GitHub:** [@d1amantelz](https://github.com/d1amantelz)
* **Part of:** [Electronics Lab](../README.md)
