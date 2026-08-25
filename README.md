# Motor Efficiency Model — Bafang Hub Motor

Shell Eco-Marathon efficiency model for a Bafang hub motor with integrated planetary gearbox, running under VESC FOC control at 48V.

## Loss Model

```
P_loss = R_eff × I_dc² + k_iron × ω_motor
R_eff  = 0.193116 Ω
k_iron = 0.491693 W·s/rad
```

## Files

| File | Description |
|------|-------------|
| `motor_model.py` | Full fitting & generation script |
| `motor_eta_lookup.csv` | Efficiency % grid — 12 speeds × 32 torques |
| `motor_Pin_lookup.csv` | Input power W grid |
| `motor_flags_lookup.csv` | OVER_VESC_LIMIT / OVER_PEAK_CURRENT flags |
| `motor_optimal_torque.csv` | Race-optimal torque at each speed (≤720 W) |

## Model Accuracy (all 106 points)
- MAE P_in error: 8.03%
- MAE eta error: 4.93 pp

## Validated speed range: 14–43 km/h
