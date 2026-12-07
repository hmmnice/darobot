<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
  <img alt="{daro}bot" src="images/logo-light.svg" width="320">
</picture>

A 3D-printed 6-axis robot arm, designed to carry **1 kg at 60 cm reach**. The goal is to get learned manipulation policies running on my own hardware.

**Status:** parts arrived, motor tested, CAD starting. Follow progress in [`log/`](log/).

## Goal

| | Target |
|---|---|
| Payload | 1 kg at full reach |
| Reach | 60 cm |
| Joints | 6 + gripper |
| Build | 3D-printed (PETG-CF on a Bambu A1) |

## Key decisions

- **Motor: SteadyWin WK8110 frameless BLDC.** Off-the-shelf, so the design is reproducible.
- **Gearbox: printed planetary, 8:1 at the elbow.** Low ratio keeps the joint backdrivable.
- **Shoulder: testing two options.** An 8110 with a two-stage ~20:1 gearbox vs a hoverboard hub motor with ~5:1.
- **CAD: Onshape.**

## Parts (first actuator)

| Part | Qty |
|---|---|
| SteadyWin WK8110 frameless motor | 1 |
| MKS ODrive Mini V1.0 motor driver | 1 |
| MT6701 magnetic encoder | 1 |
| 6804 bearings | 2 |
| 6815 bearing (output) | 1 |
| M3 screws, heat-set inserts | - |
| PETG-CF filament | - |

## Roadmap

1. Fit-test prints (bearing, hub, cup, insert sizes)
2. Motor housing: print, assemble, first spin
3. Drive the motor over CAN from my own Python script
4. Printed 8:1 planetary gearbox + torque test rig
5. Shoulder test: 8110 vs hub motor
6. Full arm and gripper, then policy training

## Log

- [01: Parts and motor checks](log/01-parts-and-motor-checks.md)

## Licence

MIT
