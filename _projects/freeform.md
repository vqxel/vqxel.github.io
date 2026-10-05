---
title: Freeform
order: 1
category: Test, firmware, and electrical engineering
period: Jul–Sep 2026
role: Electrical Engineering Intern
summary: Built an automated hardware-in-the-loop platform to validate telemetry PCBs, initialize boards, flash firmware, and exercise fault behavior.
highlight: Cut acceptance testing from about 1 hour to 7 minutes per board across 50+ boards and 3 PCB designs.
mark: "01"
image: /images/freeform-logo-transparent.png
image_alt: Freeform logo
tools:
  - Python
  - Dear ImGui
  - NI cRIO
  - AutomationDirect PLC
  - VISA instrumentation
  - Fault injection
  - Digital signal processing
  - Altium
---

## The two main problems I solved

1. Accepting each telemetry PCB from the factory required about an hour of manual work. I built a modular hardware-in-the-loop platform to make that process faster and more consistent across three in-house PCB designs. The system screened more than 50 boards during my internship. I also added tests to characterize system components and profile their performance before deployment.

2. I identified a 600 ms delay in our voltage and current sensing pipelines and traced it through the hardware and software. I found the underlying firmware issue and improved the filtering stack to reduce the delay while maintaining data quality.

## Test platform

I developed Python testing software with a Dear ImGui interface. It provides one place to initialize boards from the factory, flash firmware and configurations, and run automated tests. The tests check system functions, Ethernet connectivity, channel precision across sensing modes, and fault detection, including overcurrent and overvoltage.

The test platform integrated an NI cRIO, an AutomationDirect PLC, VISA-controlled instruments, a custom relay switchboard PCB, and custom harnesses to generate test stimuli. The instruments included 4–20 mA sources, power supplies, and electronic loads. The relay switchboard routed instruments to channels and test points through the harnesses. The software then applied stimuli and read back each board's response.

After initialization and testing, boards were functionally ready for deployment on the factory floor. I logged the results of more than 200 test assertions per board in a database to track performance over time. If a board failed later, those results could show how its performance had changed and whether an early sign of the issue was present during acceptance testing. That evidence could help us add a test to catch similar failures earlier.

## Diagnosing slow measurements

During validation, I isolated an approximately 600 ms delay in voltage sensing. I used impulse-response analysis to trace the delay to the filtering approach. Applying sampling, decimation, aliasing, and noise analysis, I replaced a high-tap FIR filter with cascaded moving-average decimation followed by a low-tap FIR filter.

The revised filter added only 30 ms of delay while measuring 0.03% full-scale worst-case noise under induced EMI. That change made the test system more responsive while preserving measurement quality.

## Outcome

The automated workflow reduced acceptance testing from roughly one hour of manual work to about seven minutes per board. It also made initialization, firmware flashing, and fault checks part of a repeatable process.

All our analog data ingestion boards now run with my new filtering stack, reducing feedback delay and allowing us to run CLC on some signals where appropriate.
