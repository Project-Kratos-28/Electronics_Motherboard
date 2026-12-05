# Kratos Motherboard: Change Log

This is the carrier board for the **STM32H753ZI Nucleo-144** (MB1364) on the Kratos Mars rover (IRC / URC / ARCh). It breaks out the Nucleo pins for motor drivers, the arm, encoders, limit switches, WS2812 LEDs, the stepper driver and I2C peripherals.

This document records every change made to the schematic, the PCB and the CubeMX project.

| Revision | Date | Summary |
|---|---|---|
| 1 | 2026-11-27 | Bug fixes: GND, pin clashes with Ethernet/USB/microROS, level shifter, limit switches, I2C address clash, 6th arm channel. |
| 2 | 2026-11-28 | JST XH signal connectors, re-spaced connector row, TMC2209 logic supply on J3, silkscreen pin labels, re-route with Freerouting. |
| 2 (restored) | 2026-12-02 | You restored an earlier revision-2 board and added track edits. It was re-checked: same parts, positions and labels as revision 2, fully routed. Faults found on the first fabricated board are documented in section 2a. |

> **Backups:**
> - Originals before revision 1: `_review/backup_before_edits_2026-11-27/`
> - State before revision 2: `_review/backup_before_jst/`

---

## 1. Design decisions

| Topic | Decision |
|---|---|
| microROS link | ST-LINK virtual COM port, which is **USART3 on PD8 (TX) / PD9 (RX)**. PD8/PD9 are reserved for it, so nothing else may use them. |
| Power | The Nucleo is powered from the ST-LINK USB, which supplies 500 mA max. All external loads are powered from the carrier's own 5V rail. |
| Not used | Ethernet, USB OTG, HRTIM, UART4/5/7/8. |
| Pin choice | Every pin was checked against ST's UM2407 solder-bridge table. **No solder bridge has to be removed or added**, with one caveat on PA2 (section 2b). |
| Signal connectors | **JST XH, 2.50 mm pitch, vertical** for every PWM/DIR and encoder connector. Power input (5V IN) stays a screw terminal. |

### Why JST XH

- **Same crimp kit:** the absolute-encoder and IMU connectors already use XH, so one crimp tool and one housing family covers the whole board.
- **Easy to wire and find:** XH is easy to hand-crimp (22–28 AWG), cheap, and sold everywhere.
- **Why not D-sub:** D-sub needs solder-cup cables and much more board edge.
- **Vibration:** XH holds by friction, not a positive latch. On the rover, add a dab of hot glue or a cable tie for strain relief.
- **Grouped alternative (not chosen yet):** Molex Micro-Fit 3.0 dual-row, with one locking connector per group, would also work if you want positive latching. The board currently has XH.

---

## 2. Bugs fixed (revision 1)

| # | Bug | Fix |
|---|---|---|
| 1 | The Nucleo GND / AGND pins (CN7–CN12) were not connected to anything. | A global `GND` label is now on every GND pin. |
| 2 | The drive PWM was on **PA1**, which is the Ethernet RMII REF_CLK (driven by the PHY through SB57). | Moved to **PA3** (TIM5_CH4). |
| 3 | A drive DIR was on **PG7**, the USB over-current output (SB76). | Moved to **PG10**. |
| 4 | The arm DIRs were on **PD8/PD9/PD10**. PD8/PD9 are the ST-LINK VCP (microROS) and PD10 is the USB power enable. | Moved to **PD3/PD4/PD5**. |
| 5 | Encoder 3 CH2 was on **PA7**, which is Ethernet CRS_DV (SB31). | Moved to **PB5** (TIM3_CH2). |
| 6 | The WS2812 strip and ring were driven straight from 3.3 V GPIOs. WS2812 needs at least 0.7×VDD, about 3.5 V. | Added a **74AHCT125** level shifter (U5) powered from 5V, with a 100 nF decoupling cap (C1). |
| 7 | The WS2812 data pins could not do the 800 kHz timing reliably. | Moved to SPI MOSI pins: **PE14** (SPI4_MOSI) for the strip and **PB2** (SPI3_MOSI) for the ring. |
| 8 | The limit switches pulled their inputs up to 5V, which is unsafe on 3.3 V inputs and fights the pull-up. | The switches now close to **GND**, with internal pull-ups on PF1–PF4. |
| 9 | The PCA9685 all-call address (0x70) clashed with the TCA9548A mux at 0x70. | The mux A0 pin is tied to 3V3, which moves the mux to **0x71**. |
| 10 | The stepper connector J3 had no ground reference. | Added GND. Revision 2 adds 3V3 as well (section 4). |
| 11 | The motor DIR net names contained hidden soft-hyphen characters (`\xad`), so they did not match between sheets. | The characters are removed. |
| 12 | The UART4/5/7/8 sheet and connectors were not needed. | The `UART_connections` sheet and connectors J34, J35, J36 and J42 are removed. |
| 13 | The arm connector J8 pins 3 and 4 had no-connect flags. | Added a new arm channel: **PWM PB15** (TIM12_CH2) and **DIR PD6**. |
| 14 | The project used global or absolute library paths, so it did not open on other PCs. | Added project-local `sym-lib-table` and `fp-lib-table` that use `${KIPRJMOD}`. |
| 15 | No connector had pin names on the silkscreen. | Revision 2: every connector is labelled (section 5). |

