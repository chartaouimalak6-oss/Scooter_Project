# Scooter_Project

Sensor-based BLDC motor controller for an electric scooter. The firmware performs 6-step (trapezoidal) commutation using three Hall sensors, with the speed set by a potentiometer and a brake input.

**Target board:** Infineon AURIX TC375 Lite Kit V2, programmed with AURIX Development Studio (iLLD drivers).

The firmware is a port of an earlier CCS C version written for a PIC18F25K40. The principle is the same: one PWM is routed to the active high-side switch, and the matching low-side switch is turned on.

## Repository contents

| File | Purpose |
|---|---|
| `Cpu0_Main.c` | Firmware running on CPU0: GPIO, GTM/TOM PWM, EVADC potentiometer reading, Hall commutation table and braking. All pins are grouped in the `CONFIGURATION` section. |
| `ESC PCB 3PWM.pdsprj` | Proteus project of the ESC (electronic speed controller) board with 3 PWM outputs. |
| `ESC PCB 3PWM - CADCAM.ZIP` | CAD/CAM manufacturing files for the ESC PCB. |
| `.gitignore` | Prevents machine-specific Proteus `*.workspace` files from being committed. |
| `README.md` | This file. |

## Pin mapping

Values are taken from the `CONFIGURATION` section of `Cpu0_Main.c`.

| Signal | Macro | Pin | Direction / function |
|---|---|---|---|
| Hall A | `HALL_A_PORT` / `HALL_A_PIN` | P00.1 | Input, pull-up |
| Hall B | `HALL_B_PORT` / `HALL_B_PIN` | P00.2 | Input, pull-up |
| Hall C | `HALL_C_PORT` / `HALL_C_PIN` | P00.3 | Input, pull-up |
| Brake | `FREIN_PORT` / `FREIN_PIN` | P00.4 | Input, pull-up (1 = run, 0 = brake) |
| AH (high-side A) | `PWM_AH_MAP` | P02.0 | PWM output, `IfxGtm_TOM0_8_TOUT0_P02_0_OUT` |
| BH (high-side B) | `PWM_BH_MAP` | P02.1 | PWM output, `IfxGtm_TOM0_9_TOUT1_P02_1_OUT` |
| CH (high-side C) | `PWM_CH_MAP` | P02.3 | PWM output, `IfxGtm_TOM0_11_TOUT3_P02_3_OUT` |
| AL (low-side A) | `AL_PORT` / `AL_PIN` | P02.4 | GPIO push-pull output |
| BL (low-side B) | `BL_PORT` / `BL_PIN` | P02.5 | GPIO push-pull output |
| CL (low-side C) | `CL_PORT` / `CL_PIN` | P02.6 | GPIO push-pull output |
| Potentiometer | `POT_ADC_GROUP` / `POT_ADC_CHANNEL` | AN36 | EVADC, 12 bits (0..4095) |

## Configuration switches

| Switch | What it does | Current value |
|---|---|---|
| `DIAG_MODE` | `1`: diagnostic mode. Permanent PWM on AH (P02.0) only, low-side switches always OFF, Hall sensors and brake ignored. `0`: normal operation (Hall + potentiometer + brake). | `1` |
| `DIAG_USE_POT` | Only used when `DIAG_MODE` is `1`. Source of the duty cycle: `1` = potentiometer, `0` = fixed value `g_potDiag` (default 2048, about 50 %; editable in the debugger). | `1` |
| `BRAKE_MODE` | Behaviour when the brake input is 0: `0` = free-wheel (all transistors OFF), `1` = dynamic braking (high-side OFF, the 3 low-side switches ON, phases short-circuited). | `1` |

With `DIAG_MODE` set to `1` the motor is not commutated. Set it to `0` for normal operation.

## Other parameters

| Parameter | Value | Meaning |
|---|---|---|
| `PWM_FREQ_HZ` | 20000 | PWM frequency (20 kHz) |
| `DUTY_MAX_PERMIL` | 1000 | Maximum duty cycle in per mille (the code suggests 950 to let the bootstrap capacitors recharge) |
| `POT_ZERO` | 412 | Potentiometer value below which the duty is 0 |
| `POT_FULL` | 3684 | Potentiometer value above which the duty is maximum |
| `DEADTIME_US` | 2 | Dead time at each commutation, in microseconds |

## Working with the project

1. Open the firmware in AURIX Development Studio with `Cpu0_Main.c` in the project.
2. Check every pin in the `CONFIGURATION` section against the kit schematic and `IfxGtm_PinMap.h` / `IfxPort_PinMap.h`.
3. Set the switches described above, then build and flash.
