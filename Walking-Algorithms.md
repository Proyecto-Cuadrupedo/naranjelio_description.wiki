# Walking Algorithms

## Robot Architecture

Naranjelio has 3 motors per leg, all located at the shoulder:
- **Motor 1 (Hip):** lateral tilt
- **Motor 2 (Femur):** forward/backward femur movement
- **Motor 3 (FemurTibia):** tibia movement (coupled to femur via four-bar linkage)

The **left (Izq)** and **right (Der)** side motors have opposite rotation axes,
so the same position values produce mirrored movements.

## Standing Pose

The experimentally confirmed stable standing pose:
```python
stand = {
    'FemurBackDer':       -0.45,
    'FemurBackIzq':        0.45,
    'FemurFrontDer':       0.45,
    'FemurFrontIzq':      -0.45,
    'FemurTibiaBackDer':   1.0,
    'FemurTibiaBackIzq':  -1.0,
    'FemurTibiaFrontDer': -1.0,
    'FemurTibiaFrontIzq':  1.0,
}
```

## Trot Gait — Spot Micro Style

### Running the Algorithm

With Gazebo running in another terminal:
```bash
ros2 run naranjelio_description trot_gait
```

### Algorithm Description

Implements a 50/50 diagonal trot inspired by the Spot Micro,
with a 3-phase swing:

Full cycle (2π):
├── SWING (0 to π) — leg in the air
│   ├── LIFT    (0 to π/3):    tibia retracts, femur comes from rear position
│   ├── ADVANCE (π/3 to 2π/3): femur advances to maximum, tibia retracted
│   └── PLANT   (2π/3 to π):   tibia extends to land, femur at maximum
└── STANCE (π to 2π) — leg on the ground
└── femur pushes linearly from +1 to -1, tibia fully extended

### Diagonal Synchronization
Pair A (phase 0):   FrontIzq + BackDer  → swing
Pair B (phase π):   FrontDer + BackIzq  → stance

With `swing_frac = 0.50` there is never a stance overlap — when Pair A
is pushing, Pair B is completely in the air and vice versa, eliminating
opposing drag forces.

### Tunable Parameters

| Parameter | Current Value | Description |
|---|---|---|
| `f` | 0.7 Hz | Walking frequency |
| `femur_amp` | 0.80 rad | Femur movement amplitude (Back legs) |
| `tibia_lift` | 0.75 rad | Tibia lift height during swing |
| `swing_frac` | 0.50 | Fraction of cycle spent in swing |

### Joint Signs (determined experimentally)

| Joint | femur_sign | tibia_sign |
|---|---|---|
| BackDer | +1 | -1 |
| BackIzq | -1 | +1 |
| FrontDer | -1 | +1 |
| FrontIzq | +1 | -1 |

### Front vs Rear Leg Behavior

- **Front legs:** pull the body forward (femur_amp × 0.85)
- **Rear legs:** push the body forward (femur_amp × 1.0)

