---
title: "Hardware Engineering, Built in Public: Mechanisms, Drones, PCBs and 3D Printing"
date: 2027-01-08T09:00:00+01:00
draft: false
tags: ["Consolidation 2027","Building in Public","Hardware","MBSD","Drones","PCB","3D Printing"]
description: 'Two years of hardware projects built in public: a multibody dynamics framework, FPV drone telemetry, a first KiCad PCB and 3D printing. What I built, and what each taught me.'
url: 'hardware-engineering-projects-built-in-public'
---

**TL;DR**

From 2024 to 2026 I built hardware in public: a Python drone, a multibody
dynamics framework that simulates engines and aircraft, an FPV drone with its
own telemetry app, a first PCB sent for manufacturing, and 3D-printed parts.
This post is the map of those posts, in order, with the lesson each one left.

*Part 2 of the January 2027 consolidation series. Start with [The Systems
Playbook](https://jalcocert.github.io/JAlcocerT/systems-playbook-pcb-to-product/).*

---

## Intro

Engineering came first, then years in data. [Mechanical engineering, I still
love you](https://jalcocert.github.io/JAlcocerT/mechanical-engineering-cool-stuff/).
In 2026 I came back to the physical world, and wrote everything down as I
went.

The thread that ties it together: **simulate before you build, then
measure what you built**. Every project below does one or the other, and the
best ones do both.

---

## The Timeline

| When | Post | What I built or learned |
|------|------|-------------------------|
| Jul 2024 | [DJI Tello with Python](https://jalcocert.github.io/JAlcocerT/dji-tello-python-programming/) | A forked DJITelloPy in a Docker image to fly a drone from code |
| Mar 2026 | [Programmatic mechanisms](https://jalcocert.github.io/JAlcocerT/about-constrained-mechanism/) | Back to 2D dynamics: same inputs, same outputs |
| Mar 2026 | [The 4-bar behind cycling](https://jalcocert.github.io/JAlcocerT/cycling-and-the-4-bars-mechanism/) | The physics of pedalling |
| Mar 2026 | [2D kinematics and dynamics](https://jalcocert.github.io/JAlcocerT/2d-mbsd/) | 2D multibody mechanics, packaged as Claude Skills |
| Apr 2026 | [Electronics 101](https://jalcocert.github.io/JAlcocerT/electronics-101/) | PySpice simulations, prep work for watering plants |
| Apr 2026 | [Inline-4 balance](https://jalcocert.github.io/JAlcocerT/inline-4-engine-balance/) → [V8s](https://jalcocert.github.io/JAlcocerT/flat-plane-vs-cross-plane-v8s/) → [flat vs boxer](https://jalcocert.github.io/JAlcocerT/flat-versus-boxer-simulation/) → [V6 and mounts](https://jalcocert.github.io/JAlcocerT/v6-and-engine-mounts/) → [I6 and multiples](https://jalcocert.github.io/JAlcocerT/simulating-the-shape-of-engine-balance/) | An engine-balance series, starting from a so-so I4 attempt |
| Apr 2026 | [Electromagnetism for tinkerers](https://jalcocert.github.io/JAlcocerT/electromagnetism-101/) | The physics behind the electronics |
| Apr 2026 | [3D multibody dynamics](https://jalcocert.github.io/JAlcocerT/3d-mbsd/) | From 2D to 3D |
| May 2026 | [Launching an MBSD framework](https://jalcocert.github.io/JAlcocerT/design-centric-mbsd/) | `mbsd-core` releases: mechanisms as code, CadQuery and Blender |
| May 2026 | [Fluids](https://jalcocert.github.io/JAlcocerT/fluids/), [heat transfer](https://jalcocert.github.io/JAlcocerT/heat-transfer-ice/), [FEM](https://jalcocert.github.io/JAlcocerT/fem/), [thermodynamics](https://jalcocert.github.io/JAlcocerT/thermodynamics/) | OpenFOAM, a solar plan B, CalculiX BESO, entropy and exergy |
| Jun 2026 | [Aerospace 101 x DIY 1S drone](https://jalcocert.github.io/JAlcocerT/aerospace-101/) | A drone BoM to figure out |
| Jun 2026 | [Enough electronics for a drone](https://jalcocert.github.io/JAlcocerT/electr-diode/) | Betaflight, ELRS, PCB-as-code |
| Jul 2026 | [Drone telemetry 101](https://jalcocert.github.io/JAlcocerT/betaflight-dron-telemetry/) | A PWA over Betaflight blackbox logs |
| Aug 2026 | [Batteries are a thing](https://jalcocert.github.io/JAlcocerT/understanding-batteries/) | Wh vs Ah, state of charge, LiPo vs Li-ion |
| Aug 2026 | [Optimal karting line](https://jalcocert.github.io/JAlcocerT/optimal-karting-line/) | My first PWA around ffmpeg, for GoPro telemetry |
| Sep 2026 | [MBSD whitepaper](https://jalcocert.github.io/JAlcocerT/whitepaper-mbsd/) | A roadmap and whitepaper for an open-source MBSD framework |
| Sep 2026 | [3D printing and FEA](https://jalcocert.github.io/JAlcocerT/3d-printing-101/) | First STLs sent for manufacturing: an FPV drone stand |
| Sep 2026 | [IoT sensors x PCB x Gerber](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/) | My first PCB sent for manufacturing |
| Oct 2026 | [Manufacturing via 3D printing?](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/) | An enclosure for the watering setup, plus 3D kinematics |
| Oct 2026 | [3D dynamics for aircraft](https://jalcocert.github.io/JAlcocerT/aircraft-engine-analysis/) | Where 2D stops being enough |
| Nov 2026 | [Suspension with MBSD](https://jalcocert.github.io/JAlcocerT/visualizing-suspension-nvh/) | Geometry, time, Newtonian and Lagrangian mechanics |

---

## How Do You Simulate a Mechanism Before Building It?

**Multibody system dynamics (MBSD)** treats a machine as rigid bodies joined
by constraints and asks: where does each part go, and how fast? It started in
[2D](https://jalcocert.github.io/JAlcocerT/2d-mbsd/) (slider-cranks, four-bar
linkages, [the mechanism inside
cycling](https://jalcocert.github.io/JAlcocerT/cycling-and-the-4-bars-mechanism/))
and grew into a framework you can install:
[`mbsd-core`](https://github.com/JAlcocerT/mbsd-core/releases).

The engine series is where it got honest. The [inline-4 balance
post](https://jalcocert.github.io/JAlcocerT/inline-4-engine-balance/) used a
force locus and came out so-so. The follow-ups fixed the method, and covered
[flat-plane vs cross-plane
V8s](https://jalcocert.github.io/JAlcocerT/flat-plane-vs-cross-plane-v8s/), a
[flat engine vs a
boxer](https://jalcocert.github.io/JAlcocerT/flat-versus-boxer-simulation/),
[V6s and engine
mounts](https://jalcocert.github.io/JAlcocerT/v6-and-engine-mounts/), and a
confirmation that [the I6 and its multiples are perfectly
balanced](https://jalcocert.github.io/JAlcocerT/simulating-the-shape-of-engine-balance/).
The noise became [videos](https://jalcocert.github.io/JAlcocerT/visualizing-engine-nvh/).

**When is 2D not enough?** For engine balance, a 2D phasor model still works.
For [aircraft](https://jalcocert.github.io/JAlcocerT/aircraft-engine-analysis/),
3D is a must: the propeller and crankshaft act as a gyroscope that couples
pitch and yaw. I wrote that one to understand what I'll feel during ULM/PPL
training, and to test the framework on something it hadn't seen.

The framework now has a [whitepaper](https://jalcocert.github.io/JAlcocerT/whitepaper-mbsd/),
because the engine behind [multibodysystemsdynamics.com](https://multibodysystemsdynamics.com/)
can't be closed source.

---

## What Happens to the Material? FEM, Fluids and Heat

MBSD assumes bodies don't bend. [FEM](https://jalcocert.github.io/JAlcocerT/fem/)
drops that assumption: motion becomes deformation, and a self-optimising design
loop with CalculiX BESO puts physics guardrails on AI-driven design.

Around it, a physics refresh I wanted for my own projects:
[electromagnetism](https://jalcocert.github.io/JAlcocerT/electromagnetism-101/)
and [AC/DC motors](https://jalcocert.github.io/JAlcocerT/electromagnetism-for-ac-dc-motors/),
[fluids with OpenFOAM](https://jalcocert.github.io/JAlcocerT/fluids/),
[heat transfer](https://jalcocert.github.io/JAlcocerT/heat-transfer-ice/) and
[thermodynamics](https://jalcocert.github.io/JAlcocerT/thermodynamics/), the
last two both pointing at a solar plan B for the house. Earlier tooling:
[Matlab vs Octave](https://jalcocert.github.io/JAlcocerT/matlab-vs-octave/).

---

## What Does It Take to Build and Fly an FPV Drone?

It started small: a [DJI Tello flown from
Python](https://jalcocert.github.io/JAlcocerT/dji-tello-python-programming/), then
the [Tello SDK with Claude Code, OpenCV and a Flutter desktop
app](https://jalcocert.github.io/JAlcocerT/dji-tello-python-sdk/).

Then the real thing. [Aerospace
101](https://jalcocert.github.io/JAlcocerT/aerospace-101/) worked out a 1S drone
BoM. [Enough electronics for a
drone](https://jalcocert.github.io/JAlcocerT/electr-diode/) covers the setup:
Betaflight configuration, binding ELRS to a RadioMaster Pocket, and the
battery rule that keeps a LiPo alive (land at 3.5 V per cell). Along the way it
looks at electronic design as code, and at a car's CAN bus.

Then the data. The flight controller writes a blackbox log, and [Drone
Telemetry 101](https://jalcocert.github.io/JAlcocerT/betaflight-dron-telemetry/)
turns it into a PWA. The finding I'd never have guessed: around 35–40%
throttle the quad coasts at roughly 14–15 W, and power climbs faster than RPM
above that. The [batteries
post](https://jalcocert.github.io/JAlcocerT/understanding-batteries/) followed,
because the drone made me finally understand state of charge.

The same instinct went karting: [GoPro telemetry isn't always
reliable](https://jalcocert.github.io/JAlcocerT/optimal-karting-line/), and a PWA
can prove it.

---

## From Breadboard to a Real Board: PCBs and 3D Printing

The watering project for my plants pushed the electronics off the breadboard.
[Electronics 101](https://jalcocert.github.io/JAlcocerT/electronics-101/)
simulated the circuit with PySpice first. [Sensors x PCB x
Gerber](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/) holds the lesson
that cost me a hot MOSFET: switching a standard MOSFET from a 3.3V GPIO was
fine for the small pump and not for the 20W one. That post ends with my **first
PCB sent for manufacturing**, designed in KiCad.

[3D printing](https://jalcocert.github.io/JAlcocerT/3d-printing-101/) came for
the same reason, because the power stage made a mess of my desk. My first
manufactured STLs were an FPV drone stand. Then [an enclosure for the watering
setup](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/), which
also taught me voltage dividers, measuring a panel's current, voltage and
power, and moving from a 3S pack to a 5V panel with 1S/1S2P cells. For the
modelling side, see [Blender vs FreeCAD vs
OpenSCAD](https://jalcocert.github.io/JAlcocerT/using-blender-with-ai/).

---

## Lessons From Building Hardware in Public

1. **Simulate first, but publish the miss.** The I4 post was so-so, and saying
   so is what made the next five posts better.
2. **Every hobby becomes a data problem.** Drone logs, GoPro tracks, solar
   panel readings: the build is half the project, the measurement is the other
   half.
3. **Ship the physical artefact.** A PCB and STLs sent for manufacturing teach
   what a simulation can't: tolerances, lead times, and what DRC catches.
4. **Turn the notes into a framework.** Twenty MBSD posts became `mbsd-core`,
   a whitepaper and a free book.

---

## FAQ

### What is MBSD?

Multibody system dynamics: modelling a machine as rigid bodies connected by
joints, then solving for their motion and forces. The posts above build it
from [2D](https://jalcocert.github.io/JAlcocerT/2d-mbsd/) to
[3D](https://jalcocert.github.io/JAlcocerT/3d-mbsd/), and the
[framework](https://jalcocert.github.io/JAlcocerT/design-centric-mbsd/) is open
source.

### Do I need expensive software to simulate mechanical parts?

No. Everything here uses open tools: Python for MBSD, PySpice for circuits,
CalculiX for FEM, OpenFOAM for fluids, KiCad for PCBs, and CadQuery, FreeCAD
or Blender for geometry.

### How cheap can a first custom PCB be?

A simple 2-layer board from a fab house costs a few dollars for five boards,
plus shipping and a few days' wait. The [PCB
post](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/) lists the
Gerber files and order specs I used.

---

## Go Deeper

- **[Mechanism Analytics: 2D Multibody
  Dynamics](https://ebooks.jalcocertech.com/books/mechanism-analytics/)**, the
  free ebook built from the MBSD series.
- **[Build Your Own IoT Stack](https://ebooks.jalcocertech.com/books/iot/)**,
  which has a chapter on going from breadboard to PCB and enclosure.

**Next in the series (15 January):** the IoT side, from first sensor to solar
nodes.

Building hardware and want a second pair of eyes? [Book a
call](https://cal.com/jalcocertech/consulting).
