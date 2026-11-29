---
title: "DIY IoT Projects, Built in Public: ESP32, Pico W, MQTT, Solar and Tomatoes"
date: 2027-01-15T09:00:00+01:00
draft: false
tags: ["Consolidation 2027","Building in Public","IoT","ESP32","Raspberry Pi Pico W","MQTT","Home Assistant"]
description: 'From phone sensors to a solar ESP32 that waters tomatoes: every DIY IoT project I built in public, the stack behind it, and what broke along the way.'
url: 'diy-iot-projects-built-in-public'
---

**TL;DR**

My IoT projects started with a phone app and ended with a solar-powered ESP32
that waters tomatoes over MQTT, with its own PCB. Between them: Pico Ws,
Home Assistant, Zigbee, a decentralised network, energy experiments on the
house, and AI agents that flash the firmware for me.

*Part 3 of the January 2027 consolidation series. Previous: [Hardware
engineering, built in
public](https://jalcocert.github.io/JAlcocerT/hardware-engineering-projects-built-in-public/).*

---

## Intro

IoT is where hardware meets data. You can't fake it: either the reading
arrives, or it doesn't. Every post below came from something that did, or
didn't, arrive.

---

## The Timeline

| When | Post | What I built or learned |
|------|------|-------------------------|
| Feb 2024 | [Tinkering with PhyPhox](https://jalcocert.github.io/JAlcocerT/blog/tinker-phyphox/) | My phone as a sensor, analysed in Python |
| Aug 2025 | [Raspberry Pi Pico W](https://jalcocert.github.io/JAlcocerT/pico-w/) | MicroPython + MQTT + Home Assistant |
| Aug 2025 | [Setting up ESP32 and Pico W](https://jalcocert.github.io/JAlcocerT/microcontrollers-setup-101/) | What each microcontroller is good at |
| Aug 2025 | [The right messaging protocol](https://jalcocert.github.io/JAlcocerT/messaging-protocols/) | MQTT vs RabbitMQ vs Kafka, with a Pico W + DHT22 |
| Dec 2025 | [Streamr](https://jalcocert.github.io/JAlcocerT/streamr-network/) | Peer-to-peer pub/sub: can decentralised data networks work? |
| Apr 2026 | [Plants IRL](https://jalcocert.github.io/JAlcocerT/plants-101/) | Growing tomatoes from seed |
| Apr 2026 | [IoT x Plants](https://jalcocert.github.io/JAlcocerT/plants-102-and-iot/) | Watering, VPD, a BoM, and a tech talk |
| May 2026 | [Plants while travelling](https://jalcocert.github.io/JAlcocerT/plants-103-inspiration/) | Getting the tomatoes ready for a trip |
| May 2026 | [Heat pump viability](https://jalcocert.github.io/JAlcocerT/how-to-check-hot-pump-viability/) | Abstracting boundary conditions with sensors |
| Jun 2026 | [Insulation intelligence](https://jalcocert.github.io/JAlcocerT/data-driven-insulation-evaluation/) | Sensors plus Blender sun shadows on a building |
| Aug 2026 | [Q&A over sensor data](https://jalcocert.github.io/JAlcocerT/langchain-chat-with-sensor-data/) | LangChain/ADK answering questions about DHT22 readings |
| Aug 2026 | [The ESP32 comeback](https://jalcocert.github.io/JAlcocerT/esp32-x-solar-x-plants/) | How much solar a DHT22 + MQTT node needs |
| Aug 2026 | [Crop intelligence](https://jalcocert.github.io/JAlcocerT/iot-crop-intelligence/) | An ESP32 driving a BLDC pump over MQTT |
| Aug 2026 | [Self-hosted IoT](https://jalcocert.github.io/JAlcocerT/home-lab-tools-for-iot/) | Homelab, Zigbee, pumps and water: the 101 BoM |
| Sep 2026 | [Sensors x PCB x Gerber](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/) | The starter BoM, and my first PCB |

---

## Which Microcontroller Should You Start With: ESP32 or Pico W?

Both, eventually. The [Pico
W](https://jalcocert.github.io/JAlcocerT/pico-w/) was the friendlier start:
MicroPython, a DHT22, MQTT, and the readings in Home Assistant in an
afternoon. The [setup
post](https://jalcocert.github.io/JAlcocerT/microcontrollers-setup-101/)
compares it with the ESP32.

The [solar test](https://jalcocert.github.io/JAlcocerT/esp32-x-solar-x-plants/)
gave a split verdict on the same 15 W (5 V) panel. The **Pico W lasted twice as
long on the same battery**, but the **ESP32 was less picky about connecting and
sending data**. Pick for the constraint you actually have.

The bigger change in that post wasn't hardware. I stopped using VS Code
extensions and the Arduino GUI, and let **AI agents script and flash the ESP32
with `arduino-cli`**.

---

## MQTT, RabbitMQ or Kafka for IoT?

For sensors, [MQTT](https://jalcocert.github.io/JAlcocerT/messaging-protocols/):
light, publish/subscribe, made for unreliable networks. RabbitMQ and Kafka
earn their place further downstream, for routing and high-volume streams.

For the other end of the spectrum, I tried
[Streamr](https://jalcocert.github.io/JAlcocerT/streamr-network/), a peer-to-peer
real-time data network: interesting, though not something a home setup needs.

---

## A Real Project: Watering Tomatoes with an ESP32

It started with [tomato seeds](https://jalcocert.github.io/JAlcocerT/plants-101/),
became [IoT x Plants](https://jalcocert.github.io/JAlcocerT/plants-102-and-iot/),
and ended up as a tech talk on IoT and big data.

- **Sensors**: DHT22 for air, MLX90614 for leaf temperature.
- **The metric that matters**: VPD (vapour pressure deficit), not relative
  humidity. At 70% RH, VPD is about 0.51 kPa at 15 °C and about 1.27 kPa at
  30 °C, so the same humidity dries plants more than twice as fast when it's hot.
- **Storage**: MQTT into TimescaleDB, streamed to a web page with FastAPI
  websockets.

Then the actuator. [Crop
intelligence](https://jalcocert.github.io/JAlcocerT/iot-crop-intelligence/) is
where I learned to use a breadboard properly. An IRLZ44N MOSFET switches the
pump. A 1N4007 flyback diode absorbs the inductive kick. A 10 kΩ pull-down
keeps the gate at 0 V so the pump stops cleanly. Then a multimeter to check it
all, MQTT on EMQX to control a BLDC pump from the ESP32, and firmware updates
on top. The [self-hosted IoT
post](https://jalcocert.github.io/JAlcocerT/home-lab-tools-for-iot/) brings it
together with Zigbee (Zigbee2MQTT) and Sonoff, and asks the obvious question:
could this become a product?

The [plants while travelling](https://jalcocert.github.io/JAlcocerT/plants-103-inspiration/)
post exists because a trip is the real test of an automatic watering setup.

---

## Can Sensors Tell You If a Heat Pump or Insulation Is Worth It?

That's the most useful thing I did with IoT outside the garden. Boundary
conditions are hard to model, so measure them:

- [Heat pump viability](https://jalcocert.github.io/JAlcocerT/how-to-check-hot-pump-viability/):
  DHT sensors plus ERA5 weather data to look at a solar-assisted heat pump.
  An IR sensor showed a massive temperature difference.
- [Insulation intelligence](https://jalcocert.github.io/JAlcocerT/data-driven-insulation-evaluation/):
  the kind of simulation people don't ask for before committing 300k+.
  Sensors on the walls, plus building shadows simulated in Blender.

---

## Can You Ask Your Sensor Data Questions in Plain Language?

Yes, and it's the same pattern as asking a business database.
[Q&A over sensor data](https://jalcocert.github.io/JAlcocerT/langchain-chat-with-sensor-data/)
points LangChain/ADK at the DHT22 readings in SQLite, reusing the [Gen-BI
work](https://jalcocert.github.io/JAlcocerT/creating-a-generative-bi-solution/)
from the data side.

---

## Lessons From Building IoT in Public

1. **Start with one sensor and one MQTT topic.** Everything else stacks on
   that loop.
2. **The derived metric is the product.** VPD, not humidity.
3. **Power decides the design.** Battery vs solar vs mains changes the board,
   the firmware and how often you can sample.
4. **Let agents do the flashing.** `arduino-cli` scripted by an agent beat any
   IDE workflow I had.
5. **Field-test like you're leaving on a trip.** Because you will.

---

## FAQ

### What's the cheapest way to start with IoT?

Your phone. [PhyPhox](https://jalcocert.github.io/JAlcocerT/blog/tinker-phyphox/)
exposes its sensors, and you can analyse the data in Python before buying any
hardware. After that, a Pico W and a DHT22.

### Do I need the cloud for home IoT?

No. Everything here runs locally: Mosquitto or EMQX for MQTT, Home Assistant,
TimescaleDB, and Zigbee through Zigbee2MQTT.

### Which sensors should I buy first?

The [sensors post](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/) has
the BoM I'd have wanted years ago: a DHT22 for air, an MLX90614 for surfaces,
capacitive soil sensors, and a solar panel with a TP4056 for outdoor nodes.

---

## Go Deeper

**[Build Your Own IoT Stack](https://ebooks.jalcocertech.com/books/iot/)** is
the free ebook version of all of the above, in build order: board, sensors,
firmware, radios, MQTT, edge logic, PCBs, Grafana, Home Assistant and local
LLMs.

**Next in the series (22 January):** the data side, from SQL to generative
BI.

Want an IoT setup like this for a home, a greenhouse or a building? [Book a
call](https://cal.com/jalcocertech/consulting).