---

## 2a. Faults on the first fabricated board (and your bodge wires)

The first board you had made was built from the files in `_review/backup_before_edits_2026-11-27/`. Checking that layout against ST's Nucleo manual (UM2407) shows these faults. All of them are fixed in the current design.

| What failed | Cause on the old board | Your fix on the old board | Current design |
|---|---|---|---|
| **AB encoder 3 (J27) did not count** | J27 pin 1 (channel B, `T3_CH2`) was routed to Nucleo CN12-15 = **PA7**, not PB5. PA7 is the Ethernet chip's CRS_DV line (SB31), and the firmware expects TIM3_CH2 on PB5 anyway, so channel B never reached the timer. Channel A (PA6) was fine. | Bodge wire from J27 pin 1 to PB5 (and SB31 removed). | J27 pin 1 → CN12-29 = **PB5** |
| **A drive PWM did not work** (most likely) | J38 pin 3 (`motor_pwm_pa1`) went to **PA1**, which is the Ethernet chip's 50 MHz reference clock (SB57). | Bodge wire / SB57 removed. | J38 pin 3 → CN12-37 = **PA3** |
| **Arm channel 6 had no signals** | J8 pins 3 and 4 were not connected to anything; there was no track. Any use of them needs a bodge. | Bodge wire. | J8 pin 3 → **PB15** (PWM), pin 4 → **PD6** (DIR) |
| microROS could drop out when the arm moved | Arm DIR pins were on **PD8 / PD9**, which are the ST-LINK serial lines microROS uses, and **PD10** (USB power enable). | — | Arm DIRs on **PD3 / PD4 / PD5** |
| A drive DIR | **PG7** is the USB over-current output (SB76). | — | **PG10** |
| AB encoder 1 | Checked: PE9 (CN12-52) and PE11 (CN12-56) are correct and the tracks are continuous. No fault on the board. | — | unchanged |

If one of your bodge wires went somewhere other than listed here, note the two points it joins; the net can then be traced the same way.

## 2b. Nucleo solder bridges: what the current design needs

**Nothing has to be removed or added.** Every pin the board uses was checked against UM2407 Table 14 (solder bridges) and the Ethernet, USB, ST-LINK, LED and button wiring.

| Nucleo pin(s) | Shared with on the Nucleo (default) | Effect on this board |
|---|---|---|
| **PA2** (drive PWM, J39 pin 1) | Ethernet MDIO (SB72 ON). ST says to open SB72 before using PA2 on the morpho header. | Works without changes: the Ethernet chip only drives MDIO when the MCU clocks MDC (PC1), and this firmware never does. To be safe, leave Ethernet disabled and set **PC1 as output low** in CubeMX. This is the only shared pin left; it can be moved if you want zero shared pins. |
| PB3 (AB_ENC_2 channel B) | ST-LINK SWO input. | Fine: both ends are inputs. Don't enable SWO trace in the debugger. |
| PE2, PE6, PE9, PA0, PA5, PB2, PF4, PF6, PG6, PC8, PC9 | Also wired to Arduino/Zio header pins (SAI, QSPI, timer, ADC labels). The Nucleo has no QSPI flash or SAI codec fitted. | Fine, as long as no shield is plugged into the Zio headers. |
| PC8 / PC9 (arm PWM) | SB14 / SB15 connect them to the morpho header. | ON by default; just check they are fitted. |
| PD8 / PD9 | ST-LINK virtual COM port | Reserved for microROS (USART3). Nothing else uses them. |

