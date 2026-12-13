# DC Motor PID Speed Controller Simulator (MATLAB)

A discrete-time MATLAB simulation of a 24V DC motor controlled by a custom-built PID speed controller featuring **actuator saturation (0–24V)**, **anti-windup protection**, and **sudden load disturbance rejection**.

## Project Overview
Rather than using black-box control blocks, this project implements both the electromechanical DC motor physics and the PID control loop from scratch at a 1 kHz sampling rate (`dt = 0.001 s`), mirroring how embedded motor controllers operate on microcontrollers.

## Simulation Results
| Metric | Measured Value |
| :--- | :---: |
| **Target Speed** | `1000.0 RPM` |
| **Peak Speed** | `1081.6 RPM` |
| **Percent Overshoot** | `8.16 %` |
| **Final Speed (with Load)** | `1000.0 RPM` |
| **Steady-State Error** | `0.0 RPM` |

## Motor & Controller Parameters
| Parameter | Value | Description |
| :--- | :---: | :--- |
| **Supply Limit ($V_{\max}$)** | `24 V` | Clamped actuator voltage range (`0 - 24 V`) |
| **Armature ($R, L$)** | `2.0 Ω`, `0.05 H` | Electrical winding resistance and inductance |
| **Motor Constants ($K_t, K_e$)** | `0.1 N·m/A`, `0.1 V·s/rad` | Torque and back-EMF constants |
| **Mechanics ($J, b$)** | `0.01 kg·m²`, `0.001 N·m·s/rad` | Rotor inertia and viscous friction |
| **PID Gains ($K_p, K_i, K_d$)** | `0.4`, `1.2`, `0.005` | Tuned with conditional integration anti-windup |
| **Load Disturbance ($T_{\text{load}}$)** | `0.08 N·m` at `t = 4.5 s` | Step load applied during steady-state operation |

## Key Features Demonstrated
* **Anti-Windup Protection:** Prevents integral windup during 24V saturation, reducing startup overshoot from >40% down to **8.16%**.
* **Disturbance Rejection:** Automatically boosts control voltage at `t = 4.5 s` to hold **1000.0 RPM** with zero steady-state error.

## Visual Output
![DC Motor PID Speed Control](images/pid_results.png)

## Repository Structure
* `dc_motor_pid.m` — Main discrete-time motor physics and PID simulation script.
* `docs/motor_model_and_tuning.md` — Electromechanical equations and anti-windup analysis.
* `images/pid_results.png` — Exported 300-DPI speed response and control voltage plots.

## How to Run
1. Open `dc_motor_pid.m` in **MATLAB** or **MATLAB Online**.
2. Adjust `Kp`, `Ki`, `Kd`, or `T_load` to test different tuning responses.
3. Run the script to view the Command Window metrics and plots.
