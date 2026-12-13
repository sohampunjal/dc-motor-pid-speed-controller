# DC Motor Mathematical Model & PID Tuning Notes

## 1. Governing Equations
The DC motor is modeled using coupled electrical (Kirchhoff's Voltage Law) and mechanical (Newton's Second Law) differential equations:

$$\frac{di}{dt} = \frac{V - i R - K_e \omega}{L}$$

$$\frac{d\omega}{dt} = \frac{K_t i - b \omega - T_{\text{load}}}{J}$$

These equations are discretized using **Euler integration** at a fixed time step of $\Delta t = 1\text{ ms}$ ($1\text{ kHz}$ control loop), matching real-time microcontroller execution.

## 2. Actuator Saturation & Anti-Windup
Real motor drivers are limited by the supply rail ($0\text{ V}$ to $24\text{ V}$). Without anti-windup, the integral term continues accumulating while the output is clamped at $24\text{ V}$, causing severe overshoot (~44%).

Implementing **conditional integration (clamping anti-windup)**—where `integral_error` only updates when `V_cmd == V(k)`—reduces peak overshoot to under 10% while preserving fast rise time.

## 3. Disturbance Rejection
At $t = 4.5\text{ s}$, a step load torque of $T_{\text{load}} = 0.08\text{ N}\cdot\text{m}$ is applied. The integral action automatically increases the steady-state armature voltage to compensate for the added load and restore the target speed of $1000\text{ RPM}$.
