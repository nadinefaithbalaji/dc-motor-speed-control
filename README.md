# DC Motor Speed Control

I wanted to see if I could make a DC motor hold a set speed, even when something tries to slow it down. I built and tested it in MATLAB/Simulink.

**Target:** 100 rad/s, with a sudden load added after 1 second.

## The model
![Simulink model](model.png)

I used a PI controller, with the voltage limited to ±12 V (and clamping anti-windup).

The motor values are example ones, not from a real motor: R = 2 Ω, L = 0.002 H, K = 0.05, J = 0.0002 kg·m², b = 0.0001 N·m·s/rad. P = 0.1 and the load is 0.02 N·m.

## Tuning tests
I kept P the same and changed I to see what would happen.

### I = 0: steady-state error
It only reached about 65 rad/s and dropped to about 60 with the load.
![I = 0](I_0.png)

### I = 0.3: slow response
No overshoot, but it takes its time.
![I = 0.3](I_0.3.png)

### I = 0.7: selected value
Quick, practically no overshoot, and it recovers well.
![I = 0.7](I_0.7.png)

### I = 1.5: fast, with overshoot
Recovers the fastest, but overshoots by about 10%.
![I = 1.5](I_1.5.png)

## Results
These are approximate, read from the graphs.

| I | Rise time (10-90 rad/s) | Overshoot | Lowest speed under load | Back within 2 rad/s |
|---|---|---|---|---|
| 0 | never reaches 90 | none | settles at about 60 | never |
| 0.3 | about 0.5 s | none | about 93 | about 0.7 s |
| 0.7 | about 0.17 s | negligible | about 96 | about 0.25 s |
| 1.5 | about 0.11 s | about 10% | about 97 | about 0.18 s |

## What I learned
P on its own left a gap between the target and the actual speed. Adding I closed it, but more isn't always better. I = 0.7 gave me the best balance.
