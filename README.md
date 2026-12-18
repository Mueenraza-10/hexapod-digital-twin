# Digital Twin of a Hexapod (6-DOF Stewart Platform)

Final-year project at Air University, Islamabad, carried out within the Integrated Sensing and Control Research Group (ISCRG).

A six-degree-of-freedom Stewart platform is reproduced as a Unity digital twin and kept synchronised with the physical machine in real time. The link works in both directions: motion performed on the hardware is reflected in the twin, and motion rehearsed in the twin can be sent to the hardware.

## System Overview

| Element | Detail |
| --- | --- |
| Mechanism | Six-degree-of-freedom Stewart platform (hexapod) |
| Actuators | Six Actuonix P16-P linear actuators, 200 mm stroke, 22:1 gearing, 12 V, with position feedback |
| Drive electronics | One LAC control board per actuator, commanded by an ESP32-S3 |
| Sensing | Inertial measurement units on the base and on the moving platform |
| Twin | Unity 3D model with a browser-based control and telemetry dashboard |

## Capabilities

- Inverse kinematics with validation of the required leg lengths before motion is committed
- Live telemetry: platform pose, individual leg lengths and actuator position feedback
- Balance mode, in which the base follows the measured tilt while the top platform is held level
- Accuracy scoring of a rehearsed motion against the recorded hardware response
- Trajectory entry with a warning when a commanded segment is faster than the hardware can achieve
- CSV logging of runs for later analysis

## Workspace and Limits

| Quantity | Value |
| --- | --- |
| Leg length, fully retracted | 329 mm |
| Leg length, neutral | 429 mm |
| Leg length, fully extended | 529 mm |
| Actuator speed, no load | 46 mm/s |
| Measured full-stroke time | approximately 6.0 s extending, 5.4 s retracting |

Platform poses are bounded by the leg stroke alone, so the reachable workspace of the twin matches that of the physical platform.

## Repository Status

The Unity project, firmware and dashboard files are being added progressively.

## Author

Mueen U Din - Mechatronics Engineering, Air University, Islamabad
