---
title: "Vacations with Python + ADK"
date: 2026-06-02T09:20:21+01:00
draft: false
tags: ["PyVacations","NomadList","Numbeo","Trip-Planner x Weather","Costs of Living"]
summary: 'Where am I going next? Vibe Planning and scrapped wisdom of crowds.'
url: 'py-vacations'
math: true
---

**Tl;DR**

New additions for the [technology for Trips stack](https://jalcocert.github.io/JAlcocerT/tech-for-a-trip/)

**Intro**

You should probably know the WHY you are going somewhere first.

This will just reply to the where/how.

[AI] Vacation Planning - Recommendations, Costs, Weather

Python App to explore vacAItion destination. 

LLMs ❤️ Data. 

While exploring Agents (ADK).

Following the TripPlanner, I thought that bringing cost of living data was a good idea.

{{< cards cols="1" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/trip-planner" title="Trip Planner Selfhostable Trip Planner | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Trip-Planner" title="Trip-Planner Repo ↗" >}}
{{< /cards >}}

For the cost of living data, we can take online info...

Because weather and cost is all that matter, right?

> This one goes for these people that claim to love Asia, without *ever* explainin' why :)

* `https://wanderlog.com/`
* `https://selfh.st/apps/?search=trip`

VPNs like: tailscale, wireguard do the trick while travelling

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/tech-for-a-trip/" title="Tech for a Trip" image="/blog_img/hardware/travel-pakc.jpg" subtitle="Software for trips far from home" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/geo-maps-and-data/" title="GPX and routes with Wanderer" image="/blog_img/selfh/umbrel-os/wanderer-gpx.png" subtitle="Using umbrelOS and testing wanderer GPX" >}}
{{< /cards >}}

<!--
![Wanderer supports creating routes and GPX](/blog_img/selfh/umbrel-os/wanderer-gpx.png)-->
For the container setup:

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/blob/main/reitti/" title="Reitti | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/blob/main/wanderer/" title="Wanderer | Docker Config 🐋 ↗" >}}
{{< /cards >}}

[Reitti](https://github.com/dedicatedcode/reitti) can be integrated [with Immich](https://fossengineer.com/selfhosting-immich/) btw

For simple static pages, Playwright is usually overkill. 

Prefer fetch, curl, cheerio, BeautifulSoup, or an API if available. 

Use Playwright when browser behavior matters.

Be careful with `robots.txt`, site terms, rate limits, login-protected content, personal data, and aggressive parallel scraping.

Scraping with a browser is heavier and easier to  get blocked if you hit a site hard.

* https://github.com/dawarich-app/atlas

> Your favorite offline self-hostable maps. City, Country, Planet, you choose. 

* https://atlas.dawarich.app/docs/quickstart
 

## PoC Trip x ADK

A good excuse to use **google ADK**:

```sh
git clone /poc
cd ./poc/z-poc-trip-planner-v4
#https://github.com/JAlcocerT/poc/tree/main/z-poc-trip-planner-v4
```

> Which I have statically deployed at: `https://17e286bf.trip-planner-9lt.pages.dev/`

## Py Vacations

I tried to add [AI capabilities to the trip planner](https://jalcocert.github.io/JAlcocerT/using-langchain-with-pandas-df/) but it didnt work out well.

It all started [here, messed with other small projects](https://github.com/JAlcocerT/Private/tree/main/Py_Vacations)

### Weather Data

The same one that can plan your trip, can also plan your home battery energy logic: 

{{< cards cols="1" >}}
  {{< card link="https://docs.streamlit.io/develop/api-reference/media/st.audio" title="ST Audio Component DOCS ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Docker/tree/main/Dev/Python_apps/Python_Streamlit" title="Python Streamlit App Docker Config 🐋 ↗" >}}
{{< /cards >}}


### Potential Additions

Home Data: Airbnb Listing with Smithery and MCP

> And no API key!

### Cost of Living Data

You could use playwright, or others like

But, you can get away with bs4 actually:

```sh
cd ./poc/z-poc-trip-planner-adk
```

---

## Conclusions

I got to know that something similar exists: `https://nomads.com/` from cool solopreneurs.

```sh
#git clone https://github.com/JAlcocerT/poc.git && cd ./poc/z-poc-trip-planner-adk
make cost-warsaw-capitals COST_ARGS="--limit 5 --delay-seconds 0.5 --fresh"
make cost-warsaw-capitals COST_ARGS="--delay-seconds 10"

make time-overlay-data
make cost-overlay-data
```

![alt text](/blog_img/entrepre/tripplanner.png)

Already got freedom in time?

`https://aegis-freedom.pages.dev/`

### My checklist before travelling

For all those travel addicts: `https://beyondajourney.pages.dev/`

```sh
#git clone
cd ./poc/z-poc-trip-planner-adk
```

> `https://trip-planner-9lt.pages.dev/`

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/tech-for-a-trip/" title="Tech for a Trip" image="/blog_img/hardware/travel-pakc.jpg" subtitle="Software for trips far from home" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/how-to-use-wg-easy-with-a-vps/" title="Wireguard with Hetzner as VPS" image="/blog_img/apps/gh-jalcocert.svg" subtitle="OoO days after a wedding? VPN Setup" >}}
{{< /cards >}}

---

## FAQ

```sh
cd ./poc/z-poc-trip-planner-v4
make help
make trip-bake #npm run bake:trip
#make trip-deploy CF_PROJECT=trip-planner
make trip-ship CF_PROJECT=trip-planner
#npx wrangler pages deploy out --project-name=trip-planner --branch=main
```

### Other Trip Apps

* https://github.com/mauriceboe/TREK

> A self-hosted travel/trip planner with real-time collaboration, interactive maps, PWA support, SSO, budgets, packing lists, and more.

* https://github.com/itskovacs/trip

>  🗺️ Minimalist POI Map Tracker and Trip Planner 

![alt text](/blog_img/selfh/Photo/TRIP.png)

{{< cards cols="1" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/trip" title="Selfhostable Trip | Config 🐋 ↗" >}}
{{< /cards >}}

* https://github.com/leoneljdias/tempo

> **MIT** | Self-hosted weather API based on ECMWF data, serving colorized WebP maps and GeoJSON contours for easy integration with MapLibre, Leaflet, OpenLayers, and other GIS platforms 

*Where to go. When to go. Can I go?*

Some time ago, I made a [Trip Planner Web App](https://github.com/JAlcocerT/Py_Trip_Planner), based purely on weather patterns as [described here](https://jalcocert.github.io/JAlcocerT/trip-planner-with-weather/).

If you are tired of this:

<!-- http://localhost:1313/excel-data-analytics-interviews/ -->

![Karting Adventure](/blog_img/memes/oldnewjob.jpg)

Why not taking a break in between?

{{< details title="[How to] Spin the old Python Trip Planner! 📌" closed="true" >}}

* Follow the [repo instructions](https://github.com/JAlcocerT/Py_Trip_Planner/tree/main/Deploy)

```sh
git clone https://github.com/JAlcocerT/Py_Trip_Planner && cd ./Py_Trip_Planner
```

```sh
#docker build -t trip_planner .
DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -t trip_planner .
```

```sh
docker run -d \
  --name tripplanner \
  -p 8051:8050 \
  --restart unless-stopped \
  trip_planner #ghcr.io/jalcocert/py_trip_planner #fossengineer/trip_planner
```

Or...Use the following **docker compose**:

{{< cards cols="1" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/trip-planner" title="Old Trip Planner | Docker Config 🐋 ↗" >}}
{{< /cards >}}

{{< /details >}}

But we need something more to decide **where and how to go next**.

{{< callout type="info" >}}
Related project [**Source Code**](https://gitlab.com/fossengineer1/py_vacations) - **PyVacAItions** 💻
{{< /callout >}}

<!-- {{< callout type="info" >}}
https://github.com/JAlcocerT/PyVacAItions
{{< /callout >}} -->

## Py-VacAItions

The project to know [where/when to go and **IF** you can go](https://gitlab.com/fossengineer1/py_vacations)

{{< details title="PyVacations Project Structure 📌" closed="true" >}}

{{< filetree/container >}}
  {{< filetree/folder name="content" >}}
    {{< filetree/file name="_index.md" >}}
    {{< filetree/folder name="docs" state="open" >}}
      {{< filetree/file name="_index.md" >}}
      {{< filetree/file name="getting-started.md" >}}
      {{< filetree/folder name="guide" state="open" >}}
        {{< filetree/file name="_index.md" >}}
        {{< filetree/file name="organize-files.md" >}}
      {{< /filetree/folder >}}
    {{< /filetree/folder >}}
    {{< filetree/folder name="blog" state="open" >}}
      {{< filetree/file name="_index.md" >}}
      {{< filetree/file name="post-1.md" >}}
    {{< /filetree/folder >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}

```
content
├── _index.md // <- /
├── docs
│   ├── _index.md // <- /docs/
│   ├── getting-started.md // <- /docs/getting-started/
│   └── guide
│       ├── _index.md // <- /docs/guide/
│       └── organize-files.md // <- /docs/guide/organize-files/
└── blog
    ├── _index.md // <- /blog/
    └── post-1.md // <- /blog/post-1/
```

{{< /details >}}

### Numbeo Data

Its all about **Knowledge of Crowds**, *not the tyranny of the experts*.

$$
\sum_{i=1}^{n} \text{opinions}_i > n \cdot \text{opinions}
$$

{{< details title="First Knowledge Adquisition (with FireCrawl + openAI) 📌" closed="true" >}}

```sh
python3 firecrawl_test4.py "https://www.numbeo.com/cost-of-living/in/Warsaw" "output4"
```

**Comparing 2 cities' costs with [FireCrawl + OpenAI](https://gitlab.com/fossengineer1/py_vacations/-/blob/main/Z_Scrap_firecrawl/Z_FireCrawl_Numbeo_Compare_v6.py?ref_type=heads)

```sh
python3 Z_FireCrawl_Numbeo_Compare_v6.py "https://www.numbeo.com/cost-of-living/in/Warsaw" "https://www.numbeo.com/cost-of-living/in/Barcelona"
```
{{< /details >}}

### Weather Analytics

*  Code and documentation for the **Pirate Weather API**  - https://github.com/Pirate-Weather/pirateweather

{{< details title="Pirate Weather 📌" closed="true" >}}

* `https://pirateweather.net/en/latest/API/`
* `https://www.latlong.net/`

{{< /details >}}

> This is a new addition to the ones used at TripPlanner

{{< callout type="info" >}}
It enhances the [python trip planner - with weather](https://github.com/JAlcocerT/Py_Trip_Planner), described [here](https://jalcocert.github.io/JAlcocerT/trip-planner-with-weather/)
{{< /callout >}}

---

## FAQ

### Interesting software for Vacations

Interesting maps for offline mode:

* https://organicmaps.app/news/
* Maps.me

```sh
flatpak install flathub app.organicmaps.desktop
```

* https://github.com/joaovitoriasilva/endurain
* https://github.com/johanohly/AirTrail

![AirTrail UI](/blog_img/selfh/HomeLab/airtrail.png)

> GPL3.0 | A modern, open-source personal flight tracking system

See also the AdventureLog project:

* https://github.com/seanmorley15/AdventureLog
  * https://github.com/IoTechCrafts/AdventureLog

It has very interestin [use cases](https://adventurelog.app/docs/usage/usage.html), even integration with Immich

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/selfhosted-apps-spring-2025/#immich" title="Selfhosting Immich" image="/blog_img/selfh/Photo/immich-map.png" subtitle="Sring Y25 Post" >}}
{{< /cards >}}

Or the: `https://github.com/itskovacs/trip?tab=License-1-ov-file#readme`

Share media with your friends (airdrop for all devices):

* https://github.com/seemoo-lab/opendrop
* https://github.com/SnapDrop/snapdrop - Game changer!

> GPL 3.0 | A Progressive Web App for local file sharing

* VPN
  * Wireguird with `.conf` file you have vpn setup on ubuntu
  * and maybe a [travel router](https://jalcocert.github.io/JAlcocerT/travel-router-gl-mt3000-review)

* https://github.com/rohitkumbhar/surmai

> MIT | Surmai is a personal/family **travel organizer**

### HomeAssistant

With HA we also can...`https://pirateweather.net/en/latest/ha/`

{{< callout type="info" >}}
After [Weather Planning](https://jalcocert.github.io/JAlcocerT/trip-planner-with-weather/), there is also the financial aspects of travelling. [**Source Code**](https://gitlab.com/fossengineer1/py_vacations)
{{< /callout >}}

### Scrapping and LLMs

Get Google Flights information with python.

{{< cards cols="1" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/scrap-and-chat-with-the-web/" title="Scrapping Tools" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/create-streamlit-chatgpt" title="Together with AI to summarize - Streamlit MultiChat - Project" >}}
{{< /cards >}}

<!-- {{< cards cols="2" >}}
  {{< card link="/" title="Left Card" >}}
  {{< card link="/" title="Right Card" >}}
{{< /cards >}} -->

### Cost of Living Data

* `https://www.numbeo.com/common/api.jsp` - Max 200,000 queries per month
    * `https://www.numbeo.com/cost-of-living/compare_cities.jsp?country1=Philippines&country2=Poland&city1=Manila&city2=Warsaw&tracking=getDispatchComparison`

### Interactivity & Maps with Streamlit

This is a really cool **new feature from Streamlit**.

### Other Agents

Its been a while since I got to know about [**CrewAI**](https://fossengineer.com/ai-agents-crewai/)

Not its time to do something with it

Adding memory to the AI to know your preferences: `https://docs.mem0.ai/examples/personal-travel-assistant`