Pins deliberately **not** used: PA1, PA7, PC1, PC4, PC5, PG11, PG13, PB13 (Ethernet); PA9–PA12, PD10, PG7 (USB); PB0, PE1, PB14 (user LEDs); PC13 (user button); PC14/PC15, PH0/PH1 (clocks); PA13/PA14 (SWD).

## 2c. Timer allocation (configure CubeMX this way)

The pins share timers. If a PWM output is put on the wrong timer it takes over an encoder timer and that encoder stops counting.

| Function | Pins | Timer | Don't use |
|---|---|---|---|
| AB_ENC_1 | PE9 / PE11 | TIM1 CH1/CH2, encoder mode | |
| AB_ENC_2 | PA5 / PB3 | TIM2 CH1/CH2, encoder mode | |
| AB_ENC_3 | PA6 / **PB5** | TIM3 CH1/CH2, encoder mode | CubeMX defaults TIM3_CH2 to **PA7**: move it to PB5 |
| AB_ENC_4 | PD12 / PD13 | TIM4 CH1/CH2, encoder mode | |
| Arm PWM | PC6 / PC7 / PC8 / PC9 | **TIM8** CH1–CH4 | TIM3 (kills AB_ENC_3) |
| Arm PWM | PE5 | TIM15 CH1 | |
| Arm PWM | PB15 | TIM12 CH2 | |
| Drive PWM | PA0 / PA2 / PA3 | **TIM5** CH1 / CH3 / CH4 | TIM2 (kills AB_ENC_2) |
| Drive PWM | PE6 | TIM15 CH2 | |
| Drive PWM | PF6 / PF7 | TIM16 CH1 / TIM17 CH1 | |
| Drive PWM | PF8 / PF9 | TIM13 CH1 / TIM14 CH1 | |

---

## 3. Requirements check

This checks the board against the original requirements document.

| Requirement | On the board | Status |
|---|---|---|
| 8 wheel PWM + 8 wheel DIR (4 drive + 4 steering) | DRIVE_CONN_1–4, 2 motors each. PWM on PA0, PA2, PA3, PE6, PF6–PF9; DIR on PG2–PG6, PG8–PG10. | Met |
| 5 arm DC motors (PWM + DIR) | ARM_CONN_1–3, 2 motors each = **6 channels** (one spare / linear actuator). PWM on PC6–PC9 (TIM8), PE5 (TIM15), PB15 (TIM12). | Met (+1) |
| 4 AB encoders | AB_ENC_1–4 on TIM1 (PE9/PE11), TIM2 (PA5/PB3), TIM3 (PA6/PB5), TIM4 (PD12/PD13), 3V3 supply. | Met |
| AS5600 absolute encoders + IMUs over I2C | TCA9548A mux (0x71), 8 channels: ABS_ENC_1–6 + IMU_1–2. All 8 connectors share the same pinout (SDA, SCL, 3V3, GND), so you can use any channel for any sensor. | Met |
| PWM servos on the arm | PCA9685 module (U4) on the board, channels 0–6 routed to SERVO_1–7 (JST 3-pin: 5V, GND, SIG). 9 PCA channels spare. | Met |
| Enough PWM (is a 2nd PCA9685 needed?) | 14 motor PWMs on MCU timers (TIM5, TIM8, TIM12–17) + 7 servos on the PCA9685 (16 channels). | **No 2nd PCA9685 needed** |
| TMC2209 (STEP, DIR, EN, VCC, GND) | STEPPER (J3), 5-pin: STEP PE2, EN PE4, DIR PD2, GND, **3V3 (VIO)**. | Met (VIO added in rev 2) |
| WS2812 LED ring and LED strip | LED_RING / LED_STRIP, 3-pin (5V, GND, DIN), driven at 5 V through the 74AHCT125. | Met |
| 3–4 arm limit switches | LIMIT_SW_1–4 on PF1–PF4, active-low. | Met |
| OLED display (4-pin header) | J37 "OLED / I2C": SDA, SCL, 5V, GND on the main I2C bus (PB6/PB7). | Met |
| Power input (2-pin screw) | 5V IN (J29). | Met |
| Serial (bus) servo on UART | Not on the board: all UARTs were removed in rev 1 at your request. | **Open:** add one UART connector if the gripper uses a bus servo |
| Status LEDs | Not on the board. | **Open:** can be added on free GPIOs if wanted |

