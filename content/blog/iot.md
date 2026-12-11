---
title: "[IoT ebook] Meeting AI. AIoT with a Raspberry Pi."
date: 2026-12-20
draft: false
tags: ["Tinkering IRL","M2M","ADK x TTS"]
description: 'IoT Meets AI via MQTT. The Internet of Tomorrow.'
url: 'iot-and-embeded'
---

**TL;DR:** 

Are you IoT capable or even embedded?


**Intro**

* WHY Im writting this post: 
* What [Ive learnt](#conclusions) with it: *Ive ended*

By the time I was putting together my [last can-do snapshot](https://jalcocert.github.io/JAlcocerT/jalcocertech-services-snapshot/), aka services recap

I put together a list of [OSS tools for physics](https://jalcocert.github.io/JAlcocerT/jalcocertech-services-snapshot/#open-physics):

https://fossengineer.com/pyspice-python-circuit-simulation/

https://fossengineer.com/pcb-zener-kicad/

https://fossengineer.com/selfhosting-velxio-arduino/

https://fossengineer.com/selfhosting-ekuiper/

https://fossengineer.com/selfhosting-emqx/
https://fossengineer.com/selfhosting-esphome/

**TL;DR:** 

Destiling knowledge to ebooks - IoT edition

## Intro

* WHY Im writting this post: *bc this has been the year of `Arduino-CLI`*
* What [Ive learnt](#conclusions) with it: *Ive ended up improving all my published ebooks thanks to this blog and this year projects*

```sh
cd ./poc/iot-dashboard-v2
make db-latest
#make PULSE_MS=3000
```

Ive been recently putting together some ~3year old scripts that I made for the Pi/PicoW/ESP32 with their associated projects

BTW, this is the [last ebook](#conclusions) of [the DIY series](https://jalcocert.github.io/JAlcocerT/interesting-books) that I will be publishing!

### Pi

A raspberry Pi inside a container - https://github.com/ptrsr/pi-ci

> A Raspberry **Pi emulator in a Docker image** that lets developers easily prepare and flash RPi configurations.


### IoT with a RPi4

### IoT with a PicoW

## IoT with Esp32

## IoT with Arduino

## IoT with RISC-V

### **RISC-V open source arquitecture**


{{< details title="Arduino vs RISV and OSS... 📌" closed="true" >}}

**Arduino and Open-Source Principles**

- Arduino's hardware schematics and PCB layouts are open-source.
- The firmware and Arduino IDE are licensed permissively, fostering widespread community modification and distribution.
- This open stance has led to a vast ecosystem of compatible clones, embedded projects, and community innovations.

**RISC-V and Open-Source**

RISC-V, an open instruction set architecture (ISA), is also fully open. 

It was designed to be a free and open standard, allowing anyone to develop compatible chips, tools, and implementations without licensing fees. 

This openness aims to promote innovation and democratize access to processor design, similar to Arduino’s ethos in hardware and firmware.

**Similarities and Differences**

- Both Arduino and RISC-V embody open-source principles, but they operate in different layers of hardware design: **Arduino in microcontroller boards and firmware, RISC-V at the processor architecture level.**

- RISC-V's openness is in the ISA itself, encouraging a broad ecosystem of CPUs and chips, while Arduino’s openness is in the hardware and development tools for embedded devices.

- The recent Qualcomm-Arduino deal may impact Arduino's traditional open-source stance, especially if proprietary chips and closed support ecosystems become more prominent, whereas RISC-V remains fully open by design and community advocacy.

In summary, both Arduino's hardware/software and RISC-V are open-source principles, but with different scopes—Arduino in microcontroller hardware and software, and RISC-V in CPU architecture.

[1](https://www.jeffgeerling.com/blog/2025/qualcomms-buying-arduino-%E2%80%93-what-it-means-makers)

{{< /details >}}

> WIth open hardware, things like https://github.com/mfolejewski/Polanduino happen :)

> >  Polanduino - Arduino from Poland (RP2040 board) 



### Pi Cool Stuff

I keep finding more and more cool things about the Raspberry Pis, like:

* https://pabramsor.com/graphical-interface-for-raspberry-pi-gpio/

```sh
git clone https://github.com/Bardo91/rpi_gpio_gui
#pip install PyQt5 RPi.GPIO
#pip3 install PyQt5 RPi.GPIO

python3 rpi_gpio_gui.py
```

#### Pi and leds

**LEDs**

* https://github.com/awawa-dev/HyperHDR

* https://github.com/appleimperio/docker-hyperhdr

> MIT | Highly optimized open source ambient lighting implementation based on modern digital video and audio stream analysis for Windows, macOS and Linux (x86 and Raspberry Pi / ARM). 

#### M2M

https://www.thingsmobile.com/business/plans/find-the-best-plan

machine 2 machine - m2m

https://www.youtube.com/watch?v=4Fx_3Mt1Ud4


Its been a while since ive been tinkering around [MQTT and messaging protocols](https://jalcocert.github.io/JAlcocerT/messaging-protocols/)

I wont lie, mqtt allow us to achieve interesting things thanks to its pub-sub nature, similar to [the streamr network](https://jalcocert.github.io/JAlcocerT/streamr-network/#comparison-with-mqtt)

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/messaging-protocols/#mqtt" title="MQTT and Messaging Protocols" image="/blog_img/iot/mqttx-desktop.png" subtitle="Tools for MQTT - MQTTx Desktop" >}}
{{< /cards >}}

UpTime Kuma can also **monitor MQTT**:

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/uptime-kuma" title="Uptime Kuma | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/emqx" title="EMQX Docker Config 🐋 ↗" >}}
{{< /cards >}}

{{< cards >}}
  {{< card link="https://github.com/JAlcocerT/IoT" title="Kind of NEW IoT" image="/blog_img/apps/gh-jalcocert.svg" subtitle="IoT Repository for Pi, PicoW and ESP32" >}}
{{< /cards >}}


## Hardware and Projects

A Raspberry Pi [got me started](https://jalcocert.github.io/JAlcocerT/raspberrypi-starting-guide/) all of this back in 2021!

Initially I wrote at Jekyll: https://jalcocert.github.io/RPi/

1. Pushing sensor data to ES via Python
2. Pushing sensor DB18B20 to TimeScale via Python

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/firebat-ak2-plus-minipc-review/" title="Raspberry Pi and IoT 101" image="/blog_img/iot/pis-esp-mlx.jpg" subtitle="SBCs can do many other things!" >}}
{{< /cards >}}

https://jalcocert.github.io/JAlcocerT/microcontrollers-setup-101/

Initially, a low cost (~20$) Solar Panel `CL-0915` which goes up to 15W (5V3A) introduced me to solar:

![Solar Panel](/blog_img/outro/solar-panel.jpg)

```sh
#git clone /IoT
```

#### Micro-Controllers

#### ESP32 IoT Projects

* ESP 32 `https://esp32c3.pinout.xyz/`

> You can do ton of stuff with a ESP32, like building a [drone](https://jalcocert.github.io/JAlcocerT/useful-dron-stuff/):

* https://github.com/Circuit-Digest/ESP-Drone

<!-- 
https://www.youtube.com/watch?v=V_mZsiZcy7s -->

{{< youtube "V_mZsiZcy7s" >}}

#### PicoW IoT Projects

* Raspberry Pico W
  * https://picow.pinout.xyz/

https://jalcocert.github.io/JAlcocerT/pico-w/

![PicoW working with a DHT22](/blog_img/iot/picoW/picow-dht22.png)

{{< cards >}}
  {{< card link="https://jalcocert.github.io/RPi/categories/iot-data-analytics/" title="RPi Related Blog" image="https://jalcocert.github.io/RPi/img/RPi4-DHT22.png" subtitle="Jekyll Blog with posts about IoT" >}}
  {{< card link="https://github.com/JAlcocerT/RPi/tree/main/Z_MicroControllers/RPiPicoW" title="RPi (PicoW Scripts) Repository" image="/blog_img/apps/gh-jalcocert.svg" subtitle="PicoW MicroController Scripts Python Scripts to tinker!" >}}
{{< /cards >}}

{{< cards cols="1" >}}
  {{< card link="https://github.com/JAlcocerT/RPi/tree/main/Z_MicroControllers/RPiPicoW" title="PicoW Micropython Scripts 🐍 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/RPi/tree/main/Z_MicroControllers/RPiPicoW/MLX90614" title="PicoW + MLX906014 🐍 ↗" >}}
{{< /cards >}}


{{< callout type="info" >}}
The [DHT11 is blue](https://jalcocert.github.io/RPi/posts/rpi-iot-dht11-influxdb/), and the [DHT22 is white](https://jalcocert.github.io/RPi/posts/rpi-iot-dht22-ES/)
{{< /callout >}}

{{< cards cols="1" >}}
  {{< card link="https://github.com/JAlcocerT/RPi/blob/main/Z_MicroControllers/RPiPicoW/DHT22" title="PicoW + DHT22 + Print 🐍 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/RPi/tree/main/Z_MicroControllers/RPiPicoW/MQTT-DHT22" title="PicoW + DHT22 + MQTT 🐍 ↗" >}}
{{< /cards >}}

![alt text](/blog_img/iot/picoW/picow-dht22-thonny.png)


### Raspberry Pi IoT Projects

During the summer of 2023 I tinkered with the Pi 4 and some IoT end to end projects that ingested and displayed data in OSS solutions via containers.

#### Python x Elastic Search

Python can push data to Elasticsearch. 

Elasticsearch is a popular open-source search and analytics engine that is often used for storing, searching, and analyzing large volumes of data in real-time. 

It is designed to handle various types of structured and unstructured data, making it useful for a wide range of applications, including log and event data analysis, full-text search, and more.

To push data to Elasticsearch from Python, you can use the official Elasticsearch Python client library, which provides a convenient way to interact with Elasticsearch from your Python code.


{{< details title="DHT - Temp & Humidity with Kibana 📌" closed="true" >}}

[ES Container supports RPi 64](https://hub.docker.com/_/elasticsearch) by default

but thanks to [alinjie](https://github.com/alinjie/elasticsearch-docker-armv7/blob/main/Dockerfile), also ARM32 

> For [Kibana container](https://hub.docker.com/_/kibana/tags?page=7) - See <https://github.com/jamesgarside/kibana-arm>

<!-- <https://www.youtube.com/watch?v=x5A5S0hoyJ0&t=211s> -->

{{< youtube "x5A5S0hoyJ0" >}}


```dockerfile
FROM arm32v7/openjdk:11-jdk

# https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=863199#23
RUN apt update && apt install wget -y
RUN wget -O /tmp/elasticsearch.tar.gz https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.12.1-no-jdk-linux-x86_64.tar.gz
RUN mkdir /usr/share/elasticsearch
RUN tar -xf /tmp/elasticsearch.tar.gz -C /usr/share/elasticsearch --strip-components=1
RUN adduser --disabled-password --gecos '' elastic
RUN chown -R elastic:root /usr/share/elasticsearch && chmod -R 777 /usr/share/elasticsearch
USER elastic
ENV ES_JAVA_HOME=${JAVA_HOME}
EXPOSE 9200 9300
CMD [ "bash", "/usr/share/elasticsearch/bin/elasticsearch" ]

```sh
docker build -t elasticsearch_local .
```


```python
import Adafruit_DHT
import time
from elasticsearch import Elasticsearch

DHT_SENSOR = Adafruit_DHT.DHT11
DHT_PIN = 4

# Configure Elasticsearch connection
es = Elasticsearch(hosts=['http://localhost:9200'])  # Replace with your Elasticsearch host

# Define the index mapping (optional but recommended)
index_name = "sensor_data"  # Replace with your desired index name

mapping = {
    "mappings": {
        "properties": {
            "temperature": {"type": "float"},
            "humidity": {"type": "float"},
            "timestamp": {"type": "date"}
        }
    }
}

# Create the index with the specified mapping
es.indices.create(index=index_name, ignore=400, body=mapping)

print(f"Index '{index_name}' created.")

while True:
    humidity, temperature = Adafruit_DHT.read(DHT_SENSOR, DHT_PIN)
    if humidity is not None and temperature is not None:
        data = {
            "temperature": temperature,
            "humidity": humidity,
            "timestamp": int(time.time()) * 1000  # Elasticsearch expects timestamp in milliseconds
        }

        index_name = "sensor_data"  # Replace with your desired index name
        es.index(index=index_name, body=data)
        print("Data sent to Elasticsearch")
    else:
        print("Sensor failure. Check wiring.")
    time.sleep(3)

```


```dockerfile
# Use an official Python runtime as the base image
FROM python:3.8-slim

# Set the working directory in the container
WORKDIR /app

# Install system-level dependencies
RUN apt-get update && \
    apt-get install -y python3-dev python3-pip libpq-dev gcc && \
    python3 -m pip install --upgrade pip setuptools wheel

# Copy the local code to the container
COPY your_modified_python_script.py /app/

# Install additional dependencies
RUN pip install Adafruit_DHT elasticsearch

# Run the Python script
CMD ["python", "your_modified_python_script.py"]

```

```sh
docker build -t dht_sensor_es .
```

The stack:

```yml
version: '3'
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.15.0
    container_name: elasticsearch_container
    environment:
      - "discovery.type=single-node"
    ports:
      - "9200:9200"
    networks:
      - app_network

  kibana:
    image: docker.elastic.co/kibana/kibana:7.15.0
    container_name: kibana_container
    environment:
      - "ELASTICSEARCH_HOSTS=http://elasticsearch:9200"  # Connect Kibana to Elasticsearch
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
    networks:
      - app_network

  dht_sensor_timescale:
    image: dht_sensor_es # Use your pre-built image name
    container_name: dht_sensor_es_container
    privileged: true  # Run the container in privileged mode (GPIO access)
    depends_on:
      - elasticsearch
    networks:
      - app_network      

networks:
  app_network:

```


{{< /details >}}



#### Py x TimeScaleDB


I made this small projec tiwh the **DS18B20 sensor**

> But it can work also with the DHT11

The DS18B20 can detect: -55 to 125 Celsius

* Connection:
  * Black cable - gnd
  * Red - 3.3 to 5v
  * Yellow - data --> to pin 7
  * It needs a resistor. A 4.7K Ohm Resistor (Colour Code: Yellow Purple Red Gold)
    * or 4.7k/10k resistor between data and 3.3v


* These videos were of great help to me:

  * <https://www.youtube.com/watch?v=wDdJ6stXQi0&t=10s>
  * <https://bigl.es/ds18b20-temperature-sensor-with-python-raspberry-pi/>



**RPi 1-wire must be enabled!!!**

connect the wiring and go to /sys/bus/w1/devices and find the folder with the serial number, then select the w1_slave file

the file should contain a YES in the first line.

The video from ReefSpy helped me a lot with the initial setup :<https://www.youtube.com/watch?v=76CD_waImoA>

And also to get the general idea of the Python code that can be used.

Execute it with: `python3 dsb-read.py`

I also included a Dockerfile, so you can `docker build -t dsb_to_timescale`

There is a Stack ready to run the Python script and push the data to timescale - all in Docker containers:

I have tagged and uploaded it to my DockerHub so that it works with timescaleDB:

```sh
docker tag dsb_to_timescale docker.io/fossengineer/iot:dsb_sensor_to_timescale

docker push docker.io/fossengineer/iot:dsb_sensor_to_timescale
```

> Check it at https://hub.docker.com/repository/docker/fossengineer/iot/general


```sh
docker run -it --rm --network=dsbtimescale_dsb_network postgres psql -h timescaledb_dsb_container -U myuser -d mydb --username=myuser

\l

psql -U myuser -d mydb

\d
```

```sql
SELECT * FROM ds18b20_sensor;
SELECT MAX(temperature) FROM ds18b20_sensor;
SELECT * FROM ds18b20_sensor ORDER BY time DESC LIMIT 1;
```




<!-- 
blackc able - gnd
red - 3.3 to 5v
yellow - data --> to pin 7

It needs a resistor.

A 4.7K Ohm Resistor (Colour Code: Yellow Purple Red Gold)



<https://www.youtube.com/watch?v=wDdJ6stXQi0&t=10s>
<https://bigl.es/ds18b20-temperature-sensor-with-python-raspberry-pi/>

or 4.7k 10k resistor between data and 3.3v

<https://www.youtube.com/watch?v=iqImMHMXRSw>

---

## Conclusions

Have you ever wanted to work in the **IoT industry**?

After this post, you should be closer than before.

Clos**er**, not necessarily close.

There are options to bridge the gaps between current state and future desired state.

Some say that: *price is what you get, value is what you get*

Others: *solo el necio confunde valor y precio*

If you got that:

{{< cards >}}
  {{< card link="https://consulting.jalcocertech.com" title="Consulting Services" image="/blog_img/entrepre/tiersofservice/dwi/selfh-landing-astro-fastapi-bot.png" subtitle="Consulting - Tier of Service" >}}
  {{< card link="https://ebooks.jalcocertech.com" title="DIY via ebooks" image="/blog_img/shipping/dna-1ton-ebook.png" subtitle="Distilled knowledge via web/ooks to enable you to create" >}}
{{< /cards >}}


This got me nothing so far: https://ko-fi.com/s/86175d7928


With this post, I pretend to 

Building on microcontrollers and motor drivers, these core circuits form the backbone of embedded systems, power electronics, and automation.

---

### 1. Buck & Boost Switching Regulators

Linear regulators (like the AMS1117 or 7805) burn off excess voltage as pure heat. Switching converters store energy in inductors and capacitors at high frequencies to step voltage up or down with **85% to 95% efficiency**.

* **Why master it:** Essential for powering an ESP32 efficiently from a high-voltage solar panel, 12V battery, or stepping up a single 18650 cell (3.7V) to 5V/12V.
* **Key concepts:** Duty cycle ($V_{out} = D \times V_{in}$ for Buck), inductor saturation current, diode reverse recovery, and output ripple filtering.

---

### 2. Low-Side and High-Side MOSFET Switches

A simple transistor circuit that lets a 3.3V GPIO pin turn high-current, high-voltage DC loads (LED strips, heaters, solenoids, valves) fully on and off.

* **Low-Side (N-Channel MOSFET):** Switch is between Load and GND. Simple to drive directly from 3.3V logic (using a logic-level MOSFET like the IRLZ44N).
* **High-Side (P-Channel MOSFET):** Switch is between Power and Load. Keeps load grounded at all times, making it safer for automotive or exposed outdoor wiring.
* **Key concepts:** Gate threshold voltage ($V_{GS(th)}$), gate pull-down resistors (to prevent floating triggers), and flyback diodes across inductive loads.

---

### 3. Shunt Resistor & Op-Amp Current Sensing

Microcontrollers only read voltage, not current. To measure how much power a motor, battery, or solar panel draws, place a tiny resistor ($0.01\Omega - 0.1\Omega$) in the current path and amplify the small voltage drop across it.

* **Why master it:** Essential for battery fuel gauges (Coulomb counters), motor stall/jam detection, and solar MPPT (Maximum Power Point Tracking) algorithms.
* **Key concepts:** Differential amplifiers, non-inverting gain ($1 + \frac{R_f}{R_g}$), rail-to-rail op-amps, and high-side dedicated ICs (like the INA219).

---

### 4. Optocoupler / Galvanic Isolation Circuit

Optocouplers transfer electrical signals using a tiny internal LED and phototransistor across an air gap, with no physical electrical connection.

* **Why master it:** Completely isolates the ESP32 from electrical noise, inductive spikes from large motors, ground loops, or high-voltage AC mains.
* **Key concepts:** Current transfer ratio (CTR), input forward current ($I_F$), and noise suppression.

---

### 5. RC Snubber & Flyback Clamp Circuits

When an inductive load (motor, relay coil, solenoid) suddenly turns off, its collapsing magnetic field generates a massive reverse voltage spike (often hundreds of volts) known as inductive kickback.

* **DC Loads:** A **Flyback Diode** (e.g., 1N4007 or Schottky) placed anti-parallel across the coil safely recirculates this energy.
* **AC Loads:** An **RC Snubber** (resistor + capacitor in series) absorbs the transient energy across relay contacts to prevent arc damage and microcontroller lockups.

---

### Summary of Fundamentals

| Circuit | Primary Purpose | Best Application |
| --- | --- | --- |
| **Buck / Boost** | High-efficiency DC voltage conversion | Battery power & Solar systems |
| **MOSFET Switch** | Solid-state power switching | Solenoids, heaters, high-power LEDs |
| **Current Sense + Op-Amp** | Real-time current & power monitoring | Motor stall protection, MPPT trackers |
| **Optocoupler** | Electrical noise & ground isolation | Industrial sensors, AC zero-cross detection |
| **Flyback / RC Snubber** | Inductive spike protection | Protecting transistors & relay contacts |


<!-- 
Expertise:
    MQTT
    CAN Bus
    Sensors: ESP32…
    https://esp32io.com/tutorials/esp32-gps
-->

IOT -> TASMOTA

https://siytek.com/what-is-tasmota-an-introduction-to-the-cloud-free-smart-home/

https://acurast.com/

### From IoT Data to LangChAIn

In this part of the post, we will explores how to use **LangChain with Python** to chat with your database.

{{< callout type="info" >}}
The complete, working code is available in my [data-chat repository](https://github.com/JAlcocerT/Data-Chat/tree/main/LangChain/ChatWithDB).
{{< /callout >}}

Its just about putting everything together.



---

## FAQ

### Languages

1. C/C++
2. MicroPython
3. TinyGo (?)
4. CircuitPython (?)

O.S FreeRTS ??? <https://www.youtube.com/watch?v=5pUY7xVE2gU>




### Sensors

Ive put together a post dedicated to this here.

#### BME680 - Air Quality

#### BME280

Temp Hum and Preassure

I2C

<!-- <https://www.youtube.com/watch?v=GQOqvvei5Do> -->

{{< youtube "GQOqvvei5Do" >}}


#### DHT22 Pico

A temperature and humidity sensor.

{{< youtube "eNF3X3D0cH4" >}}

<!-- 
https://www.youtube.com/watch?v=eNF3X3D0cH4 -->

* https://github.com/neeraj95575/Temperature-sensor-connect-to-raspberry-pi-pico


#### MPU6050

There are many 3-axis accelerometers that you can use with the Raspberry Pi Pico.

MPU-6050: is a popular and versatile accelerometer that is also compatible with the Raspberry Pi Pico.

It has a wide range of features, including a built-in gyroscope.


This video from **biblioman09** was useful to me:
<!-- 
<https://www.youtube.com/watch?v=JXyHuZyqjxU> -->

{{< youtube "JXyHuZyqjxU" >}}


#### KY-008

Laser Transmitter Module Overview

- **Remote Signaling**: Use the laser to send signals to a receiver module for remote controls or presence detection.
- **Line Following**: Implement in robots to follow a laser-drawn path.
- **Distance Measurement**: Measure distances by timing the laser reflection from objects.
- **Obstacle Avoidance**: Detect and navigate around obstacles using the laser.
- **Security Systems**: Set up alarms that trigger if the laser path is interrupted.

Usage Considerations:

- **Safety**: The laser can harm eyes; avoid direct exposure.
- **Environment**: Operate in dim environments to minimize interference from sunlight or other bright lights.
- **Alignment**: Ensure the path of the laser beam is clear of obstructions.
- **Adjustability**: Modify beam intensity using the onboard resistor.

Connecting KY-008 to Raspberry Pi Pico

- **Power Requirements**: KY-008 operates with 5V, compatible with Pico’s 5V output.
- **Connection**:
  - `VCC` on KY-008 to `5V` on Pico
  - `GND` on KY-008 to `GND` on Pico


<https://www.youtube.com/watch?v=KX_-MPOJNXY>


The KY-008 is a laser transmitter module emitting a red laser beam, suitable for various projects.

**Applications:**

* **Remote Signaling:** Transmit signals to a receiver for remote control or object detection.
* **Line Following:** Guide robots along a laser beam path.
* **Distance Measurement:** Calculate distance based on laser reflection time.
* **Obstacle Avoidance:** Detect and avoid obstacles using the laser beam.
* **Security System:** Trigger alarms upon laser beam interruption.

**Important Considerations:**

* **Safety:** The laser beam is harmful to eyes; use with caution.
* **Straight Line:** The beam travels in a straight line, requiring clear paths.
* **Light Interference:** Sunlight and bright lights can affect the beam. Use in darker environments.
* **Brightness Adjustment:** The resistor on the module allows for dimming.

**Raspberry Pi Pico Compatibility:**

* The KY-008 can be used with the Raspberry Pi Pico.
* Connect VCC of the laser module to the 5V pin of the Pico.
* Connect GND of the laser module to the GND pin of the Pico.
* Software control is possible, with numerous online tutorials available.
* **Safety Reminder:** Always avoid pointing the laser directly at eyes.



### Protocols


#### I2C

I2C (Inter-Integrated Circuit), pronounced "I-squared-C", is a synchronous, multi-master, multi-slave, packet-switched, single-ended, serial communication bus invented by Philips Semiconductor (now NXP Semiconductors). 

{{< callout type="warning" >}}
Mind the difference with UART and canbus!
{{< /callout >}}

It is widely used for attaching lower-speed peripheral ICs to processors and microcontrollers in short-distance, intra-board communication.

The main features of the I2C protocol include:

Multi-Master and Multi-Slave: I2C supports multiple masters and multiple slaves communication. 

This means more than one master can communicate with slaves on the bus, and a single master can communicate with multiple slaves.

Two-Wire Communication: I2C uses only two bidirectional open-drain lines, Serial Data Line (SDA) and Serial Clock Line (SCL), pulled up with resistors. Typical voltages used are +5 V or +3.3 V although systems with other voltages are permitted.

Address Frame: Every device hooked up to the I2C bus has a unique address. The master device sends this address to initiate communication with a particular slave device.

Synchronous: Synchronization is achieved through the clock signal. The device that generates the clock signal is called the bus master, and devices that follow the clock signal are called slaves.

Speed: Standard I2C devices operate up to 100Kbps. There are also faster modes supporting higher speeds: Fast mode (up to 400Kbps), Fast mode plus (up to 1Mbps), and High-speed mode (up to 3.4Mbps).

Arbitration and Collision: As I2C supports multi-master systems, there may be cases where two masters initiate communication at the same time. I2C has in-built arbitration to handle such scenarios.

Acknowledge Mechanism: After sending out 8 bits, the transmitting device releases the SDA line and waits for the receiver to pull the line low (ACK). If the receiving device leaves the line high (NAK), the transmitting device knows something went wrong.

Applications of I2C include temperature, humidity and light sensors, digital potentiometers, digital compasses, expansion IOs, EEPROMs, ADC/DACs, clock/timers, as well as controlling other circuits or devices, such as OLED displays, among others.

The I2C protocol's simplicity and flexibility have made it a popular choice among designers and engineers for short distance, intra-board communication.

## GPS RPi IoT Project - GPS Data (VK-162) with Apache Superset

* <https://www.youtube.com/watch?v=Z7cJ59sixpk&t=197s>
<https://www.youtube.com/watch?v=3ysOqliO6F8>

### ToDo list

- [ ] Job Done!
  + [ ] Setup BI - Superset
  + [ ] Hardware Checks
  + [ ] Connecting everything

<https://www.youtube.com/watch?v=Z7cJ59sixpk>

### Apache Superset Setup

Apache Superset is a [Free BI Web Tool](https://superset.apache.org/docs/intro/) that we can [use with our RPi projects locally](https://superset.apache.org/docs/installation/installing-superset-using-docker-compose/).


```sh
git clone https://github.com/apache/superset.git
cd superset

docker compose -f docker-compose-non-dev.yml up -d

#git checkout 3.0.0
#TAG=3.0.0 docker compose -f docker-compose-non-dev.yml up
```

Then, just use Superset with its UI at: `http://localhost:8088/login/`

<!-- ![Desktop View](/img/superset-working.png){: width="972" height="589" }
_DHT22 connection to a Raspberry Pi 4_ -->

*Default credentials are: admin/admin*

- [ ] Job Done!
  + [x] Setup BI - Superset
  + [ ] Hardware Checks
  + [ ] Connecting everything

#### Apache Supserset DS's and API

* Data Sources: <https://superset.apache.org/docs/databases/db-connection-ui>
* API info: <https://superset.apache.org/docs/api>



## IoT - LangChain x PGsql

This is coming up as some shape of tech talk this year.

And will be using a db2rest setup finally, to avoid the complexities of pulling life data from pgsql to a slidev component

```sh
git clone https://github.com/JAlcocerT/selfhosted-landing
cd y2026-tech-talks/4-baml-db-insights
```

### What it is esp home

https://github.com/espressif/esptool

## What it is tasmota

https://github.com/arendst/Tasmota

https://github.com/tasmota/tasmotizer

## Interesting Videos for Ideas

1. https://www.youtube.com/@robojax/videos

[Building H-Bridge Motor driver](https://www.youtube.com/watch?v=6ugrL5ziPn8) using TIP120 TIP125 full PCB Design with Arduino - Robojax #392 

ESP32 Tutorial 49 -[ Control DC Motor Over The internet](https://www.youtube.com/watch?v=OUgyPXNYg3g) using Adafruit IoT | SunFounder's ESP32 kit 

 2. ResinChem Tech - https://www.youtube.com/watch?v=xFfxWB_TQwE

## IoT vs EMbeded

---

## Related Posts

Foundational engineering and hardware resources:

- [(IoT) Sensors x PCB x Gerber](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/)
- [Embedded x The ESP32 comeback](https://jalcocert.github.io/JAlcocerT/esp32-x-solar-x-plants/)
- [Mechanical Engineering - I still love you](https://jalcocert.github.io/JAlcocerT/mechanical-engineering-cool-stuff/)
- [Whats the right Messaging Protocol for me?](https://jalcocert.github.io/JAlcocerT/messaging-protocols/)


---

## Related Posts

Foundational engineering and hardware resources:

- [(IoT) Sensors x PCB x Gerber](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/)
- [Embedded x The ESP32 comeback](https://jalcocert.github.io/JAlcocerT/esp32-x-solar-x-plants/)
- [Mechanical Engineering - I still love you](https://jalcocert.github.io/JAlcocerT/mechanical-engineering-cool-stuff/)
- [Whats the right Messaging Protocol for me?](https://jalcocert.github.io/JAlcocerT/messaging-protocols/)
