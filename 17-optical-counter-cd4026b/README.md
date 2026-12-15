# ⚡ Project 17: Optical Pulse Counter with 7-Segment Display (`CD4026BE`)

> A microcontroller-free pulse counter combining an analog optical front-end (`GL5528` LDR + `500 kΩ` trimmer tuned to `~80 kΩ` + `100 nF` RC filter + `74HC14` Schmitt trigger) with a `CD4026BE` CMOS decade counter/decoder and a `5161AS` common-cathode 7-segment display.
>
> **Status:** Closed with an honest hardware verdict. The entire optical front-end, `74HC14` edge conditioning (`0 ↔ 4.67 V`, bounce-free on `Saleae Logic 2`), power decoupling, and `5161AS` display + resistor network (`all 7 segments` verified to form `8`) work as designed. Isolated bare-chip bench testing across all **3× `CD4026BE`** units (`TI 81A57FK E4`) on fresh breadboard rows confirmed a **defective / remarked IC batch** (`0 V` on `6, 7, 9, 10, 11`, diode-drop `0.6 V` on unloaded outputs `13/14`, drifting `2–4 V` levels). Project archived rather than burning time on counterfeit silicon.

---

## 📋 Components Bill of Materials

| Component | Qty | Value / Specs | Purpose |
| :--- | :---: | :--- | :--- |
| `Schmitt Trigger` | 1 | `74HC14` (DIP-14) | Hysteresis edge shaping + `0..5 V` rail-to-rail output |
| `Photoresistor` | 1 | `GL5528` | Contactless light-occlusion sensor |
| `Trimmer Pot` | 1 | `500 kΩ` (set to `~80 kΩ`) | Divider lower leg, ambient-light threshold tuning |
| `RC Filter Cap` | 1 | `100 nF` (`104` ceramic) | Suppresses `100 Hz` room-light flicker |
| `Counter / Decoder` | 3 (all tested) | `CD4026BE` (DIP-16, `TI 81A57FK E4`) | **Suspected counterfeit / defective batch** |
| `7-Segment Display` | 1 (of 3) | `5161AS` (`14.2 mm`, common cathode) | Digit output (`DP` left floating) |
| `Segment Resistors` | 7 | `220 Ω` / `330 Ω` | Independent current limiting per segment `a..g` |
| `Reset Pull-Down` | 1 | `10 kΩ` | Keeps `RESET` (pin `15`) LOW at idle |
| `Tactile Button` | 1 | `6×6×5 mm` | Manual reset input |
| `Decoupling Caps` | 2 | `100 nF` (`104` ceramic) | Local `VCC`–`GND` bypass per IC |
| `Power / Test` | — | `MB-102` (`+5 V`), `DT9205A`, `Saleae Logic 2` | Supply, node probing, waveform capture |

---

## ⚡ Circuit Architecture & Signal Flow

```mermaid
flowchart LR
    LIGHT["Finger / object shadow"] --> LDR["GL5528 (+5V) / 500 kΩ pot (~80 kΩ to GND)"]
    LDR --> RC["100 nF RC filter to GND"]
    RC --> SCHMITT["74HC14 (1A -> 1Y Schmitt inverter)"]
    SCHMITT -->|"Clean 0 <-> 4.67 V edge"| CLK["CD4026BE (Pin 1 CLOCK) — batch fault"]
    CTRL["CI=GND, DEI=+5V, RESET=10kΩ pull-down"] --> CLK
    CLK --> DISP["7× 220/330 Ω -> 5161AS (CC)"]
```

---

## 🔬 Bench Verification (`Saleae Logic 2` & `DT9205A`)

| Stage / Node | Test | Measured Result | Verdict |
| :--- | :--- | :--- | :---: |
| `74HC14` output (`1Y`) | Power-on before grounding trimmer leg | Single `733.25 µs` pulse at turn-on | Fixed |
| `74HC14` output (`1Y`) | Room lamp toggle (pot leg grounded) | Clean `650.66 ms` pulses, `1.058 s` period (`0.945 Hz`), zero bounce | Pass |
| `74HC14` output (`1Y`) | Finger shadow at `~80 kΩ` trimmer setting | Clean `541.67 ms` pulses, `1.46 s` period, zero bounce | Pass |
| `CD4026BE` pin `1` (`CLOCK`) | Metered while covering `GL5528` | `4.67 V` logic HIGH arrives at pin `1` | Pass |
| `5161AS` + `7×` resistors + jumpers | Tied each segment wire `a..g` directly to `+5 V` | All 7 segments lit evenly (complete `8`) | Pass |
| `3× CD4026BE` bare-chip test | Fresh board rows: `16/3=+5 V`, `8/2/1/15=0 V`, outputs open | Pins `6,7,9,10,11 = 0 V`; `12/13 = 5 V / 0.6 V`; `14 = 0.6 V`; drifting `2–4 V` | **Defective batch** |

---

## 📸 Working Hardware & Logic Analyzer Captures

### Logic Analyzer (`Saleae Logic 2`)
| Power-On Glitch (Before Fix) | Room Lamp Toggle | Clean Finger Trigger (`~80 kΩ`) |
| :---: | :---: | :---: |
| ![Power-on glitch](./img/proj17_saleae_poweron_glitch.png) | ![Lamp toggle](./img/proj17_saleae_lamp_toggle.png) | ![Finger clean](./img/proj17_saleae_finger_clean.png) |

### Breadboard (`MB-102`)
| Top Overview | Side View (Left) | Side View (Right) | `5161AS` Display Front |
| :---: | :---: | :---: | :---: |
| ![Top view](./img/proj17_board_top.jpg) | ![Left side](./img/proj17_board_side_left.jpg) | ![Right side](./img/proj17_board_side_right.jpg) | ![Display front](./img/proj17_5161as_front.jpg) |

---

## 🛠️ Troubleshooting Log

1. **Single `733.25 µs` pulse only at power-on:** the outer leg of the `500 kΩ` pot was left floating, so the `100 nF` capacitor charged once through `GL5528` and never discharged. Grounding the outer leg resolved it immediately.
2. **Triggered on lamp-off but not finger shadow:** tying both outer legs to `GND` shrunk the usable resistance range and left the threshold too high against ambient spill light. Moving to a single grounded outer leg at `~80 kΩ` yielded crisp `541.67 ms` pulses from a finger.
3. **All 3× `CD4026BE` units outputting `0 V` / `0.6 V` / drifting `2–4 V`:** after ruling out the front-end (`Saleae` clean), display/resistors (full `8` on `+5 V`), wiring (`16/3 = +5 V`, `8/2/15 = 0 V`), and breadboard rows (re-tested on a clean section), all three ICs still failed to output state `0` (`5,5,5,5,5,5,0`). Unloaded CMOS outputs stuck at `0.6 V` (single `p-n` junction drop) match known defective/remarked `TI CD4026BE` marketplace lots.

---

## ✅ Key Takeaways
- Divide-and-conquer bench isolation (`Saleae` on input stage → `+5 V` manual sweep on display → bare-chip test on clean breadboard rows) quickly separates wiring errors from dead/counterfeit silicon.
- Known-bad parts are logged and written off rather than letting a single marketplace lot stall the entire roadmap.
