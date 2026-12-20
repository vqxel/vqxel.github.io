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

## Accelerometer Monitoring Instrument (AMI)

How hard does the main parachute pull when it opens? We had a model for that brief load spike, but we needed flight data to check it. In three weeks I designed, assembled, programmed, and flew a three-axis acceleration logger to measure the event.

![AMI in its angled launch fixture with the STM32 and USB connector visible](/images/ami-mount.jpg)

*The assembled logger in its flight fixture. The angle of the mount determines how much acceleration we can measure along the rocket’s axis.*

### Getting more range from three axes

The accelerometer measures up to 60 g on each axis. We expected the main parachute to pull along the rocket’s longitudinal axis, so we mounted the board at an angle that splits that acceleration equally across all three sensor axes.

With perfect alignment, each axis sees 1/√3 of the total. That gives a theoretical limit of **60√3 ≈ 104 g** along the expected direction. An off-axis load can saturate one channel sooner.

[View the AMI circuit schematic (PDF, titled AFS2 in KiCad)](/images/ami-schematic.pdf)

[![AMI PCB layout with the STM32, flash memory and sensor routing](/images/ami-layout.png)](/images/ami-layout.png)

*PCB layout. Select the image to inspect the routing.*

![3D rendering of the AMI board with USB-C and thermocouple connectors](/images/ami-render.png)

*Board render before assembly.*

### Keeping up with 32,000 samples per second

A new sample arrived every 31.25 µs. The accelerometer produced a steady stream of data, but the NAND flash accepted writes in pages. My STM32 firmware used SPI and DMA to move samples into a circular buffer while earlier samples were being written to flash.

I added checks for stalled data-ready interrupts and a growing sensor FIFO. If acquisition stopped or fell behind, the firmware could restart collection without waiting for a command from the ground.

### Launch day

I had planned to arm AMI remotely through a LoRa board. I ran out of time to finish the integration, so we armed the logger at the pad using a USB command-line interface I wrote.

<figure>
  <a href="/images/ami-launch.jpg"><img src="/images/ami-launch.jpg" alt="Rocket on the launch rail with a red band below the nose cone" loading="lazy" style="display:block;width:100%;max-width:440px;height:auto;margin:auto"></a>
  <figcaption>AMI flew just below the red band near the nose cone.</figcaption>
</figure>

### Flight test 8 results

AMI recorded its highest acceleration magnitude during the apogee and drogue sequence, **68.06 g** at 17.740 seconds after launch. The main parachute deployed early, producing a second peak of **66.78 g** at 23.852 seconds.

[![Acceleration magnitude from launch through landing, with peaks marked for launch, drogue deployment, accidental main deployment, main charges and line damage, and landing.](/images/ami-flight-test-8.png)](/images/ami-flight-test-8.png)

*Dashed lines mark event times. The dots show when the measured acceleration peaked. Select the plot to view the full-size trace and event table.*

We recovered the logger and used the acceleration record to estimate the parachute opening load. The estimate was in the same order of magnitude as our model predicted. We plan to fly AMI again to see how much the load varies between deployments.

The biggest lesson for me was how to size the processor. Next time I’d budget CPU time, peripheral bandwidth, and buffer space for the busiest part of a flash write before choosing the microcontroller. That would give me a clearer idea of how much margin I have when several peripherals need service at once.

## Ground station electronics (GSE)

I designed the circuit, schematic, and layout for a four-layer GSE data collection PCB, with signal filtering as a design priority. The system collects rocket test data at two different rates.

![UCI Rocket Project GSE circuit schematic](/images/uci-gse-schematic.png)

*GSE schematic*

![UCI Rocket Project GSE PCB layout](/images/uci-gse-pcb-layout.png)

*GSE PCB layout*

### Data acquisition

The board accepts 0–5 V signals and 4–20 mA signals from both two-wire and three-wire transmitters. The NI DAQ samples each GSE channel at >2 kS/s. I built a butterworth filter with a cutoff at 1 kHz to minimize aliasing.

The STM32 sends lower-frequency data directly to the host PC over Ethernet using UDP. The NI DAQ sends higher-frequency data over USB-C to a proxy PC, which forwards it to the primary host PC over a separate UDP connection. The host PC aligns the two streams by timestamp as closely as possible and stores them locally in Parquet files. Our live interface displays decimated data so we can monitor and control the rocket during tests.

### Recovering detail in load cell data

A moving-average filter in the acquisition path smoothed out fast changes in our load cell measurements. I used Python and NumPy to reconstruct the signal as far as the recorded data allowed, then plotted the results in Matplotlib to compare filters after the test. Some detail was lost in the original averaging step, which limited what I could recover.

### Next board revision

We’re redesigning the board with higher-performance onboard ADCs. We’re also working on a switching circuit that uses MOSFETs and analog switches to select the channel type and pass the measurement signal through to the acquisition circuitry.

## Engine control unit (ECU)

I validated an engine control unit PCB that integrates STM32 microcontrollers, analog and I²C sensors, Ethernet, GPS, and switching voltage regulation. I also wrote custom drivers for some devices, including the GPS module.

The PCB is designed to control the plumbing for the rocket's engines.

I'm developing firmware that uses LoRa to connect to another custom PCB, the TRS, for wireless data streaming during flight. This is planned as the primary telemetry link for flights.
