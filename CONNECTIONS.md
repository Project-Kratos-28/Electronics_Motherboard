# Kratos motherboard: full connection list

Generated from `motherboard - kratos.kicad_pcb` on 2026-12-02 (the board you restored). Pin 1 is the pin marked on the silkscreen.
"Nucleo CN12-13 = **PA6**" means Nucleo morpho connector CN12, pin 13, which is STM32 pin PA6.

> **AB enc 3 on the first (fabricated) board:** J27 pin 1 (T3_CH2) was routed to Nucleo CN12-15 = **PA7**, not PB5.
> On the NUCLEO-H753ZI, PA7 is the Ethernet PHY's RMII CRS_DV output (solder bridge SB31 closed by default), so the PHY drives the line and the encoder's B signal never gets through.
> Fixed in rev 1/2: T3_CH2 now goes to CN12-29 = **PB5**. On an old board, either bodge J27 pin 1 to PB5 (cut the PA7 track), or open SB31 on the Nucleo and use PA7 as TIM3_CH2.

> **PWM on the first (fabricated) board:** J38 pin 3 (`motor_pwm_pa1`) went to Nucleo CN11-30 = **PA1**, which is the Ethernet PHY's 50 MHz RMII reference clock (SB57 closed by default), so that PWM can't work. It now goes to **PA3** (CN12-37). Also, J8 pins 3 and 4 (arm channel 6) were not connected to anything; they are now PB15 (PWM) and PD6 (DIR).

## Timer budget (read this before configuring CubeMX)

The pins share timers, so the PWM outputs must use the timers below or they will take over an encoder timer.

| Function | Pins | Timer to use | Do NOT use |
|---|---|---|---|
| AB enc 1 | PE9 / PE11 | TIM1 CH1/CH2 (encoder mode) | |
| AB enc 2 | PA5 / PB3 | TIM2 CH1/CH2 (encoder mode) | |
| AB enc 3 | PA6 / PB5 | TIM3 CH1/CH2 (encoder mode) | CubeMX's default TIM3_CH2 pin is **PA7**, which is not wired; move it to **PB5** |
| AB enc 4 | PD12 / PD13 | TIM4 CH1/CH2 (encoder mode) | |
| Arm PWM PC6/PC7/PC8/PC9 | | **TIM8** CH1–CH4 | TIM3 (would kill AB enc 3) |
| Arm PWM PE5 | | TIM15 CH1 | |
| Arm PWM PB15 | | TIM12 CH2 | |
| Drive PWM PA0/PA2/PA3 | | **TIM5** CH1/CH3/CH4 | TIM2 (would kill AB enc 2) |
| Drive PWM PE6 | | TIM15 CH2 | |
| Drive PWM PF6/PF7 | | TIM16 CH1 / TIM17 CH1 | |
| Drive PWM PF8/PF9 | | TIM13 CH1 / TIM14 CH1 | |


### J1 — led_strip_conn

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `LED_STRIP_5V` | U5 pin 3 (1Y) |

### J2 — led_ring_conn

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `LED_RING_5V` | U5 pin 6 (2Y) |

### J3 — stepper_motor_conn

| Pin | Net | Goes to |
|---|---|---|
| 1 | `TMC_STEP` | Nucleo CN11-46 = **PE2** |
| 2 | `TMC_EN` | Nucleo CN11-48 = **PE4** |
| 3 | `TMC_DIR` | Nucleo CN11-4 = **PD2** |
| 4 | `GND` | GND |
| 5 | `3V3` | 3V3 |

### J4 — limit_switch_1

| Pin | Net | Goes to |
|---|---|---|
| 1 | `switch_1` | Nucleo CN11-51 = **PF1** |
| 2 | `GND` | GND |

### J5 — limit_switch_2

| Pin | Net | Goes to |
|---|---|---|
| 1 | `switch_2` | Nucleo CN11-52 = **PF2** |
| 2 | `GND` | GND |

### J6 — arm_conn_set_1

| Pin | Net | Goes to |
|---|---|---|
| 1 | `arm_pwm_pc6` | Nucleo CN12-4 = **PC6** |
| 2 | `arm_dir_pd7` | Nucleo CN11-45 = **PD7** |
| 3 | `arm_pwm_pc7` | Nucleo CN12-19 = **PC7** |
| 4 | `arm_dir_pd3` | Nucleo CN11-40 = **PD3** |
| 5 | `GND` | GND |

### J7 — arm_conn_set_2