### Notes

- **Servo power:** servo current flows through the board's 5V rail and the 5V IN terminal. With 7 servos stalling together, that can be several amps. A separate thick servo supply is safer than sharing the logic 5V.
- **AB encoder supply:** many motor encoders want 5 V. AB_ENC_1–4 supply 3V3, so check your encoders' datasheet.

---

## 4. Revision 2 changes (2026-11-28)

### Connectors

| Connector | Before | After |
|---|---|---|
| ARM_CONN_1–3 (J6–J8), DRIVE_CONN_1–4 (J38–J41) | 5-pin 2.54 mm screw terminal | `Connector_JST:JST_XH_B5B-XH-A_1x05_P2.50mm_Vertical` |
| AB_ENC_1–4 (J25–J28) | 4-pin 2.54 mm screw terminal | `Connector_JST:JST_XH_B4B-XH-A_1x04_P2.50mm_Vertical` |
| STEPPER (J3) | 4-pin screw terminal (STEP, EN, DIR, GND) | JST XH 5-pin: **1 STEP, 2 EN, 3 DIR, 4 GND, 5 3V3** |

The pin order on every connector is unchanged, so existing harnesses only need new housings.

### Layout

- **Bottom row:** XH housings are about 2.4 mm wider than the screw terminals, so the row is re-packed with 0.2 mm between courtyards. DRIVE_CONN_1 and DRIVE_CONN_2 moved down into the row (previously staggered in the corner).
- **J37 (OLED):** turned vertical at the bottom-right edge, beside DRIVE_CONN_2.
- **J3 (STEPPER):** now horizontal, between 5V IN and the Nucleo.
- **C1:** turned vertical next to U5, to make room for the LED_RING label.
- **KRATOS logo:** moved 5.6 mm right to clear J3.

### Routing

- **Signal nets:** every net touching a moved connector was ripped up and re-routed with **Freerouting 1.9.0**.
- **Pours:** the GND / 5V / 3V3 pour gaps that Freerouting leaves (it treats pours as planes) were closed with a custom router script.
- The Freerouting jar and the router scripts are no longer in the folder.
- **Duplicate via:** one doubled 3V3 via from the import was merged.

### Silkscreen

Every connector is labelled. The labels were placed by a script that kept them clear of pads, other parts, other labels and the board edge. They are grouped as `conn_labels_F` and `conn_labels_B`, so they can be moved or deleted as a group in KiCad.

**Bottom silkscreen: complete reference for all connectors.**
- Each connector has its name (e.g. `ARM_CONN_1`).
- Each pin has a label next to it:
  - Motors: `PWM PC6`, `DIR PD7`, `GND`.
  - AB encoders: `A PE9`, `B PE11`, `3V3`, `GND`.
  - Abs encoders / IMUs: `SDA0`, `SCL0`, `3V3`, `GND` (number = mux channel).
  - Servos: `SIG CH0`, `GND`, `5V` (CH = PCA9685 channel).
  - Limit switches: `SW PF1`, `GND`.
  - Stepper: `STEP PE2`, `EN PE4`, `DIR PD2`, `GND`, `3V3`.

**Top silkscreen: name + pin labels where they fit cleanly.**
- **Full labels:** the bottom connector row, the servo column, 5V IN, LED_RING, LED_STRIP, LIMIT_SW_4, ABS_ENC_3 and the OLED header.
- **Names only:** in the tightly packed top row (ABS_ENC, IMU, LIMIT_SW_1–3) and STEPPER, there is no room for pin text. Look on the underside for those pins.
- **No name on top:** SERVO_6 has its pins labelled but its name is only on the bottom.

**Cleanup.**
- Old reference/value texts of the connectors (`J6`, `arm_conn_set_1`, …) are **hidden**, not deleted. Turn them back on in KiCad if you want them. References stay on the Fab layer for assembly.
- The PCA9685 and mux part-number texts are hidden. The references U3 and U4 stay.

### Schematic

