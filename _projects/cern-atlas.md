---
title: FPGA acceleration for CERN ATLAS
order: 4
category: FPGA & data systems
period: Jan 2025–Jan 2026
role: FPGA Software Engineering Intern
summary: Improved the host and kernel pipeline used to move ATLAS data through FPGA-accelerated analysis.
highlight: Achieved a 7× throughput gain through a pipelined execution model.
image: /images/fpga_u250_nobg.png
image_alt: FPGA accelerator card used to illustrate the ATLAS acceleration work
tools:
  - C++
  - OpenCL
  - Native XRT
  - Vitis HLS
  - Athena
  - Multibank DDR
---

## Context

The ATLAS experiment processes large volumes of detector data. My work focused on the software and FPGA interface in an accelerated data analysis pipeline: getting data to the device efficiently, keeping the device busy, and bringing results back into the surrounding application.

## Pipelining the host

I wrote C++ host code using OpenCL and native XRT. I implemented a pipelined execution model so data movement and computation could overlap. That change achieved a 7× throughput gain in the FPGA-accelerated pipeline.

I also implemented thread-safe C++ integration for Athena. Coordinating work across host threads helped the application use the FPGA resources more effectively.

## Buffer and kernel work

On the device side, I modified Vitis HLS kernels to support ping-pong buffers over multibank DDR interfaces. Alternating buffers let one stage prepare or transfer data while another stage operates on the other buffer.

This work taught me to treat host scheduling, memory interfaces, and kernel design as one performance problem. Improving any one part mattered only if the full pipeline could keep moving.
