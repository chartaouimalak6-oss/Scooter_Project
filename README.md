# Scooter_Project

Sensor-based BLDC motor controller for an electric scooter. Commutation
is driven by three Hall sensors, and the motor is driven through a
three-phase inverter: PWM (20 kHz) on the high-side switches and plain
GPIO on the low-side switches. The firmware is a port of an original
PIC implementation to an Infineon AURIX microcontroller.

**Target board:** AURIX TC275 Lite Kit  

## Repository contents

| File | Purpose |
|------|---------|
| `Cpu0_Main.c` | Main firmware for CPU0 (AURIX Development Studio): Hall-sensor commutation, PWM generation, brake handling, potentiometer reading and diagnostic mode |
| `ESC PCB 3PWM.pdsprj` | Proteus project of the ESC (electronic speed controller) PCB |
| `.gitignore` | Prevents machine-specific Proteus `.workspace` files from being committed |
| `README.md` | Project documentation |
| `ESC PCB 3PWM - CADCAM.ZIP` | CAM/manufacturing files (Gerber) of the ESC PCB |
## Pin mapping

Values taken from the `CONFIGURATION` section of `Cpu0_Main.c`.

| Signal | Pin | Notes |
|--------|-----|-------|
| Hall A | P00.1 | Input |
| Hall B | P00.2 | Input |
| Hall C | P00.3 | Input |
| Brake | P00.4 | Input, pull-up (1 = run, 0 = brake) |
| AH | P02.0 | High-side PWM (GTM TOM0, `IfxGtm_TOM0_8_TOUT0_P02_0_OUT`) |
| BH | P02.1 | High-side PWM (GTM TOM0, `IfxGtm_TOM0_9_TOUT1_P02_1_OUT`) |
| CH | P02.3 | High-side PWM (GTM TOM0, `IfxGtm_TOM0_11_TOUT3_P02_3_OUT`) |
| AL | P02.4 | Low-side GPIO |
| BL | P02.5 | Low-side GPIO |
| CL | P02.6 | Low-side GPIO |
| Potentiometer | AN36 | EVADC, 12 bits (0..4095) |

## Configuration switches

| Switch | Current value | Description |
|--------|---------------|-------------|
| `DIAG_MODE` | `1` | `1` = diagnostic mode: permanent PWM on AH (P02.0), without Hall sensors or brake; low-side switches always OFF (no current in the bridge). `0` = normal operation (Hall + potentiometer + brake). |
| `DIAG_USE_POT` | `1` | Duty-cycle source in diagnostic mode: `1` = potentiometer (ADC), `0` = fixed value `g_potDiag`. |
| `BRAKE_MODE` | `1` | Braking behaviour: `0` = freewheel (all transistors OFF), `1` = dynamic braking (high-side OFF, all 3 low-side ON, phases short-circuited). |