---
title: Freeform
order: 1
category: Test, firmware, and electrical engineering
period: Jul–Sep 2026
role: Electrical Engineering Intern
summary: I wrote controls for laser powder bed fusion (LPBF) metal 3D printers and built a hardware-in-the-loop test platform for their telemetry boards.
highlight: Cut acceptance testing from about 1 hour to 7 minutes per board across 50+ boards and 3 PCB designs.
mark: "01"
image: /images/freeform-logo-transparent.png
image_alt: Freeform logo
tools:
  - Embedded C
  - Python
  - Dear ImGui
  - NI cRIO
  - AutomationDirect PLC
  - VISA instrumentation
  - Fault injection
  - Digital signal processing
  - Altium
---

## Bringing up printer subsystems

I worked with mechanical engineers to get motors and electronics running on the printer. While writing subsystem controls, I noticed the feedback couldn’t keep up with rapid changes in the printer. I traced the signal through the measurement pipeline and found that the voltage readings were about 600 ms behind.

## Test platform

Before we could install a telemetry board, we spent about an hour checking it by hand. I built a test platform that could run the checks across three board designs using interchangeable harnesses.

I developed Python testing software with a Dear ImGui interface. It provides one place to initialize boards from the factory, flash firmware and configurations, and run automated tests. The tests check system functions, Ethernet connectivity, channel precision across sensing modes, and fault detection, including overcurrent and overvoltage.

The test platform integrated an NI cRIO, an AutomationDirect PLC, VISA-controlled instruments, a custom relay switchboard PCB, and custom harnesses to generate test stimuli. The instruments included 4–20 mA sources, power supplies, and electronic loads. The relay switchboard routed instruments to channels and test points through the harnesses. The software then applied stimuli and read back each board's response.

After initialization and testing, boards were functionally ready for deployment on the factory floor. I logged the results of more than 200 test assertions per board in a database to track performance over time. If a board failed later, those results could show how its performance had changed and whether an early sign of the issue was present during acceptance testing. That evidence could help us add a test to catch similar failures earlier.

## Diagnosing slow measurements

I used impulse-response analysis to trace the delay to the filtering approach. Applying sampling, decimation, aliasing, and noise analysis, I replaced a high-tap FIR filter with cascaded moving-average decimation followed by a low-tap FIR filter.

The revised filter added only 30 ms of delay while measuring 0.03% full-scale worst-case noise under induced EMI. That change made the test system more responsive while preserving measurement quality.

## Outcome

The automated workflow reduced acceptance testing from roughly one hour of manual work to about seven minutes per board. It also made initialization, firmware flashing, and fault checks part of a repeatable process.

We deployed the revised filter across the analog input boards, which let us use some of those measurements for closed-loop control.
