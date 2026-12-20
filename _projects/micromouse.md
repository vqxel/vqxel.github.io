---
title: Micromouse
order: 3
category: Robotics & embedded systems
period: Oct 2024–May 2026
role: Independent project
summary: I built five versions of a maze-solving robot with custom STM32 boards, closed-loop motor control, and wireless telemetry.
image: /images/airlitetalonfx_closeup_nobg.png
image_alt: Custom Micromouse PCB and assembled components
tools:
  - STM32
  - Nordic nRF52832
  - C++
  - KiCad
  - PCB design
  - IR sensing
  - IMU & encoders
  - EKF localization
  - PID control
---

## Overview

Micromouse is an autonomous robot that explores an unknown 16-by-16 maze and finds a route to the center. I designed the hardware and firmware as a complete system, from the custom PCB through sensing, localization, mapping, and motion control.

## Five hardware iterations

I revised the two-layer STM32 board for each prototype. The PCB serves as the chassis, with 3D-printed motor mounts. I designed the circuit, schematic, and layout, manufactured the board, assembled it using reflow and manual soldering, and validated the hardware.

The biggest change across the five versions was the sensor stack. I added measurements to improve the extended Kalman filter’s estimate of position and heading. The final sensor stack includes infrared wall sensors, a six-degree-of-freedom IMU, a high-frequency mouse sensor, and wheel encoders. Motor control uses PWM and feedback from the motion sensors.

The final iteration includes a Nordic nRF52832 BLE microcontroller for wireless communication. It communicates with the primary STM32 over UART and relays data between the robot and a connected host device.

The final revision still had two limitations. The robot struggled to drive consistently, and the UART link limited the rate at which I could stream telemetry. I considered a different motor driver and an SPI link, but neither change made it into the final board.

Final PCB layout

![Micromouse PCB layout showing the board outline, components, and traces](/images/micromouse-pcb-layout.png)

Final schematic

![Micromouse circuit schematic showing the robot's electrical systems](/images/micromouse-schematic.png)

## Firmware and navigation

I developed C++ firmware for the STM32 controller, including motion profiles, PID motor control loops with wheel encoder feedback, and localization and mapping work using an extended Kalman filter. Maze exploration uses a modified flood-fill approach. For the final route, I considered both path length and turns so the robot can avoid unnecessary slowdowns.

I developed firmware for the STM32 and nRF52832, along with laptop software, so I can control the robot remotely. The nRF52832 relays BLE packets to the STM32 over UART and sends responses back to the laptop. I made the relay firmware generic enough to forward packets up to a set size at a specified loop rate without changing it for each new command.

The STM32 decodes commands for tasks such as tuning PID loops and smooth-turn speeds and radii. It also streams telemetry to the laptop over BLE, including battery level, speed, and its internal maze map. This has been useful for debugging.

I spent most of my development time on state estimation and telemetry. I finished the project without completing a fully autonomous maze run.

The control interface I used for testing is shown below.

![Micromouse telemetry software showing BLE controls, live measurements, and telemetry plots](/images/micromouse-ble-telemetry.png)
