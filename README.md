# IPS Project — DC Motor Speed Control Bench

![DC motor test bench](docs/test_bench.png)

## What it is

A complete speed-control system for a 24 V DC motor fitted with a quadrature encoder, built as an ENIB S7 (ACE) project. It has two parts:

- **`PROIPS/`**: firmware for an STM32 Nucleo-F411RE. It drives the motor through an LMD18200 H-bridge (PWM, direction, brake), decodes the encoder in software (x4 quadrature), measures the motor current (shunt and the driver's current-sense output), watches the thermal flag, and runs a PI speed loop. Setpoints and brake commands arrive over UART.
- **`IHM/`**: a Python/Tkinter desktop interface. It sends speed setpoints to the board, plots speed and current in real time, and saves or loads measurements (CSV / SQLite).

## Why it is used

The bench is a hands-on platform for embedded motor control: it links power electronics, sensing, closed-loop regulation and host–target communication in a single system. It is used to tune and validate the speed controller, watch how the motor behaves (transients, current draw, braking, direction changes), and record data for later analysis.
