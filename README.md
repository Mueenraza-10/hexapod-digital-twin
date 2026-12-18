# Development of a Digital Twin Framework for a 6-DOF Stewart Platform

A Unity-based digital twin of a six-degree-of-freedom Stewart platform, synchronised with the physical machine so that any motion can be tested on the model before it is run on the hardware.

Final-year project, Department of Mechatronics Engineering, Air University, Islamabad. Carried out within the Integrated Sensing and Control Research Group (ISCRG).

---

<p align="center">
  <img src="docs/images/platform-and-dashboard.jpg" alt="The Stewart platform and the digital twin interface operating together" width="400">
</p>

<p align="center"><em>The physical platform and the digital twin interface operating together</em></p>

---

## Problem Statement and Objectives

The laboratory holds a Stewart platform built between 2014 and 2018. The platform could move, but there was no way to see or test a motion before running it, so mistakes only became visible on the real machine, with the hardware already in motion.

This project addresses that gap by building a digital twin in Unity, so that every motion is validated on the model first.

**Objectives**

1. Sense the platform tilt and leg lengths.
2. Keep the twin and the physical platform synchronised.
3. Test motions on the twin before running them on the hardware.

---

## System Architecture

Physical platform, then sensing by inertial measurement units and actuator position feedback, then the embedded controller, then a serial link to the Unity digital twin and control interface, and finally the commanded motion back to the platform.

---

## Hardware

| Element | Detail |
| --- | --- |
| Mechanism | Six-degree-of-freedom Stewart platform, modified from the 2014 to 2018 build |
| Actuation | Six linear actuators with position feedback, one driver board per actuator |
| Controller | ESP32-S3 |
| Sensing | Inertial measurement units on the base and on the moving platform |
| Interface | Serial link to the host computer |

---

## Software and Tools

Unity (C#) for the digital twin and the operator interface, C/C++ firmware on the ESP32-S3, SolidWorks for the mechanical model, and MATLAB with Simulink for modelling.

---

## Working Principle

The operator enters a target pose or a timed trajectory in the interface. Inverse kinematics converts the pose into the six required leg lengths, and a pre-flight check rejects any pose that falls outside the achievable leg range before a command is sent. Accepted commands pass to the controller over the serial link. Measured leg positions and tilt return continuously, the twin follows the physical platform, and desired against actual leg length is logged and plotted live.

---

## Demonstration

| Recording | What it shows |
| --- | --- |
| [Trajectory run](docs/videos/trajectory-run-demo.mp4) | A seven-point timed trajectory running on the platform, with the digital twin and live actuator feedback alongside it |
| [Actuator stroke calibration](docs/videos/actuator-stroke-calibration.mp4) | Direct actuator stroke calibration stepped across the full travel range |

Select a recording to play it in the browser.

---

## Results

- The twin and the physical platform remain synchronised while a motion runs.
- Actuator speed was measured on the hardware and found to be lower than the datasheet rating. The twin uses the measured values rather than the rated figures, so its timing matches the real platform.
- A firmware safety layer was implemented: leg travel limits, pose validation before motion, a motor duty rest limit, and a warning when a leg falls behind its commanded position.
- Balance mode was implemented, in which the top plate tilts against the base tilt in order to remain level.

---

## My Contributions

The platform structure was built between 2014 and 2018. The following work on this project is mine:

- Migrated the firmware from the ESP32 to the ESP32-S3
- Wrote the leg-length mathematics and the firmware safety logic
- Built the Unity digital twin
- Integrated the inertial measurement units and implemented balance mode
- Measured actuator speed and motion timing on the hardware and fed the results into the twin
- Built the control and telemetry dashboard
- Produced the CAD model
- Wrote the project report and presentation

---

## Technical Challenges and Solutions

**Measured speed differed from the datasheet.** The actuators ran slower than their rated speed. The real speeds were measured and used in the twin, so its timing matches the platform rather than an idealised figure.

**Unreachable poses.** A commanded pose can require a leg length the hardware cannot reach. Every leg is now checked before motion, so an invalid pose is rejected in software instead of being attempted by the machine.

**Motor protection.** A duty rest limit prevents the actuators from overheating under continuous operation, and invalid inertial readings, which arrive as all-zero values, are filtered out before they can drive the actuators.

---

## Future Improvements

- Controller development and tuning for the platform
- Wireless operation of the platform from the interface
- Dynamic modelling of the physical system fed into the twin

---

## Repository Scope

This repository is a technical showcase. It contains documentation, architecture, media and results. Firmware, Unity project files, CAD source files and control code are not published.

If you would like access to any of this material, or permission to use it, write to me at razamueen10@gmail.com and each request will be considered individually.

---

## Copyright and Ownership

Copyright (c) 2026 Mueen U Din. All Rights Reserved.

The documentation, diagrams, images and video in this repository are my original work, published for portfolio and evaluation purposes only. No licence is granted for reuse, redistribution or derivative work.

The Stewart platform hardware is the property of the Integrated Sensing and Control Research Group, Air University. The digital twin software, documentation and media presented here are my own contribution.
