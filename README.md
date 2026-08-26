# EV Motor Control & Regenerative Braking Simulator

A simulation of a DC motor with closed-loop PID speed control and regenerative
braking energy recovery, built in both MATLAB script and Simulink block-diagram
form. This project extends earlier independent research into regenerative
braking systems by actually modeling, tuning, and testing the concept.

## What this does

- Models a DC motor as a transfer function from physical parameters (resistance,
  inductance, inertia, damping)
- Designs and tunes a PID controller to hit and hold a target speed accurately
- Simulates regenerative braking and calculates how much energy can be
  recovered instead of wasted as heat during deceleration
- Runs a full accelerate → cruise → brake → stop driving cycle
- Verifies the result two ways: a MATLAB script and an equivalent Simulink
  block diagram, with matching outputs

## Results

**Open-loop motor (no controller):**
![Open loop response](results/01_open_loop_response.png)

Without control, the motor never even reaches the target speed — it just
settles wherever the raw physics takes it.

**With PID control:**
![PID vs open loop](results/02_pid_vs_open_loop.png)

| Metric | Value |
|---|---|
| Rise time | 0.46 s |
| Overshoot | 6.39% |
| Settling time | 1.6 s |

**Regenerative braking — energy recovered vs wasted:**
![Energy comparison](results/04_energy_comparison.png)

At 70% regenerative efficiency, **70% of the energy that would normally be
lost as heat during braking is instead recovered.**

**Full driving cycle (accelerate → cruise → brake → stop):**
![Driving cycle](results/05_driving_cycle.png)

**Simulink block-diagram version (cross-verification):**
![Simulink diagram](results/06_simulink_diagram.png)
![Simulink scope output](results/07_simulink_scope.png)

## Tools used

- MATLAB (Control System Toolbox) — motor modeling, PID tuning, energy
  calculations
- Simulink — block-diagram model of the same closed-loop system

## How to run

1. Open `motor_model.m` (or the `.mlx` Live Script) in MATLAB
2. Run each section in order
3. Open `motor_simulink.slx` in Simulink and click Run to see the
   block-diagram version

## Future improvements

- Compare PID against alternative control strategies (bang-bang, MPC)
- Use a real motor datasheet instead of representative parameter values
- Model battery state-of-charge during regen braking, not just raw energy

## Background

This project builds on independent research into regenerative braking systems,
turning that research into a working, tested simulation.
