# Digital Twin of a Hexapod (6-DOF Stewart Platform)

Final-year project at Air University, Islamabad, carried out within the Integrated Sensing and Control Research Group (ISCRG).

A six-degree-of-freedom Stewart platform is reproduced as a Unity digital twin and kept synchronised with the physical machine in real time. The link works in both directions: motion performed on the hardware is reflected in the twin, and motion rehearsed in the twin can be sent to the hardware.

## System Overview

| Element | Detail |
| --- | --- |
| Mechanism | Six-degree-of-freedom Stewart platform (hexapod) |
| Actuators | Six linear actuators with position feedback |
| Drive electronics | One actuator control board per leg, commanded by an ESP32-S3 |
| Sensing | Inertial measurement units on the base and on the moving platform |
| Twin | Unity 3D model with a browser-based control and telemetry dashboard |

## Capabilities

- Inverse kinematics, with the required leg lengths validated before a motion is committed
- Live telemetry: platform pose, individual leg lengths and actuator position feedback
- Balance mode, in which the base follows the measured tilt while the top platform is held level
- Accuracy comparison between a rehearsed motion and the recorded hardware response
- CSV logging of runs for later analysis

## In Development

- Trajectory entry with a warning when a commanded segment is faster than the hardware can achieve
- Control algorithm development and tuning

## Repository Status

The Unity project, firmware and dashboard files are being added progressively.

## Author

Mueen U Din - Mechatronics Engineering, Air University, Islamabad
