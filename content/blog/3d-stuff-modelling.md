---
title: "3D (Vibe) Modelling"
date: 2026-12-17
draft: false
tags: ["Blender","OpenSCad vs CadQuery","ThreeJS & BabbylonJS","ArchViz","CADcraft"]
description: 'From Digital Modelling to 3D Printing 101 with SketchForge'
url: '3d-modelling-101'
---


**Tl;DR**



**Intro**

* WHY Im writting this post: *bc I wanted to try SketchForge and the mbsd with beam theory*
* What [Ive learnt](#conclusions) with it: *Ive ended*


https://github.com/ad3m3r5/scratch-map?tab=readme-ov-file
https://github.com/papyDoctor/openscad-shape25 An OpenScad libray that add curved chamfers (concave and convex) to polygons

https://github.com/JAlcocerT/SketchForge-3D

A local-first browser 3D design editor for building, cutting, importing STL files, and exporting models.

![fpv stand STL x sketchforge](/blog_img/mechanics/fpv-stand.png)


 A local-first 3D design editor that runs in your browser.
 
A local-first browser 3D design editor for building, cutting, importing STL files, and exporting models.
{{< cards cols="2" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/octoprint" title="Octoprint | Docker Config 🐋 ↗" >}}
  {{< card link="https://github.com/JAlcocerT/Home-Lab/tree/main/sketchforge" title="SketchForge 3D | Docker Config 🐋 ↗" >}}
{{< /cards >}}


## Blender

```sh
#choco install blender --version=4.2.2 -y
#  choco info blender --local-only                                  
#brew install --cask blender #this got me the latest 5.1
```

### Home-Styling




---

## Conclusions



---

## FAQ



---
title: "Using Blender for Sewing"



https://www.youtube.com/watch?v=Kr032PHqc4E&t=3s

**TL;DR**

Why not combining [blender](https://jalcocert.github.io/JAlcocerT/using-blender-with-ai/) with [knitting patterns](https://jalcocert.github.io/JAlcocerT/knitting-pattern-calculator/)?

**Intro**

* WHY Im writting this post: bc the latest LLMs are getting very good at 3D
* What [Ive learnt](#conclusions) with it: *Ive ended*


 The Open Source (OSS) EcosystemProfessional designers who want to maintain the "geometric rigor" of a pattern while using free software usually use a specific pipeline:Seamly2D / Valentina: These are the gold standards for OSS pattern making. They are parametric, meaning if you change a "waist" variable from $70cm$ to $75cm$, the entire pattern geometrically updates itself. You can export these as SVGs or DXFs.Blender (The Visualizer): You can import your Seamly2D patterns into Blender. Once inside, you use the "Sewing" feature in the Cloth physics tab to "pull" the 2D pieces together around a 3D mannequin (avatar).

---

## Conclusions


## FAQ


### Python x OpenSCAD

* https://github.com/SolidCode/SolidPython

---

## Related Posts

Explore related optimization and tinkering projects:

- [Just Data Animations x Kilo Code](https://jalcocert.github.io/JAlcocerT/ai-scripts-and-animated-data/)
- [Dron Telemetry 101](https://jalcocert.github.io/JAlcocerT/betaflight-dron-telemetry/)
- [FEM and a Self-Optimizing design loop](https://jalcocert.github.io/JAlcocerT/fem/)