| File | Change |
|---|---|
| `motherboard - kratos.kicad_sch` | J3 is `Conn_01x05_Pin` with pin 5 on 3V3; XH footprint. |
| `drive_sheet.kicad_sch`, `arm_sheet.kicad_sch`, `AB_encoder_sheet.kicad_sch` | Footprint fields changed to JST XH. |

### CubeMX

No change: no MCU pins moved in this revision.

---

## 5. Final pin map

### Drive motors

| Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 |
|---|---|---|---|---|---|
| DRIVE_CONN_1 (J38) | PWM PA0 | DIR PG2 | PWM PA3 | DIR PG3 | GND |
| DRIVE_CONN_2 (J39) | PWM PA2 | DIR PG4 | PWM PE6 | DIR PG5 | GND |
| DRIVE_CONN_3 (J40) | PWM PF6 | DIR PG6 | PWM PF7 | DIR PG10 | GND |
| DRIVE_CONN_4 (J41) | PWM PF8 | DIR PG8 | PWM PF9 | DIR PG9 | GND |

### Arm

| Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 |
|---|---|---|---|---|---|
| ARM_CONN_1 (J6) | PWM PC6 | DIR PD7 | PWM PC7 | DIR PD3 | GND |
| ARM_CONN_2 (J7) | PWM PC8 | DIR PD4 | PWM PC9 | DIR PD5 | GND |
| ARM_CONN_3 (J8) | PWM PE5 | DIR PD11 | PWM PB15 | DIR PD6 | GND |

### AB encoders

| Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
|---|---|---|---|---|
| AB_ENC_1 (J25) | B PE11 | A PE9 | 3V3 | GND |
| AB_ENC_2 (J26) | B PB3 | A PA5 | 3V3 | GND |
| AB_ENC_3 (J27) | B PB5 | A PA6 | 3V3 | GND |
| AB_ENC_4 (J28) | B PD13 | A PD12 | 3V3 | GND |

### Everything else

| Function | Pin | Peripheral |
|---|---|---|
| LED strip data | **PE14** | SPI4_MOSI → U5 1A → `LED_STRIP_5V` |
| LED ring data | **PB2** | SPI3_MOSI → U5 2A → `LED_RING_5V` |
| Stepper STEP / EN / DIR | **PE2 / PE4 / PD2** | GPIO out |
| Limit switches 1–4 | **PF1–PF4** | GPIO in, pull-up, active-low |
| I2C (mux, PCA9685, OLED) | **PB7 SDA / PB6 SCL** | I2C1 |
| microROS | **PD8 TX / PD9 RX** | USART3 (ST-LINK VCP) |

### Pin changes in revision 1

| Function | Old pin | New pin |
|---|---|---|
| Drive PWM | PA1 | **PA3** (TIM5_CH4) |
| Drive DIR | PG7 | **PG10** |
| Arm DIR 1–3 | PD8 / PD9 / PD10 | **PD3 / PD4 / PD5** |
| Arm PWM 6 / DIR 6 (new) | — | **PB15** (TIM12_CH2) / **PD6** |
| Encoder 3 CH2 | PA7 | **PB5** (TIM3_CH2) |

### Full per-pin list

`CONNECTIONS.md` lists every pin of every connector, its net and the Nucleo pin it lands on, generated from the PCB.

### Firmware on the old (bodged) board

Set each peripheral to the pin your bodge wire lands on. For example, if J27 pin 1 is wired to PB5, use PB5 as TIM3_CH2. Leave the pin the old track still reaches (PA7, PA1) unconfigured, or cut the track, so nothing fights the signal.

---

## 6. Files changed (revision 1)

### Schematic

| File | Changes |
|---|---|
| `motherboard - kratos.kicad_sch` (root) | Renamed the MCU sheet pins and removed the UART sheet. Rebuilt the Arm sheet block with the new pins. J3 got a GND pin. Added U5 74AHCT125 and C1 100 nF. J1/J2 LED connectors moved and powered from 5V. |
| `MCU_sheet.kicad_sch` | All the pin moves in section 5. GND labels on all GND pins. UART labels replaced with no-connects. Soft hyphens removed. |
| `arm_sheet.kicad_sch` | J8 pin 3 is `arm_pwm_6` and pin 4 is `arm_dir_6`. |
| `limit_switches.kicad_sch` | The switch common is now GND instead of 5V. |
| `mux_and_more_sheet.kicad_sch` | U3 A0 tied to 3V3, giving address 0x71. |
| `UART_connections.kicad_sch` | No longer referenced. Safe to delete. |

