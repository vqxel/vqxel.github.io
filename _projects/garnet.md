---
title: Garnet
order: 6
category: NFC & PCB design
period: In progress · PCBs ordered
role: Independent project
summary: I designed a garnet-shaped NFC board for a private shared logbook. The LED ring signals a new entry, and a phone tap opens the collection.
image: /images/garnet-back.png
image_alt: Back of the Garnet PCB with LED footprints around the perimeter and an ESP32-S3 footprint near the bottom
image_caption: Altium render of the back of the Garnet PCB.
mark: "06"
tools:
  - Altium Designer
  - ESP32-S3
  - NXP NT3H2111
  - NFC and I²C
  - USB-C
  - Cloudflare Workers
---

I designed Garnet in a couple of days as a gift. I wanted a small project that would let me learn Altium Designer while practicing PCB layout on an unusual board shape.

## A shared logbook

I wanted a way to let someone know I’d added a memory to our shared logbook without sending another phone notification. The idea is simple. When someone posts an event from one Garnet, the others light up. A tap with a phone opens the new entry and lets the reader browse earlier memories.

I’ve ordered the first boards. Once they arrive, I’ll test the NFC read range and the lighting on the assembled hardware.

I based the board outline on a garnet necklace and drew the facets in the front silkscreen. The front also had to work as the tap surface, so the shape of the gift influenced where I could place the electronics.

## Fitting the antenna into the artwork

I laid out a rectangular spiral in copper on the front of the two-layer board. I kept the ground pours clear of the antenna area and put the ESP32-S3 and NFC chip on the back. That left the artwork visible and gave me room to route the coil ends to the tag.

The NFC tag operates at 13.56 MHz. I used an unloaded resonance target of 14.5 MHz as a starting point and included a footprint for a tuning capacitor. The actual resonance and read range still need to be measured on the assembled board.

## Changing the destination

The design uses an NXP NT3H2111 tag with two interfaces. A phone reads the link over NFC, and the ESP32-S3 can update the link over I²C as the device state changes. I also built the web backend using Cloudflare Workers.

## Lighting the perimeter

Addressable LEDs are placed around the curved edge of the board. Working with AI, I wrote a script to place them automatically accounting for keepout regions, spacing constraints, and dynamic density/other factors. The script rotates each LED to follow the local tangent and lets me adjust the spacing and distance from the edge. I could change the layout without repositioning each LED by hand. This was useful to try out a bunch of different configurations to see what I liked most.

USB-C supplies 5 V for the LEDs. A regulator powers the ESP32-S3 at 3.3 V, and a level shifter connects its data output to the LED chain.
