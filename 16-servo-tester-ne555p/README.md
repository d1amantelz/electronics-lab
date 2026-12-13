# ⚡ Project 16: Hardware Servo Tester (NE555P + 1N4148 Diode Steering)

> A microcontroller-free RC servo calibrator built on an `NE555P` astable. In the vanilla astable the capacitor charges through `R_A + R_B` and discharges only through `R_B`, so duty cycle can never drop below `50 %` — the opposite of what an analog servo needs. Two antiparallel `1N4148` diodes around pin `7` (`DISCH`) split the charge and discharge paths, letting a `10 kΩ` `3296W` multi-turn pot set the pulse width while a `151 kΩ` leg holds the period. Calibrated against `Saleae Logic 2`: `0.688–2.075 ms` pulse width, `20.67–22.13 ms` period, `45.2–48.4 Hz`, duty `3.33–9.38 %`. Servo held its position on output; smooth pot tracking was not achieved on this `SG90` sample and is left as a follow-up.

---

## 📋 Components Bill of Materials

| Component | Qty | Value / Specs | Purpose |
| :--- | :---: | :--- | :--- |
| `Timer IC` | 1 | `NE555P` (DIP-8) | Astable PWM generator |
| `Potentiometer` | 1 | `10 kΩ` multi-turn (`3296W`, `X 103`) | Sets the high-time `t_high` |
| `Charge Resistor` | 1 | `4.7 kΩ` (hand-picked, down from `10 kΩ`) | Limits pin `7` (`DISCH`) current and sets `t_high(min)` |
| `Discharge Resistor` | 1 | `151 kΩ` (hand-picked, down from `200 kΩ`) | Sets the discharge pause `t_low ≈ 20 ms` |
| `Steering Diode` | 1 | `1N4148` (`D1`, cathode to `C`) | Charge path only; blocks the discharge leg |
| `Steering Diode` | 1 | `1N4148` (`D2`, anode to `C`) | Discharge path only; blocks the charge leg |
| `Timing Capacitor` | 1 | `100 nF` (`104`) ‖ `47 nF` (`473`) = `147 nF` | Sets both intervals |
| `CTRL Decoupling` | 1 | `10 nF` (`103`) | Filters the internal `1/3 V_CC` / `2/3 V_CC` divider (pin `5`) |
| `Bulk Capacitor` | 1 | `100–470 µF` electrolytic | Absorbs the `SG90` current spikes on the `+5 V` rail |
| `Servo` | 1 | `SG90` (analog) | Target load, position-hold check |
| `Power / Test` | — | `MB-102` (`+5 V`), `DT9205A`, `Saleae Logic 2` | Rail, voltage and timing verification |

---

## 🔌 Power Node & NE555P Wiring

The board runs from the `MB-102` `+5 V` rail, metered directly on the `NE555P` pins at exactly `+5.0 V`.

- Pin `4` (`/RESET`) is tied hard to `+5 V` — an active-low reset left floating or grounded kills generation completely (that was the first bug here).
- Pin `5` (`CTRL`) is bypassed to `GND` with `10 nF` (`103`) so the internal comparator thresholds do not pick up switching noise.
- A bulk electrolytic (`100–470 µF`) sits on the rail, because the `SG90` draws stall current in bursts and would otherwise sag the timing reference mid-pulse.

---

## ⚡ Circuit Architecture & Signal Flow

```mermaid
flowchart LR
    VCC["+5 V (MB-102)"] --> R_PROT["4.7 kΩ (DISCH protection)"]
    R_PROT --> NODE7["Pin 7 node (DISCH)"]
    NODE7 --> POT["10 kΩ pot (3296W)"]
    POT --> D1["D1: 1N4148 (cathode to C)"]
    D1 --> NODEC["Node C (THRES 6 + TRIG 2)"]
    NODEC --> CAP["100 nF ‖ 47 nF (147 nF) to GND"]
    NODEC --> D2["D2: 1N4148 (anode to C)"]
    D2 --> R_DIS["151 kΩ"]
    R_DIS --> NODE7
    NODE7 --> NE555["NE555P"]
    NE555 -->|"OUT (pin 3)"| SIG["SIG: SG90 + Saleae Logic 2"]
```

---

## 🔬 Core Physics & Engineering Principles

### 1. The Textbook Astable Cannot Produce a Servo Pulse
Charging goes through `R_A + R_B`, discharging only through `R_B`:

$$
t_{high} = 0.693\,(R_A + R_B)\,C, \qquad t_{low} = 0.693\,R_B\,C, \qquad D = \frac{R_A + R_B}{R_A + 2R_B} > 50\%
$$

An `SG90` wants the exact opposite — a narrow pulse with a long pause:

$$
T \approx 20\,\text{ms}\;(f \approx 50\,\text{Hz}), \qquad t_{high} \in [1.0;\; 2.0]\,\text{ms} \;\Rightarrow\; D \approx 3.5–10\%
$$

### 2. Diode Steering Makes the Two Paths Independent
`D1` and `D2` are antiparallel around the pin `7` node, so each phase is forced through a different resistor:

- **Charge phase:** pin `7` is open. Current runs `+5 V → 4.7 kΩ → pot → D1 → C`. `D2` is reverse-biased and the `151 kΩ` leg is out of circuit. So `t_high` follows `C · (R_charge)`, tunable by the pot.
- **Discharge phase:** at `2/3 V_CC` pin `7` snaps to `GND`. `C` dumps through `D2` and `151 kΩ` into pin `7`. `D1` is reverse-biased, and the `4.7 kΩ` resistor limits the current from `+5 V` into the open pin `7` switch. So `t_low ≈ R_discharge · C`, fixed.

