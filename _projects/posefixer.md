---
title: PoseFixer
order: 5
category: Wearable electronics
period: Jun–Aug 2023
role: Independent project
summary: Built a custom BLE development board and firmware prototype for a wearable posture feedback device.
image: /images/posefixer_closeup_nobg.png
image_alt: PoseFixer custom development board with mounted components
tools:
  - EasyEDA
  - nRF52832
  - BC832 module
  - Rust
  - Bluetooth Low Energy
  - PCB assembly
---

## Concept and architecture

PoseFixer is a posture feedback concept built around a resistive flex sensor. The intended wearable measures changes in spinal curvature, gives haptic feedback when slouching persists, and sends status over Bluetooth Low Energy (BLE).

I selected a Nordic nRF52832 on the compact Fanstel BC832 module for processing and BLE. Before miniaturizing the wearable, I designed a custom breakout board to validate power, programming, and radio behavior.

## Development board

The two-layer board exposes key BC832 pins through 2.54 mm headers and includes a TPS61221 buck-boost converter for a regulated 3.3 V rail. This let me evaluate battery options, validate voltages, and debug firmware over SWD.

![PCB layout of the PoseFixer development board]({{ '/images/posefixer_layout.jpg' | relative_url }})

I designed the schematic and layout in EasyEDA, including an antenna keep-out beneath the BC832 module. After fabrication, I soldered through-hole headers by hand and reflowed surface-mount parts on a hot plate. Fine-pitch solder bridges and module alignment took several assembly attempts to resolve.

## Firmware and validation

I wrote Rust firmware for the nRF52 platform and implemented BLE support for pairing and transmitting health information. After assembly, I checked the power rail and shorts, flashed test firmware through SWD, and confirmed BLE advertising with a phone.

The prototype validated the core board and BLE path. Battery-powered operation showed instability that would need more power analysis before a final wearable version.