| Pin | Net | Goes to |
|---|---|---|
| 1 | `arm_pwm_pc8` | Nucleo CN12-2 = **PC8** |
| 2 | `arm_dir_pd4` | Nucleo CN11-39 = **PD4** |
| 3 | `arm_pwm_pc9` | Nucleo CN12-1 = **PC9** |
| 4 | `arm_dir_pd5` | Nucleo CN11-41 = **PD5** |
| 5 | `GND` | GND |

### J8 — arm_conn_set_3

| Pin | Net | Goes to |
|---|---|---|
| 1 | `arm_pwm_pe5` | Nucleo CN11-50 = **PE5** |
| 2 | `arm_dir_pd11` | Nucleo CN12-45 = **PD11** |
| 3 | `arm_pwm_pb15` | Nucleo CN12-26 = **PB15** |
| 4 | `arm_dir_pd6` | Nucleo CN11-43 = **PD6** |
| 5 | `GND` | GND |

### J9 — limit_switch_3

| Pin | Net | Goes to |
|---|---|---|
| 1 | `switch_3` | Nucleo CN12-58 = **PF3** |
| 2 | `GND` | GND |

### J10 — limit_switch_4

| Pin | Net | Goes to |
|---|---|---|
| 1 | `switch_4` | Nucleo CN12-38 = **PF4** |
| 2 | `GND` | GND |

### J14 — abs_enc_conn_4

| Pin | Net | Goes to |
|---|---|---|
| 1 | `Net-(J14-Pin_1)` | U3 pin 15 (SD3) |
| 2 | `Net-(J14-Pin_2)` | U3 pin 16 (SC3) |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J15 — abs_enc_conn_3

| Pin | Net | Goes to |
|---|---|---|
| 1 | `Net-(J15-Pin_1)` | U3 pin 13 (SD2) |
| 2 | `Net-(J15-Pin_2)` | U3 pin 14 (SC2) |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J16 — abs_enc_conn_2

| Pin | Net | Goes to |
|---|---|---|
| 1 | `Net-(J16-Pin_1)` | U3 pin 11 (SD1) |
| 2 | `Net-(J16-Pin_2)` | U3 pin 12 (SC1) |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J17 — abs_enc_conn_1

| Pin | Net | Goes to |
|---|---|---|
| 1 | `Net-(J17-Pin_1)` | U3 pin 9 (SDO) |
| 2 | `Net-(J17-Pin_2)` | U3 pin 10 (SCO) |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J18 — arm_servo_1

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `Net-(J18-Pin_3)` | U4 pin 0 (PWM_0) |

### J19 — arm_servo_2

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `Net-(J19-Pin_3)` | U4 pin 1 (PWM_1) |

### J20 — arm_servo_3

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `Net-(J20-Pin_3)` | U4 pin 2 (PWM_2) |

### J21 — arm_servo_4

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `Net-(J21-Pin_3)` | U4 pin 3 (PWM_3) |

### J22 — arm_servo_5

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `Net-(J22-Pin_3)` | U4 pin 4 (PWM_4) |

### J23 — arm_servo_6

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `Net-(J23-Pin_3)` | U4 pin 5 (PWM_5) |

### J24 — arm_servo_7

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |
| 3 | `Net-(J24-Pin_3)` | U4 pin 6 (PWM_6) |

### J25 — AB_enc_conn_1

| Pin | Net | Goes to |
|---|---|---|
| 1 | `T1_CH2` | Nucleo CN12-56 = **PE11** |
| 2 | `T1_CH1` | Nucleo CN12-52 = **PE9** |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J26 — AB_enc_conn_2

| Pin | Net | Goes to |
|---|---|---|
| 1 | `T2_CH2` | Nucleo CN12-31 = **PB3** |
| 2 | `T2_CH1` | Nucleo CN12-11 = **PA5** |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J27 — AB_enc_conn_3

| Pin | Net | Goes to |
|---|---|---|
| 1 | `T3_CH2` | Nucleo CN12-29 = **PB5** |
| 2 | `T3_CH1` | Nucleo CN12-13 = **PA6** |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J28 — AB_enc_conn_4

| Pin | Net | Goes to |
|---|---|---|
| 1 | `T4_CH2` | Nucleo CN12-41 = **PD13** |
| 2 | `T4_CH1` | Nucleo CN12-43 = **PD12** |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J29 — 5V_IN

| Pin | Net | Goes to |
|---|---|---|
| 1 | `5V` | 5V |
| 2 | `GND` | GND |

### J30 — abs_enc_conn_5