Because the discharge leg never touches the pot, the period stays put while the pulse width is swept — which is the whole point of a servo tester.

### 3. The Diode Drop Is Not a Detail
There is `~0.65 V` of `1N4148` drop in each leg, plus `±10–20 %` tolerance on ceramic capacitors. Both stretch the real `RC` constants well past the ideal `0.693 · R · C`, and the effect is asymmetric between the two legs. That is why the final resistor values (`4.7 kΩ` / `151 kΩ`) were picked against the `Saleae` waveform rather than from the formula.

### 4. Two Pins in One Hole Is a Flaky Capacitor Node
The node `C` (pins `2` and `6`, plus both diode leads and both capacitor leads) is the densest point on the board. Sharing a single `MB-102` hole between the `D1` cathode and the `D2` anode produced a contact that went open when the diode was touched — the servo twitched in response to a finger, not to the pot.

---

## 🔢 Verification Table (Bench-Measured on `Saleae Logic 2`, `+5.0 V`)

Probe on `OUT` (pin `3`). The first build used the calculated `10 kΩ` / `200 kΩ` pair and landed `~30 %` off target in both directions.

| Stage | `R_charge` / `R_discharge` | `t_high(min)` | `t_high(max)` | `t_low` | Period `T` | Frequency `f` | Duty `D` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Spec / calculated** | `10 kΩ` + pot `10 kΩ` / `200 kΩ` | `1.02 ms` | `2.04 ms` | `20.37 ms` | `21.4–22.4 ms` | `44.6–46.7 Hz` | `4.8–9.1 %` |
| **Before calibration** | `10 kΩ` + pot `10 kΩ` / `200 kΩ` | `1.401 ms` | `2.060 ms` | `26.40 ms` | `27.83–28.46 ms` | `35.1–35.9 Hz` | `5.03 %` |
| **After calibration** | `4.7 kΩ` + pot `10 kΩ` / `151 kΩ` | **`0.688 ms`** | **`2.075 ms`** | **`19.94–20.05 ms`** | **`20.67–22.13 ms`** | **`45.2–48.4 Hz`** | **`3.33–9.38 %`** |

| Node | Measured | Note |
| :--- | :---: | :--- |
| Rail at `NE555P` pins `1` / `8` | `5.00 V` | Clean `MB-102` output |
| `OUT` (pin `3`) with `SG90` connected | `1.18 ms` high / `19.94 ms` low / `21.13 ms` period | Timing unchanged under servo load |
| `SG90` shaft | Holds position, resists manual rotation | Drive confirmed |
| `SG90` tracking the pot | **Not achieved** | See Troubleshooting #5 |

---

## 📸 Working Hardware Photos

### Assembled Generator on `MB-102`
*`NE555P` in the center, `3296W` multi-turn pot top-left, the two `1N4148` steering diodes and the `147 nF` timing bank to the right, red `SIG` lead leaving toward the servo and the analyzer:*

![Project 16 Board](./img/proj16_servo_tester_board.jpg)

### Timing Network Close-Up
*Macro of the steering pair: `D1` / `D2` around the pin `7` node, the `151 kΩ` discharge leg, and the `10 nF` `CTRL` bypass sitting next to the `100 nF ‖ 47 nF` timing bank:*

![Project 16 Timing Network](./img/proj16_servo_tester_measurement.jpg)

---

## 🛠️ Troubleshooting Log

1. **`/RESET` (pin `4`) tied to `GND`.** First power-up produced nothing at all: `OUT` and the timing capacitor both parked at `0 V`. The active-low reset was sitting on ground through a jumper, holding the internal flip-flop in permanent reset. Moving pin `4` to `+5 V` started the PWM instantly.
2. **Both diodes in series, discharge bypassing pin `7`.** On the first layout the `200 kΩ` discharge leg went to pin `1` (`GND`) instead of pin `7` (`DISCH`), and both `1N4148` ended up in series in the charge branch. That made `t_high` and `t_low` inseparable. Re-routing both legs onto the pin `7` fork with the diodes antiparallel restored independent control.
3. **Theory vs bench off by `~30 %`.** Real intervals came out at `26.4 ms` instead of `20.4 ms`, and the minimum pulse at `1.40 ms` instead of `1.02 ms` — the `1N4148` forward drop plus ceramic tolerance stretching both `RC` legs. Swapping `10 kΩ → 4.7 kΩ` on charge and `200 kΩ → 151 kΩ` on discharge brought the output onto the `SG90` standard: `0.69–2.07 ms`, `45–48 Hz`.
4. **Two leads in one breadboard hole.** The `D1` cathode and `D2` anode shared a single `MB-102` hole at node `C`, which produced an intermittent contact — the servo jittered when a finger pressed the diode, then settled. Separating the leads into their own holes within the same `5`-pin column removed the chatter.
5. **Servo holds but does not follow the pot (open).** With the `SG90` on `OUT`, the waveform stays clean and the shaft actively holds torque, but smooth tracking of the multi-turn pot was never observed on this drive sample. A parallel `Arduino Uno` firmware cross-check was also blocked by `avrdude: not in sync: resp=0x00`, so the servo itself is unverified rather than the generator. Next iteration: retest with another `SG90`, add a pull-up on the `NE555P` output, or recover the `Uno` bootloader over `FT232RL`.

---

## 👤 Author
* **GitHub:** [@d1amantelz](https://github.com/d1amantelz)
* **Part of:** [Electronics Lab](../README.md)
