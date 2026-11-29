---
title: "The Systems Playbook: From Sensor to Business"
date: 2027-01-01T09:00:00+01:00
draft: false
tags: ["Consolidation 2027","Systems Thinking","Hardware","IoT","Data","Business"]
description: 'A map of 400+ posts since 2020: hardware, IoT, data and business, connected through real projects.'
url: 'systems-playbook-pcb-to-product'
---

**TL;DR**

There's nothing new here. 

This post connects what's already on this blog
(**hardware → IoT → data → business**) through the projects where those
pieces actually met. Each section points to the posts and free ebooks that go
deep.

*Part 1 of the January 2027 consolidation series, one post every Friday: [hardware](https://jalcocert.github.io/JAlcocerT/hardware-engineering-projects-built-in-public/) (8 Jan), [IoT](https://jalcocert.github.io/JAlcocerT/diy-iot-projects-built-in-public/) (15 Jan), [data](https://jalcocert.github.io/JAlcocerT/data-analytics-built-in-public/) (22 Jan) and [business](https://jalcocert.github.io/JAlcocerT/solopreneur-tech-business-built-in-public/) (29 Jan).*

**Intro**

Since 2020 this blog has collected 400+ posts. Read one at a time, they look
like separate hobbies: a drone, some tomatoes, an engine simulator, a lead
scraper.

They aren't. Most real projects cross all four layers, and the hard problems
tend to sit where one layer hands over to the next.

---

## One Project Through Every Layer: The Plant Monitor

The project that touched the most layers started with [planting
tomatoes](https://jalcocert.github.io/JAlcocerT/plants-101/) and grew into
[IoT x Plants](https://jalcocert.github.io/JAlcocerT/plants-102-and-iot/).

**Hardware.** A DHT22 for air temperature and humidity, an MLX90614 for
non-contact leaf temperature, and capacitive soil sensors. Outdoors the node
needs power, so a solar panel, a TP4056 charger and 18650 cells come in,
and with them the [battery
physics](https://jalcocert.github.io/JAlcocerT/understanding-batteries/). The
circuit was checked in simulation (PySpice design margins) before buying,
and the last open question was a 3D-printed mount for the panel.

**IoT.** MicroPython on a [Pico W](https://jalcocert.github.io/JAlcocerT/pico-w/)
and an ESP32, later moved to ESPHome, which replaces most of the hand-written
DHT22 + MQTT code. Readings travel over
[MQTT](https://jalcocert.github.io/JAlcocerT/messaging-protocols/).

**Data.** MQTT is only the transport. The readings land in **TimescaleDB** (a
`readings` table turned into a hypertable), and a FastAPI service streams
them out over websockets. The mental model from that post is worth keeping:

> Prometheus wants metrics, Elastic wants documents, TimescaleDB wants rows,
> and MQTT is just the transport.

**The derived metric that matters.** Relative humidity alone misleads in a
greenhouse. **VPD** (vapour pressure deficit) is computed from temperature
and humidity with the Tetens equation. At 70% RH, VPD is about 0.51 kPa at
15 °C and about 1.27 kPa at 30 °C. Same humidity, more than twice the drying
power. The control target is usually 0.8–1.2 kPa.

That's the whole playbook in one build. The sensor choice decides data
quality, the radio and battery decide how often you can sample, the storage
model decides what you can ask, and only a *derived* metric turns raw readings
into a decision.

---

## Layer 1: Hardware, Simulated Before It's Built

**Mechanisms.** The [MBSD
series](https://jalcocert.github.io/JAlcocerT/design-centric-mbsd/) models
mechanical systems as rigid bodies: where each part goes and how fast. For
engine balance, a 2D phasor model is enough. For an
[aircraft](https://jalcocert.github.io/JAlcocerT/aircraft-engine-analysis/),
3D is a must: the propeller and crankshaft act as a gyroscope, coupling
pitch and yaw in ways no 2D plane can hold.

**Materials.** [FEM](https://jalcocert.github.io/JAlcocerT/fem/) asks the
next question: what happens to the material when it gets there? Same bodies,
but motion becomes deformation, and $\mathbf{K}\mathbf{u} = \mathbf{F}$
replaces the equations of motion.

**Making it.** [3D printing](https://jalcocert.github.io/JAlcocerT/3d-printing-101/)
needs only an `.STL` to bring a design into the real world, with a
self-hosted print stack behind it.

**Electronics.** [Enough electronics for a
drone](https://jalcocert.github.io/JAlcocerT/electr-diode/): electronic design
as code, a Betaflight setup, ELRS binding with a RadioMaster Pocket, and the
battery rule that keeps a LiPo alive: land at 3.5 V per cell.

Free ebook: **[Mechanism Analytics: 2D Multibody
Dynamics](https://ebooks.jalcocertech.com/books/mechanism-analytics/)**.

---

## Layer 2: IoT, From First Sensor to a House That Runs Itself

The posts on [sensors](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/),
[the Pico W](https://jalcocert.github.io/JAlcocerT/pico-w/),
[ESP32 + solar](https://jalcocert.github.io/JAlcocerT/esp32-x-solar-x-plants/)
and [messaging
protocols](https://jalcocert.github.io/JAlcocerT/messaging-protocols/) are now
consolidated into one book, in build order: the board, sensors, firmware
that survives months unattended, the radio, MQTT vs RabbitMQ vs Kafka, edge
logic, taking a node from breadboard to a KiCad PCB and a printed enclosure,
then Grafana, Home Assistant and a local LLM on top.

Free ebook: **[Build Your Own IoT
Stack](https://ebooks.jalcocertech.com/books/iot/)**.

---

## Layer 3: Data, From Logs to Questions Anyone Can Ask

**Telemetry.** A [drone's Betaflight blackbox
logs](https://jalcocert.github.io/JAlcocerT/betaflight-dron-telemetry/),
decoded to JSON, feed a PWA that plots each flight. The finding: around
35–40% throttle the quad "coasts" at roughly 14–15 W and ~1,170 eRPM, and
power rises faster than RPM above that. You only see it once the data is
plotted.

**Self-service analytics.** [Plug-and-play
D&A](https://jalcocert.github.io/JAlcocerT/plug-and-play-data-analytics/) puts
an LLM in front of PostgreSQL through LangChain, with a read-only user,
because the model writes SQL but never gets write access.
[Generative BI](https://jalcocert.github.io/JAlcocerT/creating-a-generative-bi-solution/)
goes one step further, to answers with charts, and showed that the
**semantic layer** matters more than the model.

**Delivery.** A [hospital research
team](https://jalcocert.github.io/JAlcocerT/improving-healthcare-analytics/)
whose bottleneck wasn't analysis but shipping. GitHub Actions now builds the
containers, development and production get separate compose files, and
versions are traceable.

**The toolbox.** [Self-hosted data
analytics](https://jalcocert.github.io/JAlcocerT/selfhosting-data-analytics/):
which database clients are really open source, and DevLake vs Delta Lake.

Free ebooks: **[Data & Analytics: Architecture &
Stack](https://ebooks.jalcocertech.com/books/dna/)** and **[Managing Data
Projects](https://ebooks.jalcocertech.com/books/managing-data-projects/)**.

---

## Layer 4: Business, the Same Chain Every Time

Every idea, product or service, runs on one formula, from [How to
(Dis)qualify Business
Opportunities](https://jalcocert.github.io/JAlcocerT/ideas-to-execution/):

$$P \times V \times GM \times OM \times IF \times T$$

Gross margin is the cost of *doing* the work. Operating margin is the cost of
*getting* it. [The SDLC
follow-up](https://jalcocert.github.io/JAlcocerT/ideas-to-execution-via-sdlc/)
adds why EBIT, not EBITDA, tells the truth about efficiency.

And the order matters: **niche → offer → leads**. Get the niche wrong and
the rest collapses. I learned that by [letting my first ten clients
go](https://jalcocert.github.io/JAlcocerT/how-to-get-customers-programmatically/)
before I had found the right avatar, then rebuilt sourcing as code: an
Apify crawler, then enrichment with Firecrawl + BAML + an LLM. Disqualifying
is what makes the money.

Free ebook: **[AI Business: The
BoilerPlate](https://ebooks.jalcocertech.com/books/ai-business/)**, the lead
engine behind all of this, on Cloudflare's free tier with a self-hosted exit.

---

## Conclusions

Four layers, and the same pattern every time:

1. **Measure the right thing.** DHT22 vs MLX90614, RH vs VPD.
2. **Respect the hand-offs.** Battery limits sampling, storage limits
   questions, semantics limit what an LLM can answer.
3. **Derive the decision metric.** VPD, watts per throttle band, operating
   margin.
4. **Ship it so others can use it.** CI/CD, a PWA, a book.

The posts are the raw material. The [free
ebooks](https://ebooks.jalcocertech.com) are the organised version.

Want this applied to your own system? [Book a
call](https://cal.com/jalcocertech/consulting).