### PCB

- **Netlist sync:** J34, J35, J36 and J42 removed.
- **New parts:** U5 (DIP-14) and C1 (5 mm disc).
- **Mounting holes:** named H1–H4 and marked board-only, so they are left out of the BOM.
- **Footprint links:** fixed for U5, C1 and J3.

### CubeMX: `motherboard_kratos.ioc`

> The `.ioc` in the repo is still the **original** one (before revision 1); the edited version was lost when the backup was restored. Re-apply these settings, together with section 2c, in CubeMX.

- **Removed:** HRTIM, UART4/5/7/8, and the pins they used.
- **Timers:** TIM5 CH1 PA0 / CH3 PA2 / CH4 PA3, TIM12 CH2 on PB15, TIM3 CH2 on PB5.
- **USART3:** PD8/PD9, asynchronous, on the virtual COM port.
- **GPIO:**
  - Outputs: drive and arm DIRs, and the stepper (`TMC_STEP`, `TMC_DIR`, `TMC_EN`).
  - Inputs: PF1–PF4 (`LIMIT_SW1`–`LIMIT_SW4`) with pull-ups.

### Libraries (project-local)

- **Symbols:** `kratos_local.kicad_sym` (74AHCT125), `kratos_stuff.kicad_sym`, `PCA.kicad_sym`, plus `sym-lib-table`.
- **Footprints:** `footprints/NUCLEO-H753ZI.pretty`, `footprints/815.pretty`, `footprints/kratos_stuff.pretty`.
- **Footprint table:** `fp-lib-table` points at the folders above through `${KIPRJMOD}`.

### `_review/` folder

Holds the backups, ERC/DRC reports and intermediate boards. It is not needed to build the board.

- `backup_before_edits_2026-11-27/`: the original files (the board that was fabricated).
- `backup_before_jst/`: state before revision 2.
- `pcb_rev2_final.kicad_pcb`: revision 2 as finished on 2026-11-28.
- `pcb_user_restored_1202.kicad_pcb`: copy of the board you restored on 2026-12-02.

The edit scripts that were in this folder have been deleted.

---

## 7. Verification status (restored board, 2026-12-02)

| Check | Result |
|---|---|
| ERC | **0 errors** (warnings only: off-grid stubs, net-name merges, a lib-symbol mismatch). |
| DRC: unconnected items | **0** |
| DRC: schematic parity | **0** mismatches |
| DRC: starved thermals | **4** (down from 7 after your track edits). Each pad still connects to its pour through one spoke. |
| DRC: dangling tracks | **2**: a second, unfinished `LED_STRIP_5V` track on F.Cu from J1 that stops about 2 mm short of U5 pin 3 (the net is already complete on B.Cu), and a 0.24 mm stub on the `SERVO_5` signal near U4. Both can be deleted, or the first finished, in KiCad. |
| DRC: warnings | Library-version footprint mismatches and 4 silk overlaps inside the logos. |
| Pin check | Every Nucleo pin used was checked against ST's UM2407 (section 2b). |

---

## 8. To do before ordering

1. **Clean up in KiCad:** delete or finish the 2 dangling tracks, and optionally fix the 4 starved thermals.
2. **Decide on the open requirements (section 3):**
   - a UART connector for a bus servo,
   - status LEDs,
   - XH vs Molex Micro-Fit for the signal connectors.
3. **Finish the CubeMX setup.** Open the `.ioc` and let CubeMX validate it, then:
   - Set **SPI4** (PE14) and **SPI3** (PB2) to *Transmit Only Master* for the WS2812 LEDs, with DMA on TX.
   - Add **DMA on USART3** RX/TX for microROS.
4. **Nucleo solder bridges:** nothing to change. On a new Nucleo just confirm **SB14/SB15** are fitted (default) for PC8/PC9. If you removed bridges on your current Nucleo, that is harmless for this board.
5. **Firmware:** follow the timer table in section 2c, keep Ethernet disabled and PC1 low (PA2 note in 2b).
6. **Optional:** delete `UART_connections.kicad_sch` and the `_review/` folder.
