---
title: Micromouse
order: 3
category: Robotics & embedded systems
period: Oct 2024–present
role: Independent project
summary: Designed a custom PCB robot to explore a maze, estimate its position, and plan a route using onboard sensing and STM32 firmware.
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

## Hardware

The robot uses a two-layer custom PCB built around an STM32 microcontroller. The PCB serves as the chassis, with 3D-printed motor mounts. I designed the circuit, schematic, and layout, manufactured the board, assembled it using reflow and manual soldering, and validated the hardware.

The sensing system includes infrared wall sensors, a six-degree-of-freedom IMU, a high-frequency mouse sensor, and wheel encoders. Motor control uses PWM and feedback from the motion sensors.

My latest iteration includes a Nordic nRF52832 BLE microcontroller for wireless communication. It communicates with the primary STM32 over UART and relays data between the robot and a connected host device.

This revision has had trouble driving consistently. I plan to use better motors and a custom motor driver circuit to improve its motion. UART also limits telemetry speed, so I plan to replace the link between the nRF52832 and STM32 with SPI. The higher data rate should support faster control loops.

Latest PCB layout:

![Micromouse PCB layout showing the board outline, components, and traces](/images/micromouse-pcb-layout.png)

Latest circuit schematic:

![Micromouse circuit schematic showing the robot's electrical systems](/images/micromouse-schematic.png)

## Firmware and navigation

I developed C++ firmware for the STM32 controller, including motion profiles, PID control loops, and localization and mapping work using an extended Kalman filter. Maze exploration uses a modified flood-fill approach. For the final route, I considered both path length and turns so the robot can avoid unnecessary slowdowns.

I developed firmware for the STM32 and nRF52832, along with laptop software, so I can control the robot remotely. The nRF52832 relays BLE packets to the STM32 over UART and sends responses back to the laptop. I made the relay firmware generic enough to forward packets up to a set size at a specified loop rate without changing it for each new command.

The STM32 decodes commands for tasks such as tuning PID loops and smooth-turn speeds and radii. It also streams telemetry to the laptop over BLE, including battery level, speed, and its internal maze map. This has been useful for debugging.

Custom control interface:

![Micromouse telemetry software showing BLE controls, live measurements, and telemetry plots](/images/micromouse-ble-telemetry.png)
