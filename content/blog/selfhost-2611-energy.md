---
title: "Energy around a SelfHosted environment"
date: 2026-11-12
draft: false
tags: ["PV vs SAHP vs HVAC","Shelly x INA226","Tech Talk","SCADA","SONOFF TRVZB"]
description: 'Its happening'
url: 'selfhosting-energy-monitoring'
math: true
---

**TL;DR**

Ive connected a Shelly and a TRVZB to home and my iot dashboard.

---

**Intro**

* Why Im writting this post: *Bc you can do cool stuff with batteries, a tappo and some sensor bring data, you might want to bring sense to a bluetti or custom 18650 packs with BMS...*
* What Ive learnt with it: *Ive consolidated my [energy data points](#energy-data-points), got inspired with a [HVAC CFD simulation](#hvac-cfd) and documented my [energetic KPI](#w-per-m3-per-k)*


https://www.youtube.com/@QuantumMakers


{{< youtube "UjD94SGqIdM" >}}

<!-- 
https://www.youtube.com/shorts/UjD94SGqIdM 
-->



## Home Energy

By inspecting your monthly utility bills you can get some interesting numbers: *aka [energy consumption data points](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/#energy-consumption-data-points)*

The big snapshots: ~100/125 kwh monthly consumption *with 300 kwh peaks if you live in south europe*

Some more details:

* HomeLab + Router ~30w constantly, so ~20kwh a month
* Fridge ~500 wh/day
* Dish washer ~800wh per run
* Washing machine *depends heavily on the mode you choose*
* Work setups: 33w and ~100w
* Air frier makes you fires for 500 wh for a delicious spanish omelette

To keep it simple with a chart:

```mermaid
pie title Monthly Electricity (Kwh)
    "Kitchen & Major Appliances (Fridge, Cooking, Dishwasher)" : 37.80
    "Laptops & Monitors" : 8
    "Kettle & Coffee" : 5
    "Homelab & Cable Modem / Wi-Fi" : 20
    "Washing Machine & Laundry" : 10
    "Lighting & Electronics Standby" : 9.45
    "Other / Occasional Loads" : 6.30
```

### Shelly 

But what if you want real time [electrical energy data](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/#energy) for your house?

To get more granular data: *you can measure your home consumption*.

This also helps to understand your **daily consumption patterns** if you are wondering about a [solar](#solar) and/or [battery](#batteries) setup.

> Time matters :)

Shelly has been [adquired recently by SE](https://corporate.shelly.com/en/news/shelly-group-has-entered-into-an-investment-agreement-with-schneider-electric-on-the-intended-voluntary-public-takeover)

Despite the Shelly smart control app being cool, i didnt need it to get the data at any step.

The shelly has an esp32 inside, which when connected to the network provides a web server so that you input there your home wifi creds.

It also allows via blueetooth and lan cable.

From the portal, you can get the mqtt creds on the top right side.

Oh and also update the firmware.

Once the **wifi connection details** are provided, the local network dissapears and you wont need any more the `192.168.33.1`.

While i was installing the shelly, i disconnected the main power at home.

Luckily, i got the bluetti acting as UPS/SAI [battery](#batteries) keeping alive the homelab and CM (at ~30w the Ah would last around ~5h???)

## Batteries

Not as energy packed as gasoline, yet definitely more than [pumping](https://github.com/JAlcocerT/poc/tree/main/physics-electronics/bucks) energy up an olimpic pool at 20m and yet pretty useful.

A **2,000 Wh (2 kWh)**—which aligns with modern portable power stations (e.g., a 2 kWh LiFePO4 battery commonly weighs around 19–22 kg)—the water requirement scales by a factor of 10.

You would need roughly **52,400 kg (52.4 metric tons)** of water at real-world efficiency to match it.

{{% details title="Step-by-Step Breakdown 🚀" closed="true" %}}

**1. Energy to Match (2 kWh):**

$$E = 2{,}000\text{ W} \times 3{,}600\text{ s} = 7{,}200{,}000\text{ J (7.2 MJ)}$$

**2. Potential Energy of Water at 20 m:**

$$E_p = m \cdot g \cdot h = 1\text{ kg} \times 9.81\text{ m/s}^2 \times 20\text{ m} \approx 196.2\text{ J/kg}$$

**3. Theoretical Mass (100% Efficiency):**

$$m_{\text{theoretical}} = \frac{7{,}200{,}000\text{ J}}{196.2\text{ J/kg}} \approx 36{,}700\text{ kg}$$

**4. Real-World Water Needed ($\sim 70\%$ Water-to-Wire Efficiency):**

$$m_{\text{real}} = \frac{36{,}700\text{ kg}}{0.70} \approx \mathbf{52{,}400\text{ kg}}$$

---

**Physical Scale**

* **Volume:** **$52.4\text{ m}^3$** (52,400 liters, or ~13,850 gallons).
* **Pool Size:** A full-sized residential swimming pool (e.g., $8\text{ m} \times 4\text{ m} \times 1.6\text{ m}$ deep).
* **Weight Ratio:** A **$19\text{ kg}$** battery replaces over **$52{,}000\text{ kg}$** of water perched atop a 20-meter tower (about a 6-story building).

Gravity stores very little energy per kilogram compared to chemical bonds—electrochemical batteries are roughly **2,700 times more mass-efficient** than a 20-meter water head.

You would need **around 1 liter of gasoline** (roughly 0.8 to 1.1 liters) to produce that same 2,000 Wh (2 kWh) of electricity.

Step-by-Step Breakdown

**1. Energy Contained in Gasoline:**

* 1 liter of gasoline holds about **32 to 34 MJ (megajoules)** of chemical potential energy, which equals roughly **9 to 9.5 kWh** of raw thermal energy.

**2. Generator Efficiency (Carnot Strikes Back!):** Unlike the hydro turbine, a gasoline generator **is** a heat engine, so the thermodynamic limits we discussed earlier directly apply:

* Small four-stroke engines have a thermal efficiency of only about **25% to 30%**.
* The alternator and inverter convert mechanical motion into clean electricity at about **80% to 90%** efficiency.
* **Overall "fuel-to-electricity" efficiency:** Typically **20% to 25%** under decent load.

**3. Fuel Required for 2 kWh:**

$$\text{Electrical output per liter} \approx 9.2\text{ kWh} \times 0.22 \approx \mathbf{2.0\text{ kWh per liter}}$$

$$\text{Fuel needed} = \frac{2\text{ kWh}}{2.0\text{ kWh/L}} \approx \mathbf{1.0\text{ liter}}$$

*(In practice, running a small inverter generator delivering 2 kW of power burns around **0.9 to 1.1 liters per hour**.)*

{{% /details %}}

Delivering 2 kWh of Usable Electricity

| Storage Method | Weight / Volume Needed | Form of Energy | Practical Efficiency |
| --- | --- | --- | --- |
| **Gasoline** | **~0.75 kg** (~1 liter) | Chemical (covalent bonds) | ~20% – 25% (heat engine losses) |
| **LiFePO4 Battery** | **~19 kg** (shoebox size) | Electrochemical | ~90% – 95% round-trip |
| **Water at 20 m Head** | **~52,400 kg** (52,400 liters / whole pool) | Gravitational potential | ~70% water-to-wire |

Chemical bonds pack an immense amount of energy into tiny masses. 

Even after wasting 75% to 80% of its energy as heat and exhaust, a single bottle of gasoline still easily matches 52 metric tons of elevated water.

{{< callout type="info" >}}
I got to know an interesting option to to overdimension the setup and make ROI absurd
{{< /callout >}}

{{% details title="How about 3kwh and 2kwh for 2k? 🚀" closed="true" %}}

Lately I got to know that there are [plug n play batteries](https://www.youtube.com/watch?v=H-wlO5_l9K4) of ~ for ~

You can plug up to x4 panels to them and connect them to any socket at home to roll

In theory paired with the shelly the system would know when to feed or not energy to the outer network.

{{% /details %}}

### Bluetti

The bluetti setup as SAI/UPS have saved me from some energy cuts affecting my modem and my x300 homelab.

It **stores 18Ah** and i can plug solar panels with open circuit voltage of up to 28V.

For bigger more efficient panels, you'd need panels with 48V

> This one will provide enough power for a one day WFH without power for your router and laptop

#### 1s 18650 x TP

Coming from [this post](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/#esp32-power-consumption-tweaks).

I used [initially this setup](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-setups/1s/esp32_panel_dht_pump_1s_shield.json) to measure T/H via esp32 deep sleep and mqtt

```sh
cd ./data1tb/services/iot-dashboard-v2/data/readings.sqlite
```

{{< callout type="info" >}}
First try ~78h (18 oct 7pm 22 oct 2am), after the second try with same firmware/script got ~52h (22 Oct 3pm to 24th 7pm) and the 3rd one made ~72h
{{< /callout >}}

But 5h a day it was active, so i swapped it to 1 min awake and 29 min asleep and expected to get ~7days

I changed `esp32_panel_dht_pump_winter.ino` [here](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-setups/esp32_panel_dht_pump_winter.ino) so the onboard blue LED stays dark from 22:00 to 08:00, and flashed it. 

What changes at night:
- No Wi-Fi or MQTT connect blinks.
- No heartbeat and no fast blink while the pump runs.
- The connect blinks are skipped entirely, so the board also doesn't sit through their delays.

Exception: *right after a power-on, before the board has the time from the internet, the LED blinks normally*.

That way you can still see Wi-Fi problems when you plug it in or flash it.

> `http://192.168.1.2:3038/`

```mermaid
pie title ESP32 Energy
         "Active" : 77
         "Sleep" : 22
         "VoltageDivider" : 1
```

I made some [tweaks to the script](https://github.com/JAlcocerT/poc/tree/main/iot-dashboard-v2/z-setups) to make the esp32 last longer [during winter time](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-setups/esp32_panel_dht_pump_winter.ino):

I had to [reupload the script](https://github.com/JAlcocerT/poc/tree/main/iot-dashboard-v2/z-setups/1s) after changing my router

{{< callout type="info" >}}
After simulating the sun you can gather, you might consider [a 1s2p](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/#1s2p-5v) setup to accomodate further cloudy days
{{< /callout >}}

Remember that for series setups like: 3s 18650 x BMS x PWM, the BMS is required to manage the voltage of each individual cell

When you have them in paralel, you dont need one as they are all independetly and can be simply charge until their max voltage 

> You can apply any of those setups for your automatic watering setup

Just consider that it will have enough voltage for your pump/motor and that it will have enough energy capacity to resist the load any given number of days you design for

---

## Solar

If you just got potential, its time for you to **make power**:

Some ppl have already wondered [if solar was worth it](https://blog.ktz.me/was-solar-worth-it/): tldr it was a ~6% ROI with a massive installation for 2000kwh/month, compared with a 4kwh battery + 2kw solar *+ thermal battery for water + aerothermia*

> I say massive, bc [the cupra EV](#energy-data-points) I rented sometime back, was doing 1630km with 211kwh of energy - 12.9kwh per 100km - or ~24 days of a 500wh/day fridge :)

> > As im doing less than 150kwh/month, I can really imagine how big the aerothermia for the heating/cooling would have to be, nor the places I could go for 1750kwh=13600km A MONTH 🤯

While tinkering during summer with solar, there were few interesting concepts:

{{< callout type="info" >}}
See [a panel I-V](https://github.com/JAlcocerT/poc/tree/main/physics-electronics/solar-panel) with the esp32
{{< /callout >}}

1. MPPT vs PWM

{{< callout type="info" >}}
See [a panel I-V](https://github.com/JAlcocerT/poc/tree/main/physics-electronics/solar-panel) with the esp32
{{< /callout >}}

2. Charging via CC-CV

{{< callout type="info" >}}
MPPT chooses the panel point, but [CC/CV charges the battery safely](https://github.com/JAlcocerT/poc/tree/main/physics-electronics/cc-cv-cn3722) with the esp32
{{< /callout >}}

3. Measuring solar W with INA

```sh
flatpak uninstall --unused
```

### Modelling sun rays

I started the experiments earlier [this year](https://youtube.com/shorts/cHIPjAG2dkk) around [blender](https://jalcocert.github.io/JAlcocerT/using-blender-with-ai/) and my [initial insulation experiment](https://jalcocert.github.io/JAlcocerT/data-driven-insulation-evaluation/)

Last time i left it at [building geo PL](https://github.com/JAlcocerT/poc/tree/main/building-geo-pl/renders) that was considering the OSM buildings.

### House 2D to 3D

Ive covered recently few projects that help with house design: [house planner](https://fossengineer.com/selfhosting-house-planner-floor-plan-3d/), 

1. [House Planner](https://fossengineer.com/selfhosting-house-planner-floor-plan-3d/) — best match. It works with true-scale 2D floor plans, 3D previews, rooms, plot/site context, utilities, underfloor heating, estimates, and versions. Use this first to test layout options.

2. [CADCraft](https://fossengineer.com/cadcraft-rust-autocad-alternative/) — useful if your architect can provide DXF/DWG files. It is focused on 2D drafting, layers, dimensions, snaps, hatches, and technical drawings.

3. BIMCraft post (fossengineerpapermod/content/posts/bimcraft-post.md) — useful for developing the plans into a structured building model with walls, doors, windows, rooms, levels, MEP, schedules, and IFC. However, it is early-stage and dated December 2026, so it is future-dated relative to today.

4. [FreeCAD](https://fossengineer.com/selfhosting-freecad/) post — useful for parametric architectural details, custom furniture, stairs, cabinetry, and technical components, but less convenient for quickly planning an entire house.

5. [Blender](https://fossengineer.com/selfhosting-blender/) post (fossengineerpapermod/content/posts/blender-post.md) — useful after the layout is fixed, for interior visualization, materials, lighting, and realistic walkthroughs.

> Architect 2D plan → House Planner → CADCraft/BIMCraft → Blender

> > Having in mind geo tools like [blenderGIS](https://jalcocert.github.io/JAlcocerT/geo-data-analytics/#blender-x-gis) or RustGIS can be helpful!

#### What to do with excess sun energy?

An [AC](https://jalcocert.github.io/JAlcocerT/data-driven-insulation-evaluation/#which-ac-is-enough-for-my-house)/heat pump?

Charge an electric motorbike?

Heat water and storage it for consumption?

You can charge your fpv batteries, like the 4s ovonic I got of 1300mah aka 19.2wh

---

## Conclusions

Starting with some ppl that inspired like `https://github.com/gsampallo/mqtt_valvula` or `https://www.randomgarage.com/2018/12/raspberry-pi-automated-irrigation-system.html` Ive put together sth nice around home data and the automatic garden watering.

It seems that calling dashboard to such project is an understatement.

And it actually makes sense.

In facts, such systems are a **self-hosted SCADA** (one of [PLC](https://en.wikipedia.org/wiki/Programmable_logic_controller)).

{{< cards >}}
  {{< card link="https://ebooks.jalcocertech.com" title="Free Knowledge ↗" icon="book-open" >}}
  {{< card link="https://consulting.jalcocertech.com" title="Paid Consulting ↗" icon="user" >}}
{{< /cards >}}

If you have a distribution list, having such [energy solution waiting list](https://github.com/JAlcocerT/poc/tree/main/genbi-energy-solutions/waitlist) can make sense.

But creating a free lead magnet that provides value is just a very low hanging fruit today to not do it.

Imagine solving a real pain point: *how much I need to spend and what will be the ROI in my region?*

### Energy Lead Magnet

Ive upgraded recently the carto as it required an API:

> https://go-solar.pages.dev/

Anyways, im consolidating now all learnings around solar of the year: *including iot, batteries and what not*

### Tech Talk

Using [these brand assets](https://github.com/JAlcocerT/poc/tree/main/zzz-outbound) Ive put together one more [talk](https://consulting.jalcocertech.com/talks/)

### Blackout Prep work

Or interesting stuff you can tinker with for the price of the latest iphone

1. Get to know your [consumptions data](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/#energy-consumption-data-points).

Not just the totals and avg per day

But the actual consumption pattern (TIME matters!)

> For this, Ive used the Shelly Pro EM-50A

2. Think about plan B's: batteries are a thing and having the CM and homelab with [the bluetti as USP](https://jalcocert.github.io/JAlcocerT/understanding-batteries/#bluetti) is a nice first step to avoid micro-cuts and keep with your WFH setup without interruptions

> When the `18Ah=288Wh` are short for your 3/4kwh daily consumption, you can think about some battery+micro-inverters to which you can plug and play some solar panels

3. Gain awareness of other energies that you are using at home, like [heating water for radiators](#sonoff-trvzb) in winter, for which you can make some automations around devices like the Sonoff `https://www.zigbee2mqtt.io/devices/TRVZB.html`

![alt text](/blog_img/data-experiments/iot-dashboard-v2-trvzb.png)

At `http://192.168.1.2:3038/?tab=heating`you can notice the **histeresis cycles** going :)

I got heating 26% of the time (6h/24h) moving between 23 and 22C

actually after switching off the sensor keeps going up to ~23.5C, that peaks is reached in ~15min

Most heating episodes are ~26-30 min and the cool down ~80min, so the going down from 23.5 to 22C is in 60min

4. Collecting rain water and being aware on how to process it for consumption is another topic and a nice *Capex vs Opex* talk :)


### HomeLab Updates 1126

Coming from [the last post](https://jalcocert.github.io/JAlcocerT/selfhosted-tts/#homelab-updates-1026), ive done some clean up and [upgraded the security](https://jalcocert.github.io/JAlcocerT/selfhosted-tts/#homelab-hardening)!

Ive also kept using my `yt-distill` poc to go through [interesting videos](https://github.com/JAlcocerT/my-logseq-notes/tree/main/distilled-videos/business-hormozi): *just that with local tts/s2t*

```sh
#git clone ./poc/yt-distill #http://localhost:8001/
make up-local
#docker compose --profile local rm -sf llm && docker run --rm -v "$PWD/out:/out" --entrypoint sh yt-distil:latest -c 'rm -f /out/*/video.mp4' && rm -rf models ~/.cache/huggingface/hub/models--unsloth--Qwen3-4B-Instruct-2507-GGUF ~/.cache/huggingface/hub/.locks/models--unsloth--Qwen3-4B-Instruct-2507-GGUF
make clean-media
```

From here, [*destilling* is not the problem](https://github.com/JAlcocerT/jalcocertech-services/blob/master/docs/destilled-ebooks/z-read-books-notes/z-hormozi-curated.md), its just doing.

Ive also put together some [**skills** & scripts](https://github.com/JAlcocerT/poc_webs_magnet/tree/master/.agents/skills/security-audit/scripts) to make the homelab more robust.

{{< callout type="info" >}}
Despite this section being selfhost center, i cant deny the nice tech and building in the edge with cf: *we can get linkshorteners, [git repos](https://github.com/deathbyknowledge/ripgit), mails... to work with cf d1/r2/kv/workers*.
{{< /callout >}}

```sh
#docker builder prune -a
docker image prune -a
docker system df
```

I tried **Gladys** and it has interesting integrations with [tapo](https://jalcocert.github.io/JAlcocerT/tapo-p110-review/), zigbee2mqtt...

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/gladys/" title="Gladys | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/home-assistant/" title="Home Assistant | Docker Config 🐋 ↗" >}}
{{< /cards >}}

But honestly, i just dont care about learning how to use a tool that ,,I'' ve not designed anymore.

Just give me mqtt [with emqx](https://fossengineer.com/selfhosting-emqx/) and ill get a custom dashboard done around all functionality I need.

For travel, i got to know `https://hotelist.com/` which is some kind of...numbeo for hotel ratings?


{{< cards cols="1" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/docs/selfhosting/#homelab-commands" title="HomeLab CLIs | Docs ↗" icon="book-open" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/z-dns-scripts" title="Cloudflare x Porkbun DNS API Scripts ↗" >}}
{{< /cards >}}


* https://jalcocert.github.io/JAlcocerT/selfhosted-apps-oct-2025/#traefik-x-x300-homelab
* https://fossengineer.com/selfhosting-traefik/

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/traefik" title="Traefik | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/tiny-auth" title="Tiny Auth Docker Config 🐋 ↗" >}}
{{< /cards >}}

#### Swapping CMs

I was tired of quite frequently wifi issues with my ISP router and swap it for [my own glinet](https://jalcocert.github.io/JAlcocerT/travel-router-gl-mt3000-review/).

#### Router x VPN

[This](https://jalcocert.github.io/JAlcocerT/selfhosted-tts/#travel-router-as-home-router) worked and I updated my CM to say bye for good to the ISP one.

The travel router, for its purpose, as I didnt want to have it ON all day.

`http://192.168.8.1/#/lanip` - `#/multiwan`

{{< callout type="info" >}}
You can have same SSID for `5g` & `2.4g` as the latter will be needed for the shelly connectivity
{{< /callout >}}

You can also choose which devices' traffic is routed through the VPN, should you want to configure one.

Why not all devices?

Well, some apps, like Disney Plus can complain that you are not were you should be or they somehow realize that you are using a VPN. Probably they have some list of IPs or the [name of typical providers](https://jalcocert.github.io/JAlcocerT/private-dns-with-docker/#proton-for-all).

I can imagine thats sth you can avoid with a VPS and wgeasy.

Also used this chance to improve the DNS setup:

* https://docs.gl-inet.com/router/en/4/features_update/firmware_v4.11/#dns


#### x DNS

Technitium x [Unbound](https://jalcocert.github.io/JAlcocerT/private-dns-with-docker/#unbound-dns) has been interesting in the dell and omarchy.

Ive been wondering to bring the setup to the homelab and use it from the router from each device at home.

Ive tested for few weeks first withing Omarchy, asking codex to add to blacklist strange DNS queries programmaticaly


---

## FAQ


* https://github.com/mortennordbye/homelab
* https://github.com/lfnovo/open-notebook
* https://github.com/Priveetee/TypeType

### Interesting Pi Ideas

1. Pi off grid - Solar panels: ppl do it in `https://www.reddit.com/r/raspberry_pi/comments/2b0ccl/anyone_running_their_pi_off_of_solar_panels/`

2.  RPi [weather station](https://www.youtube.com/watch?v=5JfPzvcm0E8)

<!-- 
https://www.youtube.com/watch?v=5JfPzvcm0E8 
-->

<!-- {{< youtube "5JfPzvcm0E8" >}} -->


[Eigenvalues](https://www.youtube.com/watch?v=05QDX1xBpTE)

### Interesting Edge Tools

1. [Ripgit](https://github.com/deathbyknowledge/ripgit) which you might like if youve seen [forgejo](https://fossengineer.com/selfhosting-forgejo/)

2. For mail you have [mailflare](https://fossengineer.com/selfhosting-mailflare/) and also [tempik](https://fossengineer.com/selfhosting-tempik-cloudflare-temp-mail/). For local testing with docker I liked [mailpit](https://fossengineer.com/selfhosting-mailpit/) `http://localhost:8025/`.

3. If you are BiP'ing with a roadmap: [feedlog](https://fossengineer.com/selfhosting-feedlog/) can be interesting and also allows to be deployed via Docker locally. For a kanban [seeder](https://github.com/danielsyauqi/Seeder) is also cool!

> Having a feedback section + roadmap (kanban) + changelog make sense!

> > A [client board](https://seederpm.xyz/docs/features/client-board/), [client requests](https://seederpm.xyz/docs/features/client-requests/) and [daily planner](https://seederpm.xyz/docs/features/daily-planner/) make so much sense

4. Last year I tinkered a lot with authentication: *Logto, Firebase auth, even with pocketbase BaaS that i managed to combine with streamlit and with astro static sites with some cf workers connection.*

Turns out that all that have been simplified further wuth projects like [cloudflare](https://fossengineer.com/selfhosting-cloudflarebase-firebase-cloudflare/) [base](https://github.com/cloudflarebase/cloudflarebase) which is **the open source firebase for CF** and uses *better-auth* internally.

They [claim to be cheaper](https://cloudflarebase.com/#pricing) than firebase and supabase

{{< cards cols="1" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/pocketbase" title="PocketBase | Config 🐋 ↗" >}}
{{< /cards >}}

5. If you have been crazy building websites without CMS, maybe [monolith](https://github.com/one-ea/Monolith) or [emdash](https://github.com/emdash-cms/emdash) or [emdash](https://github.com/emdash-cms/emdash) inspire you to make a decent `margin-cms`

[EmDash](https://fossengineer.com/selfhosting-emdash-astro-cms/) is what WordPress would look like if you started from scratch with today's tools.

{{% details title="WordPress was built for a different era... 🚀" closed="true" %}}

Running WordPress today means managing PHP alongside JavaScript, layering caches to get acceptable performance, and knowing that 96% of WordPress security vulnerabilities come from plugins.

Built for agents.

EmDash publishes agent skills that teach coding assistants its APIs, a CLI that lets agents manage content and schema programmatically, and a built-in MCP server so AI tools like Claude and ChatGPT can interact with your site directly.

Runs anywhere. 

EmDash uses portable abstractions at every layer -- Kysely for SQL, S3 API for storage -- that work with SQLite, D1, Turso, PostgreSQL, R2, AWS S3, or local files. 

{{% /details %}}

It runs best on Cloudflare, but it's not locked to it.

> multi-platform import (WordPress/Ghost/Hexo/Hugo/Jekyll/Halo)

{{< callout type="warning" >}}
[Emdash](https://fossengineer.com/selfhosting-emdash-astro-cms/) uses `SSR/server` output, monolith uses another SSR/api so that when you edit in CMS its saved to the DB then next refresh loads the new content from the db (inside monolith the db stores .md though) - None of them are SSG with a git based workflow were you edit .md - commit - ci/cd - astro built - static html deploy
{{< /callout >}}

> You can also have a look to: `https://github.com/sveltia/sveltia-cms` or to foldergram


{{< callout type="info" >}}
When portability, static output, rollback and githistory matter just go for a gitbased cms
{{< /callout >}}

### SONOFF TRVZB

A modulating thermostatic valve!

> The installation was really simple, I didnt even need to use the included adapters, as M30×1.5 threads worked out of the box

> > I havent figure out a way to measure this with the same details as the Shelly does

{{< callout type="info" >}}
Dismounting the one was simple, just setting it to warm=5, then turn CCW the M30
{{< /callout >}}


### Energy Data Points

[Recap of Jules](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/#energy-consumption-data-points), no bs, thanks to the Forta and Tappo smart plugs and the Shelly

Household and appliances

- Fridge: ~500 Wh/day ≈ 0.5 kWh/day ≈ 15 kWh/month
- Dishwasher: ~800 Wh/run
- Air fryer: ~500 Wh/run
- Kettle: 0.06 kWh/run; ~5 kWh/month
- Washing machine: 1.13 kWh per 2-hour run
- Washing machine, 40°C: ~0.17–0.56 kWh/run
- Washing machine, 60°C: ~1.1 kWh/run; ~10 kWh/month
- Coffee machine: ~0.01 kWh/run; ~1 kWh/month
- Typical Spanish household: ~100–125 kWh/month, with peaks up to ~300 kWh/month
- Heating example: 4 kWh thermal output per 1 kWh electricity

Computers, servers and electronics

- One laptop while working: ~150 Wh/day
- Two laptops: ~350–400 Wh/day
- Two-laptop Bluetti workflow: ~0.4 kWh/day; ~8–10 kWh/month
- Homelab + router: ~0.65 kWh/day; ~20 kWh/month
- CM + x300 homelab: ~600 Wh/month / 0.6 kWh/month — likely worth checking, as this may be intended as 600 Wh/day
- CM + x300 elsewhere: ~20 kWh/month
- Lenovo X13 measured capacity: 46.15 Wh versus original 54.7 Wh
- 10,000 mAh power bank: ~37 Wh internally; ~31.45 Wh usable at 5 V after conversion losses

Portable batteries and drones

- Bluetti Elite 30 V2: 288 Wh / 18 Ah
- Bluetti usable AC energy: ~245 Wh after inverter losses
- FPV drone battery: 4.18 Wh
- 4S Ovonic FPV battery: 19.2 Wh
- Drone (FPV) energy profile: ~90 W hovering, ~130 W session average, peaks above 1 kW
- Drone estimated cruise energy: ~2.2–3.0 Wh/km
- Portable power station comparison: 2,000 Wh = 2 kWh
- 3–4 kWh/day: mentioned as a larger household energy requirement

Cupra EV rental

- Initial estimate: ~15 kWh/100 km
- Measured trip: 1,630 km using approximately 211 kWh
- Measured efficiency: ~12.9 kWh/100 km
- Energy charged during the trip: ~189 kWh
- Estimated battery capacity: ~62.6 kWh
- Individual charging sessions: 31.02 kWh, 15.81 kWh and 21.58 kWh
- Equivalent: 500 Wh/day fridge for ~24 days ≈ 100 km in the Cupra
- 1,750 kWh equivalent: approximately 13,600 km in the Cupra

Solar, grid and heating

- Typical home consumption example: ~100 kWh/month
- High-consumption example: ~300 kWh/month
- Annual household electricity example: ~1,600 kWh/year
- Solar production for a 3–3.6 kW system: ~3,000–3,500 kWh/year
- Solar production for a 10 kWp system: ~15,000–17,000 kWh/year
- Solar monthly production example: ~1,300–1,600 kWh/month
- Solar + large system example: ~2,000 kWh/month
- Thermal energy example: ~684 kWh thermal in a worst month
- Average thermal energy: ~220 kWh thermal/month
- Generator fuel equivalent: ~9–9.5 kWh chemical energy per litre of gasoline
- Electricity generated from one litre of gasoline: ~2 kWh at ~22% efficiency

EV and fuel comparisons

- Diesel chemical energy: ~10 kWh/litre
- Diesel car comparison: ~60 kWh/100 km in chemical energy
- EV comparison: 13.03 kWh/100 km
- Cupra battery: ~58 kWh usable / ~62 kWh gross, depending on the section

The clearest real-world measurements are probably the fridge (~0.5 kWh/day), homelab (~20 kWh/month), Bluetti (288 Wh), laptop (~150 Wh/day) and Cupra (211 kWh over 1,630 km).

#### W per m3 per K

A really nice KPI to abstract the energetic efficiency of a home is this one:

That replies to: how much power do you need to spend over a certain volume to keep a delta of temperature with the exterior

Nice and simple, isnt it?


### HVAC CFD

https://www.youtube.com/watch?v=2gq0v0pNupA

---

## Related Posts

Foundational engineering and hardware resources:

- [(IoT) Sensors x PCB x Gerber](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/)
- [Embedded x The ESP32 comeback](https://jalcocert.github.io/JAlcocerT/esp32-x-solar-x-plants/)
- [Mechanical Engineering - I still love you](https://jalcocert.github.io/JAlcocerT/mechanical-engineering-cool-stuff/)
- [Whats the right Messaging Protocol for me?](https://jalcocert.github.io/JAlcocerT/messaging-protocols/)