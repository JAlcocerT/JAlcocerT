---
title: "Just SelfHosted"
date: 2026-12-27
draft: false
tags: ["DNS x SSL","Glances","BackUps x P2P","Nala","PWAs","Proton CLI 2 Desktop","degoog",""BitGauge,"LanSheriff"]
description: 'Selfhosting in the AI era. With energy consumption insights.'
url: 'selfhosting-and-servers-review'
---

**Tl;DR**

Five (+) years with selfhosting...

**Intro**

* Why Im writting this post: *bc i wanted to put together technitium DNS into my cable modem, bring security to the homelab and hhtps/ssl/authentication to the energy points im capturing in my home automation DIY app*
* What Ive learnt with it: *ive ended up creating a desktop rust app for battery and another for proton drive cli, consolidated 2026 PoCs into pwas and giving you an [energy tldr](#energy-tldr)*

Do we really need `betterpic` and similar tools?

Or have they been superseeded by image 2 [from openai](https://developers.openai.com/cookbook/examples/multimodal/transparent-image-assets-for-campaigns-and-presentations?site_locale=en)?

https://www.youtube.com/@QuantumMakers

{{< youtube "UjD94SGqIdM" >}}

Put the time and the digital world is yours.

All those backups, monitoring, IoT...

Yes, all that.

## HomeLab x OSS

This has been my route towards OSS.

```sh
whois fossengineer.com | grep -i -E "(creation|created|registered)"
```

Some are still painting OSS as mad max.

With chaos and things breaking all the time.

The truth is that I have had such situations, but after the transition phase you arrive to stability.

I coudldnt be happier with **these daily drivers**:

```sh
#wget -P ~/Applications https://github.com/imputnet/helium-linux/releases/download/0.5.7.1/Helium-0.5.7.1-x86_64.AppImage
flatpak install flathub app.zen_browser.zen -y
```

> Perplexity and commet (from W11 only on the desktop) had been interesting o try

Cloudflare tunnels keep been great, but I was surprised by tailscale funnels for those very quick PoC that might require exposing some we/app or webhooks.

<!-- 
https://x.com/tom_doerr/status/1979894065400263086 
-->

{{< tweet user="tom_doerr" id="1979894065400263086" >}}

Concepts that surprised me:

1. [File formats](https://github.com/JAlcocerT/Home-Lab/blob/main/file-format.md) matter and differ between OS's

{{< callout type="warning" >}}
You better mind your privacy and [op-sec in the homelab](https://github.com/JAlcocerT/poc_webs_magnet/tree/master/.agents/skills)
{{< /callout >}}

Some ideas to consider: `https://proton.me/support/aliases-mail` or even sync gmail to proton, use alternatives to `https://passwords.google.com/`

```sh
cd ./poc_webs_magnet/tree/master/.agents/skills
```

#### Monitoring

On top of htop, btop...

Glances has been a great discovery.

And its written in python!

* `https://github.com/lissy93/personal-security-checklist`

Security, OSTINT etc matters and these can help:

1. `https://github.com/fail2ban/fail2ban`

2. For security monitoring, consider [these homelab hardening notes](https://jalcocert.github.io/JAlcocerT/jalcocertech-services-bip/#homelab-hardening) and [skills](https://github.com/JAlcocerT/poc_webs_magnet/tree/master/.agents/skills/security-audit/scripts)

You can try these: [wp](https://github.com/JAlcocerT/Home-Lab/tree/main/wordpress), [ghost](https://github.com/JAlcocerT/Home-Lab/tree/main/ghost)...

But do you really have to?

Monitor your pages anytime with:

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/uptime-kuma" title="Uptime Kuma 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/umami" title="Umami Web Analytics | Docker Config 🐋 ↗" >}}
{{< /cards >}}

```sh
cd ./home-lab/umami
make up #admin/umami
```

You can ask your agent to add new monitors (page view and/or tool events) for web analytics :)

{{< callout type="info" >}}
Yes, this means that ecommerce intent attribution for which you might have been paid is solved for <20$/month
{{< /callout >}}

Having a script that adds programmatically your monitors to uptime is nice:

Connecting uptime kuma `http://192.168.1.2:3001/dashboard/7` with ntfy is a good idea as well

You can also try maintenant `http://192.168.1.2:3810/endpoints`

And [glances](https://github.com/nicolargo/glances)

Or your services & wifi

## Networking

Ive recently said bye to the ISP router for good, inspired by [people who recommended separating the ONT](https://forocoches.com/foro/showthread.php?t=9997173) router and AP.


* http://192.168.1.2:3034/hermesagent/pi-connectivity
#http://192.168.1.2:3034/hermesagent/tr471-checks
#http://192.168.1.2:3034/hermesagent/selfhosted-connectivity
#http://192.168.1.2:3034/hermesagent/pi-connectivity
#https://github.com/JAlcocerT/hermesagent/tree/tinker/hermesagent/pi-connectivity

sqlite vs duck vs `https://github.com/facebook/rocksdb/` *which is the one that conduit uses*

`https://www.pragmaticengineer.com/`

https://github.com/rahilp/second-brain-cloudflare

https://privacytools.io/trending/30d
https://gitgem.org/
https://www.bitdoze.com/self-hosted-apps-cloudflare-workers/#second-brain--723-
https://www.bitdoze.com/deploy-emdash-cloudflare-workers/
https://www.bitdoze.com/emdash-send-email/

* `https://selfhosted.show`
* `https://github.com/Pouzor/homelable`

Self-hosted homelab infrastructure visualizer — interactive network diagram with live status monitoring

`https://networkingtoolbox.net/`
`https://github.com/henrygd/beszel/releases/tag/v0.21.0`
`https://beszel.dev/guide/wifi`

Projects like https://github.com/leinardi/bitgauge make things interesting

> Self-hosted, browser-based network speed test for LAN, homelab and VPN links.

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/LanSheriff" title="LanSheriff 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/bitgauge" title="bitgauge 🐋 ↗" >}}
{{< /cards >}}

The UI/X is very nice and I also tested lansherr, to see where my connections are going.


### DNS

When sth fails at your homelab, [start looking at DNS](https://fossengineer.com/dns-domain-ops/).

I got some [public scripts to modify DNS programmatically](https://github.com/JAlcocerT/Home-Lab/tree/main/z-dns-scripts)

I tried pihole, have a look to adguard and `https://github.com/0xERR0R/blocky`

But [technitium](https://fossengineer.com/selfhosting-technitium-dns/) has been my go to recently, [some ppl](https://www.karthihegde.dev/posts/dns_tampering) have experienced their ISP messing up with their DNS

* `https://selfh.st/survey/2026-results/`

Some DNS just in case that there is `https://hayahora.futbol/`, you can try [XDP](https://xdp.es/about) , bc of all the reasons explained [here by dev null](https://www.devnull.es/laliga-bloqueos-ip-webs-inocentes-ooni/)

{{< callout type="warning" >}}
Forcing [XDP via DoT](https://fossengineer.com/xdp-dns-linux/) allow to see all my sites under cf, with just regular DNS over UDP most of them. Just that when using the laptop under another CM without DoT was blocking my internet
{{< /callout >}}

Needed to comment out:

```sh
nano /etc/systemd/resolved.conf
# [Resolve]
# DNS=85.208.114.51#dns.xdp.es 2a0e:97c0:c40::51#dns.xdp.es
# DNSOverTLS=yes
# DNSSEC=allow-downgrade
```

DNS are also important around mail setups

Some ppl have put together tools around this `https://rafaelpfister.ch/en/consulting/spf-dkim-dmarc` and `https://rafaelpfister.ch/en/tools/mail-check`

### Back-Ups

Ive built on [top of proton cli a RUST desktop app](#protoncli-x-rust) to finally have one solution that is good enough to sync and see all online files.

With WinSCP, i got up to 40MB/s while exchanging videos with my homelab, using sftpgo.



#### Your Videos and Media

Just telling, if you like going karting and recording with an action cam:

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/docs/coolresources/video/" title="Video | Docs ↗" icon="book-open" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/docs/coolresources/race/" title="Racing | Docs ↗" icon="book-open" >}}
{{< /cards >}}

You will probably enjoy these for watching and sharing with your friends:

In the end P2P is a pretty amazing distributed backup tool!

For media: `https://selfh.st/apps/?tag=Photos`

* https://github.com/paulomarques742/imago
* https://imago.742studio.eu/

* `https://foldergram.github.io/`

```sh
git clone /JalcocerT/foldergram
```

> Point it at your folders, browse everything through a fast feed-style interface. No cloud, no accounts — just your files and SQLite.

* https://github.com/open-noodle/gallery a fork of immich :)

> Some time back i [tried immich](https://fossengineer.com/selfhosting-immich/) but i didnt like that my folder order is not respected and also neither need the [heavy face recognition](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-oct-2025/#files-files-files) feature that i dont care about

High performance self-hosted photo and video management solution.

For a TTS/music server, see [this](https://jalcocert.github.io/JAlcocerT/selfhosted-tts/#selfhosted-music-server)

### Home Automation / IoT

After storing Shelly and TRV valve for few weeks, the sqlite has grown its records quite a lot.

Its now passing the 10M records and 3GB

Getting to know zigbee as [another 2.4ghz radio protocol](https://fossengineer.com/2-4ghz-radio-protocols/) next to wifi has been amazing for some quick automations

### Auth

Last year I wrote [about **forward auth**](https://jalcocert.github.io/JAlcocerT/front-end-and-auth/#whats-forward-auth) and [auth around cf workers](https://jalcocert.github.io/JAlcocerT/fastapi-x-pocketbase/#cloudflare-workers-auth)

You can use `https://github.com/FiloSottile/mkcert`

> A simple zero-config tool to make locally trusted development certificates with any names you'd like.

But Traefik was a nice local setup for https and bring compatibility with TinyAuth and more advanced setups like [authelia](https://www.authelia.com/integration/proxies/traefik/)

{{< callout type="warning" >}}
Create the **A DNS Record** pointing to the Pi home address BEFORE spinning the Traefik container!
{{< /callout >}}

ppl are talking well about [pocketID v3](https://pocket-id.org/docs/client-examples): `https://techhut.tv/pocket-id-v3-immich`

{{< callout type="info" >}}
[Having tinyauth](https://jalcocert.github.io/JAlcocerT/testing-tinyauth/) working [with traefik](https://fossengineer.com/selfhosting-traefik/) with [gh oauth](https://jalcocert.github.io/JAlcocerT/testing-tinyauth/#traefik-x-tinyauth-x-flask) and what not, was a ~ weekend morning spent last year, now, its just 5 min and asking to [get it done](https://fossengineer.com/selfhosting-iot-dashboard-tailscale-traefik-tinyauth/)
{{< /callout >}}



#### SSL x HTTPs

The setup is [simple](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-traefik-connection.md):

```sh
cd ./home-lab/traefik
#nano .env
```

Once ready:

```sh
openssl s_client -showcerts -servername iot.casa.jalcocertech.com -connect iot.casa.jalcocertech.com:443 </dev/null
```

SSL seems simple, but there have been [some recent incidents around it](https://fossengineer.com/php-drama-ssl-certificates-october-2026/#what-happened-to-ssl-certificates).

And believe it or not, this relates [with encryption](https://jalcocert.github.io/JAlcocerT/encryption-101/): rsa4096 and sha256

Bc...how do you know who signed the content of the site you are visiting?

With android apps, the process [is around p12](https://www.jalcocertech.com/support/articles/android-signing-key-vs-bitcoin-seed-phrase/)

{{< filetree/container >}}
  {{< filetree/folder name="config" >}}
    {{< filetree/file name="acme.json" >}}
    {{< filetree/file name="config.yml - Automatically created" >}}
    {{< filetree/file name="traefik.yml" >}}
    {{< /filetree/folder >}}
  {{< filetree/file name="docker-compose.x300.yaml" >}}
  {{< filetree/file name=".env" >}}
  {{< filetree/file name="cf-token" >}}
{{< /filetree/container >}}

You can combine it with services like deGoog: https://degoog-org.github.io/community-extensions/

Which will get you sth like: `https://degoog.casa.jalcocertech.com/settings/engines`

{{< callout type="info" >}}
http challenge will require portforwarding if you are behind a NAT, but **with DNS Challenge we are good to go!**
{{< /callout >}}

#### VPNs

You can help [easily a wireguard server](https://jalcocert.github.io/JAlcocerT/travel-router-gl-mt3000-review/#vps-to-deploy-a-wireguard-server), specially around wg-easy

* `https://cloud.digitalocean.com/droplets/`

![Digital Ocean Droplet VPS](/blog_img/selfh/DO-Amsterdam.png)

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/wireguard" title="WG | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/wg-easy" title="wg-easy | Docker Config 🐋 ↗" >}}
{{< /cards >}}

Or you can just use some vpn service that handles the server, like `https://account.proton.me/u/3/vpn/WireGuard`

> On top of that, you have: `https://github.com/WGDashboard/WGDashboard`

If For travel: *Dawarich, Trek, GeoPulse, Wanderer, Reitti...*

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/uptime-kuma" title="AdventureLog | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/umami" title="AirTrail | Docker Config 🐋 ↗" >}}
{{< /cards >}}

The [wanderer mobile app](https://github.com/open-wanderer/wanderer/releases/tag/v0.21.0) for Android and iOS is now officially in public beta to [superseed komoot](https://wanderer.to/use/plugins/#komoot-plugin) and [plan routes](https://wanderer.to/app/find-trails/)

![Wanderer supports creating routes and GPX](/blog_img/selfh/umbrel-os/wanderer-gpx.png)


### PWAs

These have been the **tech surprise** of the year.

Examples of my favourite: *Spliit, betaflight, files.md, [snapdrop](https://github.com/SnapDrop/snapdrop)/[pairdrop](https://github.com/schlagmichdoch/PairDrop), [vert](https://fossengineer.com/selfhosting-vert-local-file-converter/#what-is-vert), compress.lol which [i forked](https://github.com/JAlcocerT/compress.lol) when talking about [WASM](https://jalcocert.github.io/JAlcocerT/wasm/)...*

I really like services that operate without a db.

If the architecture needs one, i like the portability of [sqlite](https://github.com/sqlite/sqlite), which is used inside many projects, like pocketbase or url shorteners.

PWAs can even make the gopro telemetry embed process and even the [racing line optimization](https://jalcocert.github.io/JAlcocerT/optimal-karting-line/) work not only at desktop, but fully in the browser with ffmpeg as [seen here](https://fossengineer.com/selfhosting-py-routetracker-pitlane-pwa/) and as I tinkered here and here

[Ppl are doing cool things around threejs](https://www.youtube.com/watch?v=NH2pyPoNbG8), so ive leveled up the mbsd app.

#### PWAs Ive ship

The structure is simple and you can use them offline in the desktop: [WASM](https://jalcocert.github.io/JAlcocerT/wasm/) & [pyodide](https://jalcocert.github.io/JAlcocerT/from-python-to-flutter/#what-it-is-pyodide) helped a ton

{{< filetree/container >}}
  {{< filetree/folder name="config" >}}
    {{< filetree/file name="acme.json" >}}
    {{< filetree/file name="config.yml - Automatically created" >}}
    {{< filetree/file name="traefik.yml" >}}
    {{< /filetree/folder >}}
  {{< filetree/file name="docker-compose.x300.yaml" >}}
  {{< filetree/file name=".env" >}}
  {{< filetree/file name="cf-token" >}}
{{< /filetree/container >}}

1. Since a few years, ive been messing around [racing and data overlay](https://jalcocert.github.io/JAlcocerT/blog/tinker-racing/), put together some single point mass GD in an attemp to [get the optimal racing line](https://jalcocert.github.io/JAlcocerT/optimal-karting-line/#pwa---gopro-telemetry-extractor), the last time [here](https://jalcocert.github.io/JAlcocerT/optimal-karting-line/#go-pro-telemetry-overlay)

> [here](https://jalcocert.github.io/JAlcocerT/optimal-karting-line/#pwa---gopro-telemetry-extractor) is sth more: `https://gopro-telemetry-overlay.pages.dev`

```sh
cd ./optimum-path/overlay-pwa
make dev #make deploy
# npm cache clean --force

#npx wrangler pages deployment list 
#npx wrangler pages deploy dist

npx wrangler pages deploy dist --project-name=gopro-telemetry-overlay
```

<!-- https://youtu.be/1l7Q3Ul4Yh0 -->

{{< youtube "ULrgPXyJAGE" >}}

<!-- 
https://youtu.be/ULrgPXyJAGE -->

> This one superseeds apexsim  & go-karting:)

GoPro Telemetry extractor and embeded `https://www.jalcocertech.com/tools/gopro-hud/`

GoPro Lap Optimization with CasAdi x IPOPT: `https://www.jalcocertech.com/tools/optimum-lap-calculator/`

{{< callout type="info" >}}
A fast lap is an optimization problem of minimizing t, while being constrained in power and grip
{{< /callout >}}

2. Around Write / blog [tools](https://jalcocert.github.io/JAlcocerT/selfhosting-information-flow/#tools): *margin CMS / field notes CMS*

3. Speech Sparring,*which superseeded my workflow using `https://app.fireflies.ai/perks`* around [TTS/STT](https://jalcocert.github.io/JAlcocerT/py-vacations/#poc-trip-x-adk)

4. Motor/bike simulator with 9-DOF in a regular web page, for which Pyodide and ThreeJs helped a ton :)

> and one for an exo-car: https://app.multibodysystemsdynamics.com/drive

6. Around SAHP, HVAC...Heat pump calculator / Energy / Go Solar at `https://www.jalcocertech.com/tools/heat-pump-calculator/`

6. sun rays, osm mountains, buildings and house layouts

7. Around [Trip Planner](https://jalcocert.github.io/JAlcocerT/py-vacations/#poc-trip-x-adk)

8. Around [FPV KPIs](https://jalcocert.github.io/JAlcocerT/engineering-102/#fpv-kpis) 

9. Prep [ppl/ulm theory](https://jalcocert.github.io/JAlcocerT/aircraft-engine-analysis/#preparing-the-practical)

---

## Conclusions

Ready for BUGmaggedon? To be more security concious? 

To mind your privacy and OSINT?

At least, the cost per task will keep going doing `https://artificialanalysis.ai/`

Thanks to that, [my homelab has evolved](https://github.com/JAlcocerT/Home-Lab/tree/main/z-homelab-setup/evolution) during the last year quite a lot.



BLDC pump

vs stepper/servos (brushed) like the sg90

`https://levels.io/`

Compensations be like `https://www.levels.fyi/2025/`

> https://www.levels.fyi/heatmap/europe/

Selfhosting and self-learning about servers have opened my mind by brute force these last years.

{{< cards >}}
  {{< card link="https://ebooks.jalcocertech.com" title="Free Knowledge ↗" icon="book-open" >}}
  {{< card link="https://consulting.jalcocertech.com" title="Paid Consulting ↗" icon="user" >}}
{{< /cards >}}

{{< callout type="info" >}}
Will I keep writing monthly posts?
{{< /callout >}}

```sh
git clone https://github.com/JAlcocerT/Home-Lab
lazydocker #lazygit
#htop #btop #glances
docker system df
#docker stop $(docker ps -a -q) #stop all
#docker system prune -a
```

Mermaid...

```mermaid
xychart
    title "Sales Revenue"
    x-axis [jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec]
    y-axis "Revenue (in $)" 4000 --> 11000
    bar [5000, 6000, 7500, 8200, 9500, 10500, 11000, 10200, 9200, 8500, 7000, 6000]
    line [5000, 6000, 7500, 8200, 9500, 10500, 11000, 10200, 9200, 8500, 7000, 6000]
```

{{< hextra/feature-grid >}}
  {{< hextra/feature-card
    title="Pi's are cool"
    subtitle="Single Board Computers and IoT Stuff"
    style="background: radial-gradient(ellipse at 50% 80%,rgba(221,210,59,0.15),hsla(0,0%,100%,0));"
    link="https://jalcocert.github.io/RPi/"
  >}}
  {{< hextra/feature-card
    title="How could I miss AI?"
    subtitle="If this is what I do for free. Imagine..."
    style="background: radial-gradient(ellipse at 50% 80%,rgba(142,53,74,0.15),hsla(0,0%,50%,0));"
    link="https://www.jalcocertech.com"
  >}}
    {{< hextra/feature-card
    title="Who said Web-3?"
    subtitle="Code is Law."
    style="background: radial-gradient(ellipse at 50% 80%,rgba(221,210,59,0.15),hsla(0,0%,100%,0));"
    link="https://jalcocert.github.io/web3/"
  >}}
{{< /hextra/feature-grid >}}



---

## FAQ

Not just speed-tests, and DNS, but...

{{% details title="Connectivity... 🤯" closed="true" %}}

* https://github.com/JAlcocerT/hermesagent/tree/tinker/hermesagent/pi-connectivity

You can assess speed test [by the avg yt upload time](https://jalcocert.github.io/JAlcocerT/tplink-archer-mr200-router-review/#youtube-upload) or with proper [connectivity tests](https://jalcocert.github.io/JAlcocerT/selfhosted-connectivity/)

Connectivity between people, aka, [communication](https://jalcocert.github.io/JAlcocerT/communication-management/#conclusions):

{{% /details %}}

**Local AI?**

I was too strict in the beginning with just use local LLMs:

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/ollama" title="Ollama 🐋 ↗" >}}
{{< /cards >}}

Now I dont care much if OpenAI knows what am I vibe coding.

Pragmatism some may call it.

* `https://arena.ai/leaderboard`
* `https://artificialanalysis.ai/models`

Im not sure about the moat of the labs, beyond being first to general AI

**Local Dev Tools?**

{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/it-tools" title="IT-Tools | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/omni-tools" title="Omni-Tools Docker Config 🐋 ↗" >}}
{{< /cards >}}

### Learnings with HomeLab

A homelab can be useful for your trips: `https://viajes.jalcocertech.com`

But, you better mantain it properly: `https://akashrajpurohit.com/blog/initial-vps-setup-checklist-first-30-minutes/`

ssh is your friend, see: `https://blog.bartzz.com/ssh-tunnel-cmd-generator/` and `https://blog.bartzz.com/local-remote-and-dynamic-port-forwarding/`

Some people put playbooks so you can spin a homelab easily:

* https://github.com/MrModest/homeserver
* https://github.com/JamesTurland/JimsGarage
* Even I did :)

{{< callout type="info" >}}
Among VPS's I tried: hetzner, DO, ...
{{< /callout >}}

Ive come up with some [interesting CI/CD worfklows](https://www.jalcocertech.com/blog/github-actions-one-person-business/), beyond the classic build images for your homelab 

Location data can also be interesting and you can gather it with [Dawarich](https://fossengineer.com/selfhosting-dawarich/) or wanderer.

With [Endurain](https://fossengineer.com/selfhosting-endurain-fitness-tracking/) if you are trainning and want to get personalized plans around your rythm, heart and Garmin synced data.

Wondering which [OS to get started](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-sept-2025/#which-linux-to-get-started)?

Id leave ZorinOS/[Omarchy](https://jalcocert.github.io/JAlcocerT/selfhosting-information-flow/#omarchy) for daily driver, as some people are concerned that ubuntu is bringing too many Ai features, you can also consider [linux mint](https://www.linuxmint.com/)

To backup your code, I was wondering with: some custom scripts, [git-sync](https://github.com/AkashRajpurohit/git-sync)...but you can do it with a local Forgejo and some script

* [2611]

* [2610]

* [2609]

* [2608]

{{< callout type="info" >}}
Bluetooth vs Zigbee vs WIFi, same frequency, 
{{< /callout >}}

* [2607]

* [2606]

{{< callout type="info" >}}
TCP is while UDP...
{{< /callout >}}

* [2605]

* [2604]

* [2603]

* [2602](https://jalcocert.github.io/JAlcocerT/image-backup-tools/): setting [CF Zero Trust country access](https://jalcocert.github.io/JAlcocerT/image-backup-tools/#cf-waf-vs-zero-trust-access) and comparing it with CF WAF

{{< callout type="info" >}}
`scp` and rsync are great tools to sync files
{{< /callout >}}

* [2511](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-nov-2025): Selfhosted adventures with umbrelOS and running a BTC node, aka downloading ~800GB of data back then!

Seed Phrase vs. Private Key

The 12 words (often called a **seed phrase** or **recovery phrase**) are **not** your private key, but they are the **master key** that can generate all of your individual private keys.

* [2510](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-oct-2025/#files-files-files)
* [2509](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-sept-2025/)
* [2506](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-06-2025/)
* [2505](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-may-2025/): discovered termix and [made speedtests](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-may-2025/#i-needed-recently)

* [2503](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-spring-2025/): more [https/ssl](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-spring-2025/#better-https-and-ssl) tinkering, [tested immich](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-spring-2025/#immich), configured [Jellifyn to use hardware acceleration](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-spring-2025/#keep-using) and found [about forward auth](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-spring-2025/#authentication)

{{< callout type="warning" >}}
More notes in [activating HA](https://github.com/JAlcocerT/Home-Lab/tree/main/jellyfin#permanent-fix-hardware-acceleration-amd-5600g) for the 5600G
{{< /callout >}}

Take [seriously your homelab security](https://jalcocert.github.io/JAlcocerT/homelab-security/)

{{< callout type="info" >}}
**Security** is [a process](https://jalcocert.github.io/JAlcocerT/jalcocertech-services-bip/#homelab-hardening), not a snapshot.
{{< /callout >}}

> If you dont, you might get strange ads within Umami web analytics UI :)

### Configuring an OS

Will next year the **year of linux**?

I dont know, but for homelabs seems like a good choice

Recently I was doubting if upgrading my [x13](https://jalcocert.github.io/JAlcocerT/laptop-lenovo-thinkpad-x13-benchmark/#battery-life) and i avoided macbooks and went with a very nice Dell just to play around with Omarchy

> As this is going fast, ppl seem to have managed to get [omarchy to work](https://github.com/omacom/try-omarchy/blob/main/manual/omarchy-on-a-mac.md) in M1/2/3 [sillicon](https://omarchy.org/news/2026/09/introducing-omarchy-m/) :) 

> > You can [try Omarchy here](https://github.com/omacom/try-omarchy), while its plugin ecosystem just grows `https://omarchy.org/news/2026/12/the-second-plugin-competition-winners/`

In the meantime, ive added [battery optimization](https://github.com/JAlcocerT/battery-rust) goodies

```sh
cd ~/Desktop/battery-rust && ./target/release/battery-rust
#sudo apt install ~/Desktop/battery-rust/target/debian/battery-rust_0.1.0-1_amd64.deb
```

Get a nice browser like: [zen](https://jalcocert.github.io/JAlcocerT/selfhosted-apps-sept-2025/#new-software), helium,...


{{< cards cols="1" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/z-benchmarks" title="Benchmarks | Script ↗" >}}
{{< /cards >}}

```sh
#df -h #check space
docker stop $(docker ps -a -q) #stop all
#docker volume rm $(docker volume ls -q | grep -v '^portainer_data$') #rm all volumes but portainer

#docker system df
#docker image prune -a 
#docker builder prune -a --force
docker system prune --all --volumes #release space from old containers

#docker system prune --all --volumes #just clean all...
```

#### Start Services

A typical one is the DNS service

You can also create your own, for example: *so that [your battery](#configuring-an-os) wont charge over 80% to preserve its lifespan*


{{< callout type="warning" >}}
For some reason W11 needs a lenovo driver to make the same
{{< /callout >}}

```sh
winget install --id 9WZDNCRFJ4MV --source msstore
```

#### Package Management

If you want to be the owner of the infra, you better know these.

For debian based `apt` should be familiar.

Now, you can also get away with **nala**.

### Self-Hosting Infrastructure

{{% details title="PaaS... 🤯" closed="true" %}}

You have several options, like [Dokploy or Coolify](https://jalcocert.github.io/JAlcocerT/selfhosted-server-paas/#dokploy-vs-coolify) or [some alternatives](https://jalcocert.github.io/JAlcocerT/selfhosted-paas/#paas-alternatives)

* https://github.com/gotempsh/temps

> Self host your own Vercel

What you get	Instead of paying for
Git deployments + preview URLs	Vercel / Netlify / Railway ($20+/mo)
Web analytics + funnels	PostHog / Plausible ($0-450/mo)
Session replay	PostHog / FullStory ($0-2000/mo)
Error tracking	Sentry ($26+/mo)
Uptime monitoring	Better Uptime / Pingdom ($20+/mo)
Managed Postgres/Redis/S3	AWS RDS / ElastiCache ($50+/mo)
Transactional email + DKIM	Resend / SendGrid ($20-100/mo)
Request logs + proxy	Cloudflare ($0-200/mo)
Total with Temps	$0 (self-hosted)

{{% /details %}}


<!-- 
https://www.youtube.com/watch?v=5JfPzvcm0E8 
-->

<!-- {{< youtube "5JfPzvcm0E8" >}} -->

[Eigenvalues](https://www.youtube.com/watch?v=05QDX1xBpTE)


{{% details title="Nextcloud, Pangolin... 🤯" closed="true" %}}

Nextcloud — `nextcloud/server` (AGPL-3.0-or-later)

**Key insight:** The flagship full-platform Google Workspace replacement. PHP 8.2+ backend, Vue 3 frontend, 28 bundled apps + 300+ in the App Store. v34, MariaDB recommended, Redis required for HA.

**Cool feature:** Nextcloud AIO (All-In-One) image manages MariaDB+Redis+Collabora+Talk through a single management interface — the recommended production path.

**FAQ patterns that worked well:** Nextcloud vs rsync (platform vs file-transfer primitive), Nextcloud vs BorgBackup (live access vs disaster recovery — complement each other with append-only Borg for ransomware resilience).

Pangolin — `fosrl/pangolin` (AGPL-3 + Fossorial Commercial)

**Key insight:** Cloudflare Tunnel + Tailscale in one self-hosted platform. Three-container stack: `pangolin` (Next.js control plane) + `gerbil` (WireGuard data plane, needs `CAP_NET_ADMIN` + `SYS_MODULE`) + `traefik` v3.6 (sharing gerbil's network namespace via `network_mode: service:gerbil`).

**Compose gotcha worth preserving:** Ports `80`/`443` are declared on the `gerbil` service in the compose, not on `traefik` — because Traefik shares gerbil's network namespace. Not a typo, the design.

**Workaround:** Rootless Podman / locked-down Kubernetes can't grant `SYS_MODULE`. Load WireGuard kernel module on the host first (`modprobe wireguard`), then `SYS_MODULE` can be dropped from the compose.

{{% /details %}}

## Outro

### How many users can a Pi4 2GB handle

Im more and more interested about [architecture and system design](https://www.youtube.com/watch?v=xV2SpvHHF_I):

So just took [my benchmarks](https://github.com/JAlcocerT/Home-Lab/tree/main/z-benchmarks) and applied it.

Bc deploying and putting *the right* features fast infront of prospects matter

The questions is: via a [VPS/HomeLab](https://jalcocert.github.io/JAlcocerT/where-to-deploy/#vps) or now using CF KV Workers?

I compared [clouds](https://jalcocert.github.io/Linux/docs/linux__cloud/cloud/#other-clouds) and [mini-pcs/sbcs](https://jalcocert.github.io/RPi/posts/minipc-vs-pi/) in several occasions.

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/firebat-ak2-plus-minipc-review/" title="FireBat AK2 Plus" image="/blog_img/hardware/firebat.jpg" subtitle="Less than 1L mini PC with decent 4C/4T - The Review" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/cloud-vs-single-board-computers/" title="BMax B4 MiniPC Review" image="/blog_img/hardware/bmax-b4.jpg" subtitle="BMax vs Pi vs Cloud Comparison" >}}
{{< /cards >}}

### ProtonCLI x Rust

The OSS [file syncs](https://jalcocert.github.io/JAlcocerT/optimal-karting-line/#files-sync) clients are far from perfect.

I tested in summer the [proton-drive](https://proton.me/support/drive-cli) CLI here, but i wanted something more.

How about [taking this proton drive cli](https://proton.me/blog/proton-drive-cli) and making a desktop that doesnt s***?

Based on: `https://github.com/ProtonDriveApps/sdk` and inspired with `https://github.com/kosidhar/proton-drive-linux`, `https://github.com/donniedice/protondrive-linux` and `https://github.com/narrrl/proton-drive-linux`

You have:

> How about doing the same for Nextcloud?

> > Yep, better than nc native linux `nati.ve`

I put together [this](https://github.com/JAlcocerT/proton-drive-desktop)

```sh
#cd ~/Desktop/proton-cli-to-desktop
make install-deb
```

Ideally, bridging the selfhosted nextcloud to the paid proton drive could be a nice to have

### Too much energy Points

Ive added a [TRV gen 2](https://www.zigbee2mqtt.io/devices/TRV-ZBT.html) (thermostatic radiator valve) to the selfhosted energy monitoring setup from last month.

Since the trv gen1 and the shelly were installed, the data has grown exponentially and im wondering if sqlite is the go forward and how much history i want to keep.

{{< callout type="info" >}}
Im impressed that the zigbee T/H sensor i put during summer with a clock battery is still ~100%
{{< /callout >}}

will monitor how the x3 AA for gen1 and x2 AA go, in theory, specs say they last 1year, i guess depending on how much you cycle the internal motor

{{< callout type="info" >}}
If you are wondering why this is so much efficient than wifi, despite being in the same 2.4ghz freq, is probably due to modulation and that we dont need tha tmuch to send few bytes of info
{{< /callout >}}

1. A Spanish estufa took ~360w *which is few fridge days, considering mine does 0.58kwh or 0.47kwh of a fridge, aka ~20w avg* or...with 3 estufas is the ~ heating 1kw avg I was using in PL

> With a heat pump, with a COP of ~ x4 would be giving such return 

2. In South Spain, 4.4 Kwp can give you during December on a clear day 14Kwh (x3) while in summer can be ~x5/6

3. You can see the price of energy `https://ahoraoluego.com/luz` and country level energy generation data `https://www.esios.ree.es/en`, if you have a huawei inverter, you can also export the data

#### Energy TLDR

Want [data points](https://jalcocert.github.io/JAlcocerT/selfhosting-energy-monitoring/#energy-data-points)?

1. **Electrical** stuff [at home](https://jalcocert.github.io/JAlcocerT/selfhosting-energy-monitoring/#home-energy): washing machines, fridges, laptops...

```mermaid
pie title Monthly Electricity (Kwh)
    "Kitchen & Major Appliances (Fridge, Cooking, Dishwasher)" : 40
    "Laptops & Monitors" : 10
    "Homelab & Cable Modem / Wi-Fi" : 20
    "Washing Machine & Laundry" : 10
    "Lighting & Electronics Standby" : 10
    "Other / Occasional Loads" : 5
```

Some fridges are 0.5kwh a day, older ones ~1,25kwh+

2. **Temperature** regulation: aka heat, AC, hot water...

For a 70m2 i was using ~37kwh/year to maintain a ~confortable temp with 1kw during winter months, [this kpi](https://jalcocert.github.io/JAlcocerT/selfhosting-energy-monitoring/#w-per-m3-per-k) had help of surrounded neighbours

> In a [pure winter month](https://github.com/JAlcocerT/poc/blob/main/aerothermics/z-energy-warsaw-vs-spain.md#warsaw-a-full-year), i used ~700kwh of heat compared to ~100kwh of electricity

> > As there are months were i dont need to heat, overal in a year the heat energy expenditure is a x2

3. **Transport**: in case that you charge an EV at home, [from ~12.9 kWh/100 km](https://jalcocert.github.io/JAlcocerT/selfhosting-energy-monitoring/#energy-data-points) of the cupra i measured to ~20kWh/100 km @ 70 km/h avg if you go faster in less ideal conditions or say a diesel of ~5l/100km would be ~50kw at 100km/h, aka 50kwh/100 km

In spain, the avg car does 10k km a year, hence 500 kwh/month, which can be same as a home dedicates for electrical and temp regulation together

Doing small routes doesnt help, as an ICE has to heat up the block, the water (at a [rate of ~3C/min](https://github.com/JAlcocerT/poc/blob/main/obd-logger/z-learnings.md)) and oil...

QQ for you: are you having unconfortable temps at home, yet going nowhere with you car? 

```mermaid
pie title Sample Yearly Energy Spent kwh
         "Elec" : 1250
         "Heat Rooms" : 2500
         "Hot Water" : 1500
         "Transport" : 5000
```

{{< callout type="info" >}}
The overall picture if you move around with an ICE engine instead of [exploring the world with a bike](https://jalcocert.github.io/JAlcocerT/blog/summary23/)
{{< /callout >}}

[Some ppl](https://jalcocert.github.io/JAlcocerT/how-to-check-hot-pump-viability/#the-experiment) overpay for solar setup, which reduces ROI and missallocate resources that could be directed towards a battery to help [in case of blackouts](https://jalcocert.github.io/JAlcocerT/selfhosting-energy-monitoring/#blackout-prep-work)

After testing a 230$ [small 288wh bluetti](https://jalcocert.github.io/JAlcocerT/understanding-batteries/#bluetti) during a trip and later repurpusing it as home UPS for the homelab, I can say im happy with that setup that could last for a working day of ~2 laptops.

{{< callout type="info" >}}
The ~2000kwh/month figure I got from [this post](https://jalcocert.github.io/JAlcocerT/selfhosting-energy-monitoring/#solar) still dont make sense to me, *even for the US* and accounting for the 3 above sections
{{< /callout >}}

For a home that does ~100kwh/month or 3.5kwh a day: a small battery and one panel can reduce most of your load to the electrical network

Most, aka 80% a year, backed with data: https://www.jalcocertech.com/tools/solar-water/?lat=40.42&lon=-3.70&name=Madrid

To prove this, I got a ecoflow stream max with 1.92kwh for ~500$, with the idea to pair it with the [Shelly EM50](https://jalcocert.github.io/JAlcocerT/selfhosting-energy-monitoring/#shelly) that i got to measure my daily consumption patterns, 

> not the [3EM](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/#energy), for a zero-export setup, for which i read that HA and `https://github.com/sdeigm/uni-meter` are helpful

> > yep, im planning to add a solar panel and use the built in inverter of the ecoflow

> Depending on [the country](https://github.com/JAlcocerT/poc/tree/main/aerothermics/z-facturas-es) and [home](https://github.com/JAlcocerT/poc/tree/main/aerothermics/video-two-homes), you could get ~2500kwh electr + some gas for hot water

> > You could also realize that you are using 700kwh for AC a summer, aka moving ~25kwh/day of heat to the outside, but you are getting ~1.5kw/m2 in, hence...the house is an oven

#### Energy Daily Pattern and Infra

After measuring and [ingesting](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-shelly-learnings.md) for a while at `https://iot.casa.jalcocertech.com/`, can I [infer](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-shelly-patterns.md) some of the consumption patterns as a sum of series?

Say thanks to **Fourier** for this: P(h) ≈ 150 + 90·cos(2π(h−13.1)/24) + 40·cos(2π(h−9.1)/12) + 31·cos(2π(h−1.5)/8)  + 24·cos(2π(h−2.8)/6), that ive mapped to ~~http://192.168.1.2:3038~~ `https://iot.casa.jalcocertech.com/?range=7d&tab=insights`

A fridge is quite predictable, a work week kind of is and washing machines and kettles could also be modelled to match your energy lifestyle

> Making use of the ~72mb out of 80mb/day that the shelly EM pushes and ive recently improved :)

```sh
docker builder prune
#docker tag iot-dashboard-v2:before-summary-cache-20261229 iot-dashboard-v2:202620
cd ./iot-dashboard-v2
python3 scripts/battery_pv_sim.py --from 2027-06-01 --to 2027-08-31
```

Why bother?

Well, you will avoid overexpending money if you [check for viability first](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-battery-pv-viability.md)

And be able to get a pareto view of the cost to get that 80% of your demand covered, compare it with that 90%+ or for the nerds, for that 99% one on a daily scale

{{< callout type="warning" >}}
Long tail distribution, [Pareto](https://jalcocert.github.io/JAlcocerT/powerlaw-and-series-with-python/#power-law--pareto) and [diminishing returns](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-battery-pv-viability.md#diminishing-returns) alert!
{{< /callout >}}

The sweet spot depends [on the city you are](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-battery-pv-roi-warsaw-sevilla.png) as latitude and radiation matters

Anyways, just dont overshoot the size of the infra, assume it lasts 10y and model your [net gain](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-battery-pv-viability.md#best-setup-in-each-place-if-it-lasts-exactly-10-years) and just forget about anything that is not [BASED](https://jalcocert.github.io/JAlcocerT/thermodynamics/) thermodynamics [kwh, costs](https://github.com/JAlcocerT/poc/blob/main/iot-dashboard-v2/z-battery-pv-viability.md#what-each-kwh-costs) and IRR

This all started with a questions and with: `https://go-solar.pages.dev/`

<!-- ![alt text](/blog_img/data-experiments/gosolar-eu-ui.png) -->

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/web-apps-with-flask/" title="Three Body x Flask" image="/blog_img/dev/flask-vibe-coded.png" subtitle="Vibe coded Q2 2025 | Blog Post" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/heat-transfer-ice/#solar-thermal-power" title="Three Body x Flask" image="/blog_img/data-experiments/gosolar-eu-ui.png" subtitle="Go Solar PoC - Vibe coded Q2 2026 | Blog Post" >}}
{{< /cards >}}

> People go to places like `PVWatts`, i just prefered to check my own and be a nerdy with FFT 

#### Serverless

Im not forgetting the [CSR learnings](https://jalcocert.github.io/JAlcocerT/csr-and-js/) from last year.

And its great that ideas like `multibodysystemdynamics.pages.dev` or `aegis-freedom.pages.dev` can be shipped in ~1h.

But...there is more to serverless.

Is in not just static things, but services that need a server, somewhere.

Just that you dont manage it for once.

1. Ive enjoyed using **Cloudflare R2** for s3 compatible object storage.

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/hugo-pocketbase-and-r2/" title="CF R2 x Weds" image="/blog_img/web/agujapunto-r2-firebase/r2-101.png" subtitle="Launching the wedding project this year with R2 integration | Post" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/hugo-pocketbase-and-r2/" title="CF R2 x PB" image="/blog_img/web/agujapunto-r2-firebase/r2-101.png" subtitle="Previous year I tested Cloudflare R2 with PB| Post" >}}
{{< /cards >}}

2. Combined with **firebase authentication + FireStore** for my first ever public launch.

> Pulling registered users from those tables and setting automatic emails campaigns *(lean DRIP)* [with Mailtrap and GHA](https://jalcocert.github.io/JAlcocerT/iterating-and-improving-a-micro-saas/#mailtrap-orchestrated-via-gha) was so cool

> > The magic happens at [this gha workflow](https://github.com/JAlcocerT/slubne-chwile-y26/actions/workflows/drip.yml)

Plus a cool example of [lean engineering](https://jalcocert.github.io/JAlcocerT/lean/). 

No need for glue when there are no *data silos* by design.

{{< cards >}}
  {{< card link="https://github.com/JAlcocerT/slubnechwile-chwile-y26" title="Slubne-Chwile - Automated Sales Pipeline ↗" icon="github" >}}
{{< /cards >}}

So there we have also the...

3. Serverless **Lean DRIP email** sequences

Who would have thought that you can use GHA to send automatical emails for people who opt-in into your micro-SaaS.

With a cool template and API based.

{{< callout type="info" >}}
If you understand serverless as no back n forth required to get things done...
{{< /callout >}}

4. Creating invoices with `.json` via [the serverless SPA](https://github.com/JAlcocerT/serverless-invoices).

Which I deployed last year to `https://serverless-invoices.pages.dev/invoices?lang=en` 

At this [post](https://jalcocert.github.io/JAlcocerT/csr-and-js/#csr-examples).

It just keeps working with the power of CSR under the hood.

5. Betaflight pwa is just amazing *and discovering that PWAs can work offline has been inspiring*

6. Getting GoPro Telemetry embedded in a video via PWA & processed in your browser is also amazing

> Getting the optimum lap also calculated from your go pro's GPS, even more: `https://www.jalcocertech.com/tools/optimum-lap-calculator/`

{{< callout type="info" >}}
Raceroom has an SDK to read all life driving parameters. There are some OSS ones like [speed dreams](https://forge.a-lec.org/speed-dreams/speed-dreams-code/), [torcs](https://torcs.sourceforge.net/) and [carla](https://carla.readthedocs.io/en/latest/tuto_G_chrono/)
{{< /callout >}}

7. Last but not least, its crazy that we can have a real time **bike simulator** that can run in your browser, with the full physics and with nice graphs **thanks to [ThreeJS](https://threejs.org/)**

* https://app.multibodysystemsdynamics.com/drive?ramp=2.0&rack=30&bias=60&frame=baseline
* bike improved from [here](https://github.com/JAlcocerT/mbsd/tree/master/bike-real-time-simulator/ride-studio) to be part of the mbsd pwa
* Go-solar with aerothermia, [ICE simulations](https://github.com/JAlcocerT/mbsd/blob/master/z-fluid-mechanics/dinamica-gases-py.md) with vibrations and combustion embeded...

> Airshaper is inspiring with web CFD: `https://app.airshaper.com/simulations/cessna-public-3d-m-9f758c` https://airshaper.com/sample-simulations includes a [cesna](https://www.youtube.com/watch?v=bA7DjB_eq8Q) plane!

#### Server HomeLab Selfhosting

I have been still using my homelab

Just that the **focus** this year has been **stability**.

Specially around nextcloud for the family and friends and [with security in place](https://fossengineer.com/upgrade-nextcloud-php2shell/)

The crucial P3 Plus nvme with up to ~5000mb/s is doing good :)

I got a 1TB samsung 870 qvo as SO drive with up to ~560mb/s

I kept enjoying termix and since recently, also tmux, *ghostty and...[**herdr**](https://fossengineer.com/herdr-terminal-agent-multiplexer/)*:

```sh
sudo apt update && sudo apt install tmux -y
#git clone git@gitlab.com:fossengineer1/fossengineerpapermod.git ~/Desktop/fossengineerpapermod
```