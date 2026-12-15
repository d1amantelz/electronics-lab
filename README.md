# ⚡ Electronics Lab: Analog, Digital & Mixed-Signal Prototyping

> Hands-on experimental lab exploring discrete circuit design, timer ICs, digital logic gates, CMOS counters, sensors, and PCB development from fundamental physics to physical hardware devices.

---

## 🛠️ Lab Infrastructure & Equipment
* **Soldering Station:** `FNIRSI HS-01` Smart Digital Iron (65W GaN PD powered) with CNC cartridge tips (`BC2`, `ILS`, `KU`, `KR`)
* **Consumables:** Eutectic `63/37` (0.8 mm, 2.0% Rosin-Core) solder, `RMA-223` flux gel, brass tip cleaner
* **Workstation:** `S-160` Heat-resistant anti-static silicone mat, cast-iron third-hand tool
* **Test & Measurement:** Digital Multimeter, 9V DC power sources, MB102 regulated breadboard supply, solderless breadboards

---

## 🔬 Hardware Projects Gallery

| # | Project | Architecture / Highlights | Working Photos |
|---|---|---|:---:|
| `01` | [**Adjustable Strobe**](./01-adjustable-strobe-555) | NE555 astable multivibrator, negative feedback loop, frequency tuning via 500 kΩ potentiometer | [View](./01-adjustable-strobe-555#--working-hardware-photos) |
| `02` | [**Dual Pomodoro Timer**](./02-pomodoro-timer-555) | Push-pull totem-pole output on Pin 3 (Current Sinking vs Sourcing), anti-phase Dual-LEDs, 1000 µF macro-timing | [View](./02-pomodoro-timer-555#--working-hardware-photos) |
| `03` | [**Optical Theremin**](./03-optical-theremin-555) | Contactless audio frequency synth, GL5528 photoresistor modulation, DC-blocking AC speaker coupling | [View](./03-optical-theremin-555#--working-hardware-photos) |
| `04` | [**4-Bit Binary Counter**](./04-binary-counter-74hc393) | Mixed-signal interface (NE555 $\to$ 74HC393), 4 cascaded T-flip-flops, successive binary frequency division ($f/2 \dots f/16$), $0000_2 \dots 1111_2$ | [View](./04-binary-counter-74hc393#--working-hardware-photos) |
| `05` | [**Decade LED Chaser**](./05-running-lights-cd4017) | 5-stage synchronous Johnson counter with 10 decoded active-high outputs (`CD4017BE`), custom flat planar wire routing | [View](./05-running-lights-cd4017#--working-hardware-photos) |
| `06` | [**Two-Tone Police Siren**](./06-two-tone-siren-555) | Dual-NE555 Frequency Modulation (FM), Pin 5 Control Voltage comparator threshold shifting, LFO $\to$ VCO audio synthesis | [View](./06-two-tone-siren-555#--working-hardware-photos) |
| `07` | [**1-Bit RS-Latch Memory**](./07-rs-latch-74hc00) | Cross-coupled 2-input NAND gates (`74HC00`), active-LOW ground triggering, autonomous L7805CV regulator with decoupling caps | [View](./07-rs-latch-74hc00#--working-hardware-photos) |
| `08` | [**Synchronous D-Latch Memory**](./08-d-latch-74hc00) | 4-NAND Gated D-Latch (`SN74HC00N`), single-wire data input ($D$), clock-gated transparency ($\text{CLK} = 1$), zero-leakage storage mode ($\text{CLK} = 0$), autonomous L7805CV regulator | [View](./08-d-latch-74hc00#--working-hardware-photos) |
| `09` | [**Quiz Lockout Arbiter**](./09-brain-ring-lockout-74hc00) | Asynchronous 2-channel bus priority arbiter («Brain-Ring»), Active-LOW mutual interlock, dominant-zero gate lockout, resistive power-drop reset (`SN74HC00N` + `L7805CV`) | [View](./09-brain-ring-lockout-74hc00#--working-hardware-photos) |
| `10` | [**PWM Motor Driver & Power Switch**](./10-pwm-motor-driver-555) | 555-based PWM generator (1%–99% duty cycle), diode steering (1N4148), Low-Side BJT switch (2N3904), Flyback inductive protection, hybrid dual-rail Common Ground (9V + 3.7V Li-Ion) | [View](./10-pwm-motor-driver-555#--working-hardware-photos) |
| `11` | [**Switch Debouncer & Schmitt Trigger**](./11-debouncer-schmitt-74hc00) | Two-phase bounce testbed (`74HC393`), RC low-pass network (`10 kΩ + 1 µF`), discrete Schmitt trigger synthesized from `SN74HC00N` (`10 kΩ / 47 kΩ` positive feedback, ~1.06V hysteresis), clean `+1` counting | [View](./11-debouncer-schmitt-74hc00#--working-hardware-photos) |
| `12` | [**8-Bit Shift Register (SPI Bridge)**](./12-shift-register-74hc595) | Serial-to-parallel conversion (`74HC595`), dual-register latch isolation (`SH_CP` vs `ST_CP`), `SN74HC00N` debounced clock, `70 mA` package current budgeting (`470 Ω` × 8 LEDs), verified `10110010` & `10000000` patterns | [View](./12-shift-register-74hc595#--working-hardware-photos) |
| `13` | [**1-Bit Full Adder**](./13-full-adder-74hc) | Combinational arithmetic across three ICs (`74HC86` XOR + `74HC08` AND + `74HC32` OR), odd-parity sum via cascaded XOR, shared `A ⊕ B` carry node, `10 kΩ` pull-up bit selectors, all `8` input combinations verified on `MB-102` | [View](./13-full-adder-74hc#--working-hardware-photos) |
| `14` | [**4-Bit Controlled Adder–Subtractor**](./14-alu-adder-subtractor-74hc283) | Supervised 4-bit ALU core (`74HC283` ripple-carry adder + `74HC86` XOR invert stage), two's-complement subtraction (`A - B = A + B̄ + 1`), single `SUB` line driving both operand inversion and `C0`, inverted `C4` semantics as active-low borrow, 8 tactile inputs with `10 kΩ` pull-downs across two interlocked `MB-102` boards, 9 verification scenarios passed | [View](./14-alu-adder-subtractor-74hc283#--working-hardware-photos) |
| `15` | [**Light-Level Comparator with Hysteresis**](./15-comparator-hysteresis) | Analog threshold node (`LM358N`), Schmitt trigger via `100 kΩ` positive feedback into `+IN1`, `GL5528` sensor divider, `V_ref = 4.59 V` from a `10 kΩ` pot, `2N3904` low-side switch with `1N4148` flyback clamp, `HK19F 9 V` relay — measured window `V_TH ≈ 5.0 V` / `V_TL < 4.0 V` (`ΔV ≈ 1.0 V`), chatter-free switching | [View](./15-comparator-hysteresis#--working-hardware-photos) |
| `16` | [**Hardware Servo Tester**](./16-servo-tester-ne555p) | Diode-steered `NE555P` astable for analog `SG90` servos: antiparallel `1N4148` pair around pin `7` (`DISCH`) splits charge/discharge paths, `10 kΩ` `3296W` multi-turn pot sweeps the pulse width while a `151 kΩ` leg holds the period — calibrated on `Saleae Logic 2` to `0.688–2.075 ms` high, `20.67–22.13 ms` period, `45.2–48.4 Hz` (`D = 3.33–9.38 %`), servo holds torque under load | [View](./16-servo-tester-ne555p#--working-hardware-photos) |
| `17` | [**Optical Pulse Counter (`CD4026BE`)**](./17-optical-counter-cd4026b) | Contactless optical front-end (`GL5528` + `500 kΩ` trimmer at `~80 kΩ` + `100 nF` RC filter + `74HC14` Schmitt trigger) verified bounce-free on `Saleae Logic 2` (`0 ↔ 4.67 V`, `541.67 ms` finger trigger) and `5161AS` 7-segment display (`all 7` individual resistors lit full `8`); bare-chip testing across all `3× CD4026BE` (`TI 81A57FK E4`) proved a defective/remarked batch (`0 V` / `0.6 V` / drifting `2–4 V` unloaded outputs) | [View](./17-optical-counter-cd4026b#-working-hardware--logic-analyzer-captures) |

---

## 📚 Core Electrical Principles Mastered
1. **RC Time Constants:** $t = 0.693 \cdot R \cdot C$, charge and discharge curves, frequency calculations.
2. **Totem-Pole Output Stages:** Dual-switch push-pull drivers capable of sourcing and sinking up to 200 mA.
3. **Impedance Matching & Protection:** Pull-up/pull-down resistor logic to eliminate floating antenna pins; series current limiters.
4. **Capacitive Coupling (`AC Coupling`):** Blocking DC bias while conducting dynamic audio waveforms to prevent voice coil burn-in.
5. **Sensor Integration:** Interfacing analog photo-conductive cells (LDR) into oscillating timing loops.
6. **Asynchronous Ripple Counting:** Cascaded T-flip-flops, binary frequency division, and state overflow roll-over.
7. **One-Hot Decade Decoding:** Johnson counter architecture with mutually exclusive 1-of-10 output states.
8. **Planar Breadboard Routing:** Custom-bent solid-core jumpers for noise reduction, reliable mechanical contact, and clean signal layout.
9. **Analog Frequency Modulation (FM):** Dynamic manipulation of internal comparator reference thresholds via Pin 5 (Control Voltage) to modulate carrier frequencies in real time.
10. **Bistable Multivibrators & Static RAM:** Cross-coupling combinatorial logic gates (NAND) with feedback loops to synthesize sequential memory elements (RS-Latch), active-LOW ground assertion, and power rail decoupling.
11. **PWM Duty Cycle Diode Steering:** Separating capacitor charge and discharge paths via antiparallel switching diodes (`1N4148`) to independently control on/off pulse widths (1%–99% duty cycle) at constant frequency.
12. **Inductive Kickback & Flyback Protection:** Clamping inductive voltage spikes ($\mathcal{E} = -L \frac{di}{dt}$) generated during coil collapse using a fast recovery diode (`1N4148`) antiparallel across the motor armature, protecting the Low-Side BJT switch (`2N3904`) from reverse breakdown.
13. **Contact Bounce & Discrete Hysteresis:** Eliminating mechanical switch chatter (`5–20 ms`) by combining an RC integrator with positive resistive feedback across cascaded `NAND` inverters (`74HC00`), establishing distinct $V_{T+}$ and $V_{T-}$ thresholds to prevent threshold oscillation on slow edges.
14. **Serial-to-Parallel Conversion & Latch Isolation (`74HC595`):** Separating bit shifting (`DS` + rising-edge `SH_CP`) from parallel output latching (`ST_CP`) to update 8 outputs flicker-free over 3 control lines, while respecting CMOS `70 mA` total package current limits and active-LOW `/MR` & `/OE` biasing.
15. **Combinational Arithmetic & Multi-IC Gate Networks (`74HC86` + `74HC08` + `74HC32`):** Synthesizing a 1-bit full adder from cascaded odd-parity XOR stages (`Sum = A ⊕ B ⊕ Cin`) plus a shared-node carry branch (`Cout = A·B + Cin·(A ⊕ B)`), enforcing CMOS input discipline with `10 kΩ` pull-ups, and validating the design against an exhaustive 8-row truth table instead of a single happy-path test.
16. **Adder–Subtractor Datapath & Two's Complement (`74HC283` + `74HC86`):** Converting a fixed 4-bit ripple-carry adder into a bidirectional ALU block by gating operand `B` through a `SUB`-controlled XOR invert stage and feeding the same `SUB` line into `C0`, so one line simultaneously flips the bits and injects the `+1`; reinterpreting `C4` as an active-low borrow flag in subtraction mode, and stitching the rails of mechanically interlocked `MB-102` boards with per-package `0.1 µF` decoupling.
17. **Analog Hysteresis with an Op-Amp Comparator (`LM358N`):** Turning a single noisy threshold into a clean two-level Schmitt trigger by feeding `R_f = 100 kΩ` from `OUT1` back into `+IN1` (`V_TH` / `V_TL` spaced by `≈ V_OH · R_in / R_f`), wiring the sensor divider so the signal rises on darkening, tying off the spare channel as a unity buffer instead of leaving it floating, and respecting the `LM358N` limits — `V_OH ≈ V_CC - 1.5 V` and an input common-mode ceiling that silently disables the comparison above `V_CC - 1.5 V`.
18. **Sub-`50 %` Duty Cycles via Diode Steering (`NE555P` + `1N4148`):** Breaking the classic astable limitation (`D > 50 %` because charge runs through `R_A + R_B` while discharge uses only `R_B`) by placing two antiparallel diodes around the `DISCH` pin, so charge and discharge flow through separate resistors — independent `t_high` / `t_low` control, a `~0.65 V` diode drop and ceramic tolerance that must be absorbed by picking resistor values against a `Saleae Logic 2` trace rather than the ideal `0.693 · R · C` formula, and servo-standard timing (`1–2 ms` pulse at `~50 Hz`) generated with zero firmware.
19. **Block-by-Block Hardware Isolation & Counterfeit IC Diagnosis (`74HC14` + `CD4026BE`):** Conditioning an analog `GL5528` divider into a clean `0–5 V` rising edge with a `100 nF` RC filter and Schmitt trigger (`74HC14`), tying off all unused CMOS inputs to `GND`, placing individual current-limiting resistors on each 7-segment anode (`a..g`) for uniform brightness (`1` vs `8`), and proving a defective/remarked IC batch via a bare-chip bench test (`V(16–8) = +5 V`, `3 = +5 V`, `2/1/15 = 0 V`, unloaded outputs reading `0.6 V` diode drop or drifting `2–4 V`).

---

## 👤 Author
* **GitHub:** [@d1amantelz](https://github.com/d1amantelz)
* **Roadmap:** Discrete Analog $\longrightarrow$ Logic ICs (74HC/4000) $\longrightarrow$ Microcontrollers (STM32/ESP32) $\longrightarrow$ Custom KiCad PCBs.
