# PID-Based Automatic Voltage Regulator (AVR)

A MATLAB Simulink model of an Automatic Voltage Regulator for a synchronous generator, with a PID controller that holds the terminal voltage at its reference value. The project compares two sets of PID gains and tests how the system recovers from a disturbance.

## Overview

A synchronous generator's terminal voltage changes when operating conditions change. An AVR keeps it steady by adjusting the excitation: it measures the terminal voltage, compares it with a reference and corrects the error. Here the correction is made by a PID controller.

## Objectives

- Model a closed-loop AVR system in Simulink.
- Tune a PID controller to reduce overshoot and settling time.
- Keep the steady-state error at zero.
- Test the system's response to a disturbance.

## System Model

![AVR block diagram](Images/AVR.png)

`Vref → Error → PID → Amplifier → Exciter → Generator → Terminal voltage`, with the sensor feeding the measured voltage back to the error junction.

| Component | Transfer function | Gain | Time constant (s) |
|---|---|---|---|
| Amplifier | 10 / (0.1s + 1) | 10 | 0.1 |
| Exciter | 1 / (0.4s + 1) | 1 | 0.4 |
| Generator | 1 / (s + 1) | 1 | 1.0 |
| Sensor | 1 / (0.05s + 1) | 1 | 0.05 |

The output in per unit (pu) is multiplied by a base value of 11 to show the terminal voltage in kV.

## PID Controller

The controller is in parallel form with a filtered derivative:

C(s) = Kp + Ki/s + Kd · N·s / (s + N)

- **Proportional (Kp):** acts on the present error.
- **Integral (Ki):** removes steady-state error.
- **Derivative (Kd):** adds damping and limits overshoot.

## Simulation Settings

| Setting | Value |
|---|---|
| Reference step | 0 to 1 pu at t = 1 s |
| Stop time | 20 s |
| Maximum step size | 0.01 s |
| Derivative filter coefficient (N) | 100 |
| Controller output limit | Not applied |

## Results

### Initial gains (Kp = 1, Ki = 0.25, Kd = 0.28)

![Response with initial gains, peak 1.29 pu](Images/peak_1.29.png)

The response reaches 1.29 pu, oscillates, and then creeps slowly towards 1 pu.

### Tuned gains (Kp = 0.49, Ki = 0.34, Kd = 0.15)

![Response with tuned gains, peak 1.05 pu](Images/peak_1.05.png)

The peak falls to about 1.05 pu and the voltage settles much sooner.

### Comparison

| Metric | Initial | Tuned |
|---|---|---|
| Rise time (s) | 0.178 | 0.337 |
| Settling time, 2% (s) | 5.08 | 0.90 |
| Overshoot (%) | 28.97 | 5.19 |
| Peak (pu) | 1.290 | 1.052 |
| Peak time (s) | 0.42 | 0.69 |

Values are from MATLAB `stepinfo` on the linear model. Times are measured from the instant the step is applied.

Tuning reduced overshoot and settling time considerably, at the cost of a slower rise.

## Disturbance Test

A step of -0.1 is added at the generator input at t = 10 s, using the tuned gains.

![Model with disturbance input](Images/AVR_disturbance.png)

![Disturbance response](Images/disturbance.png)

The voltage dips briefly at 10 s and returns to 1 pu, showing that the closed loop rejects this disturbance. A separate numerical calculation of the same linear model (in Python) gives a lowest value of about 0.978 pu, roughly 0.4 s after the disturbance.

## How to Run

1. Open [MATLAB Online](https://matlab.mathworks.com) or desktop MATLAB with Simulink.
2. Open `AVR.slx` for the step response, or `AVR_disturbance.slx` for the disturbance test.
3. Click **Run** and open the Scope.

To reproduce the comparison table (needs Control System Toolbox):

```matlab
s = tf('s');
G = 10/((0.1*s+1)*(0.4*s+1)*(s+1));
H = 1/(0.05*s+1);
before = stepinfo(feedback(pid(1,0.25,0.28,0.01)*G, H))
after  = stepinfo(feedback(pid(0.49,0.34,0.15,0.01)*G, H))
```

## Repository Structure

```
PID-AVR-Control/
├── Images/
│   ├── AVR.png
│   ├── AVR_disturbance.png
│   ├── disturbance.png
│   ├── peak_1.05.png
│   └── peak_1.29.png
├── Simulink model/
│   ├── AVR.slx                # Tuned AVR model
│   └── AVR_disturbance.slx    # Disturbance test
└── README.md
```

## Limitations and Future Work

- The model is linear. Amplifier and exciter limits are not included.
- Adding output limits with anti-windup would require retuning the PID.
- Generator gain and time constant vary with load; this could be tested in Simulink.
- Other tuning methods, such as Ziegler-Nichols or optimisation-based tuning, could be compared.

## Learning Outcomes

- Modelling control systems with transfer functions in Simulink.
- Tuning a PID controller and understanding the trade-off between speed and overshoot.
- Evaluating transient response and disturbance rejection.