| Pin | Net | Goes to |
|---|---|---|
| 1 | `Net-(J30-Pin_1)` | U3 pin 17 (SD4) |
| 2 | `Net-(J30-Pin_2)` | U3 pin 18 (SC4) |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J31 — abs_enc_conn_6

| Pin | Net | Goes to |
|---|---|---|
| 1 | `Net-(J31-Pin_1)` | U3 pin 19 (SD5) |
| 2 | `Net-(J31-Pin_2)` | U3 pin 20 (SC5) |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J32 — imu_conn_1

| Pin | Net | Goes to |
|---|---|---|
| 1 | `Net-(J32-Pin_1)` | U3 pin 21 (SD6) |
| 2 | `Net-(J32-Pin_2)` | U3 pin 22 (SC6) |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J33 — imu_conn_2

| Pin | Net | Goes to |
|---|---|---|
| 1 | `Net-(J33-Pin_1)` | U3 pin 23 (SD7) |
| 2 | `Net-(J33-Pin_2)` | U3 pin 24 (SC7) |
| 3 | `3V3` | 3V3 |
| 4 | `GND` | GND |

### J37 — OLED header

| Pin | Net | Goes to |
|---|---|---|
| 1 | `SDA` | Nucleo CN11-21 = **PB7** (I2C1 SDA); also U3 and U4 SDA |
| 2 | `SCL` | Nucleo CN12-17 = **PB6** (I2C1 SCL); also U3 and U4 SCL |
| 3 | `5V` | 5V |
| 4 | `GND` | GND |

### J38 — drive_conn_set_1

| Pin | Net | Goes to |
|---|---|---|
| 1 | `motor_pwm_pa0` | Nucleo CN11-28 = **PA0** |
| 2 | `motor_dir_pg2` | Nucleo CN11-42 = **PG2** |
| 3 | `motor_pwm_pa3` | Nucleo CN12-37 = **PA3** |
| 4 | `motor_dir_pg3` | Nucleo CN11-44 = **PG3** |
| 5 | `GND` | GND |

### J39 — drive_conn_set_2

| Pin | Net | Goes to |
|---|---|---|
| 1 | `motor_pwm_pa2` | Nucleo CN12-35 = **PA2** |
| 2 | `motor_dir_pg4` | Nucleo CN12-69 = **PG4** |
| 3 | `motor_pwm_pe6` | Nucleo CN11-62 = **PE6** |
| 4 | `motor_dir_pg5` | Nucleo CN12-68 = **PG5** |
| 5 | `GND` | GND |

### J40 — drive_conn_set_3

| Pin | Net | Goes to |
|---|---|---|
| 1 | `motor_pwm_pf6` | Nucleo CN11-9 = **PF6** |
| 2 | `motor_dir_pg6` | Nucleo CN12-70 = **PG6** |
| 3 | `motor_pwm_pf7` | Nucleo CN11-11 = **PF7** |
| 4 | `motor_dir_pg10` | Nucleo CN11-66 = **PG10** |
| 5 | `GND` | GND |

### J41 — drive_conn_set_4

| Pin | Net | Goes to |
|---|---|---|
| 1 | `motor_pwm_pf8` | Nucleo CN11-54 = **PF8** |
| 2 | `motor_dir_pg8` | Nucleo CN12-66 = **PG8** |
| 3 | `motor_pwm_pf9` | Nucleo CN11-56 = **PF9** |
| 4 | `motor_dir_pg9` | Nucleo CN11-63 = **PG9** |
| 5 | `GND` | GND |


### Support parts

| Part | Pin | Goes to |
|---|---|---|
| R1 (500 Ω) | 1 / 2 | Nucleo CN12-22 = **PB2** (LED ring control) / U5 pin 5 |
| R2 (500 Ω) | 1 / 2 | Nucleo CN12-51 = **PE14** (LED strip control) / U5 pin 2 |
| U5 74AHCT125 | 2 → 3 | buffer: PE14 → J1 pin 3 (LED strip data, 5 V) |
| U5 74AHCT125 | 5 → 6 | buffer: PB2 → J2 pin 3 (LED ring data, 5 V) |
| U3 TCA9548A | SDA / SCL | I2C bus: PB7 / PB6, shared with U4 (PCA9685) and J37 (OLED) |
| U3 TCA9548A | SDx/SCx 0–7 | J17, J16, J15, J14, J30, J31, J32, J33 (channels 0–7, in that order) |
| U4 PCA9685 | PWM 0–6 | J18–J24 pin 3 (arm servos 1–7); PWM 7–15 unused |
| C1 100 nF | | 5V to GND |
