---
title: UCI Rocket Project
order: 2
category: PCB design & embedded systems
period: Jun 2025–present
role: Lead Avionics Engineer · Liquids team
summary: I built and flew a 32 kHz acceleration logger to measure parachute deployment loads, designed ground test electronics, and validated an engine control board.
image: /images/uci-gse-cover.png
image_alt: UCI Rocket Project ground station electronics board photographed outdoors
mark: "02"
tools:
  - Four-layer PCB design in KiCad
  - STM32 and embedded C
  - SPI, DMA, and NAND flash
  - Python, NumPy, and Matplotlib
  - Hardware signal filtering
  - NI DAQ
  - QuestDB
  - Analog and I²C sensors
  - Ethernet
  - GPS
  - PCB validation
---

## Measuring parachute deployment loads

I wanted to measure the brief spike in load as the parachute opened. In three weeks, I took a three-axis acceleration logger from circuit design through PCB assembly, firmware development, and flight. We recovered the logger and used the recorded acceleration to estimate the force on the recovery system during deployment.

### Recording at 32 kHz

At 32,000 samples per second, the STM32 had about 31 microseconds between samples. The accelerometer produced data continuously, while the NAND flash accepted writes in pages. I wrote the firmware in C to bridge those two timing requirements.

I used SPI with DMA to move samples into a circular buffer. That let the logger collect new measurements while it wrote earlier samples to flash. I also added checks for stalled sensor interrupts and a growing sensor FIFO so the firmware could detect and recover from acquisition problems.

## Ground station electronics (GSE)

I designed the circuit, schematic, and layout for a four-layer GSE data collection PCB, with signal filtering as a design priority. The system collects rocket test data at two different rates.

![UCI Rocket Project GSE circuit schematic](/images/uci-gse-schematic.png)

*GSE schematic*

![UCI Rocket Project GSE PCB layout](/images/uci-gse-pcb-layout.png)

*GSE PCB layout*

### Data acquisition

An STM32 collects slower measurements at 10–100 Hz. For faster measurements, hardware filters condition the signals before an NI DAQ samples at 250 kHz shared across multiple channels.

The STM32 sends lower-frequency data directly to the host PC over Ethernet using UDP. The NI DAQ sends higher-frequency data over USB-C to a proxy PC, which forwards it to the primary host PC over a separate UDP connection. The host PC aligns the two streams by timestamp as closely as possible and stores them locally in Parquet files. Our live interface displays decimated data so we can monitor and control the rocket during tests.

### Recovering detail in load cell data

A moving-average filter in the acquisition path smoothed out fast changes in our load cell measurements. I used Python and NumPy to reconstruct the signal as far as the recorded data allowed, then plotted the results in Matplotlib to compare filters after the test. Some detail was lost in the original averaging step, which limited what I could recover.

## Engine control unit (ECU)

I validated an engine control unit PCB that integrates STM32 microcontrollers, analog and I²C sensors, Ethernet, GPS, and switching voltage regulation. I also wrote custom drivers for some devices, including the GPS module.

The PCB is designed to control the plumbing for the rocket's engines.

I'm developing firmware that uses LoRa to connect to another custom PCB, the TRS, for wireless data streaming during flight. This is planned as the primary telemetry link for flights.

## Early avionics flight sensor design (AFS)

I designed a custom AFS PCB to measure conditions during parachute recovery. Its sensors include a high-g accelerometer, a second accelerometer integrated with a gyroscope in an IMU, a barometric altimeter, and a thermocouple. The schematic and layout shown below show an early design revision.

The high-g accelerometer measures up to 60 g per axis. We expect roughly 40–50 g during drogue deployment, when the rocket's orientation may be unpredictable. Main-parachute deployment could reach about 80 g, but the drogue should make the direction of that load more predictable. By orienting the sensor so that this load is distributed across its three axes, the design aims to measure up to about 104 g along that expected direction without exceeding 60 g on any one axis.

The IMU's accelerometer measures up to 24 g. It provides a second measurement for comparison with the high-g sensor during lower-acceleration phases, such as powered flight. The barometric altimeter and thermocouple measure pressure and temperature so we can better understand the conditions that affect parachute drag.

![In-progress UCI Rocket Project AFS circuit schematic](/images/uci-afs-schematic-in-progress.png)

*AFS schematic — in progress; not finalized*

![In-progress AFS PCB layout beside a 3D rendering of the board](/images/uci-afs-layout-3d-in-progress.png)

*AFS PCB layout and 3D rendering — in progress; not finalized*
