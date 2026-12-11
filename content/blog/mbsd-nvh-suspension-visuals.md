---
title: "Suspension videos with mbsd"
date: 2026-11-19
draft: false
tags: ["MBSD v0-9-8 x Active Damping","LMS Filter","ccx","vibe modelling","PyVista"]
description: 'A light framework that can do stuff.'
url: 'visualizing-suspension-nvh'
---

**Tl;DR**

Geometry, time & Newtonian / [Lagrangian](https://multibodysystemsdynamics.com/glossary/lagrange-multiplier/) mechanics.

**Intro**

* WHY Im writting this post: *bc its so obvious to me that we are going to do [git native mechanical engineering](#pyvista) pretty soon*
* What [Ive learnt](#conclusions) with it: *Ive ended up getting to know about [PyVista](#pyvista), a recap of [fatigue](#fatigue-and-s-n),  and a nice though around [resonance](#about-resonance)*

Some months ago, `cc 4.6` was not there for [engine balance](https://github.com/JAlcocerT/engine-balance)

But...things have changed.

Still, I see that we are non un-stucked from Traditional engineering tools often make a project look like a document: *a large proprietary file contains geometry, parameters, solver state, and the latest result*.

{{< callout type="warning" >}}
That can be useful for interaction, but it makes the reasoning behind a design difficult to review, reproduce, diff, test, or reuse.
{{< /callout >}}

If we want to use *digital* agents for designing real stuf, we better be sure that decisions are inspectable AS CODE.

This is where all digital versus real engineering boundaries start to get difused

And if like me, you were into simulations, there are great opportunities.

Simulations are an environment that try to represent the physics of the real world

Then...we can have those digital agents with engineering hats having a goal that satisfy design constrans, as well as nature

Crazy

## MBSD OSS Fwk

Ive been following this roadmap, to get couple of **fully OSS MIT licensed** repos out there for rigid multi-body 2D and 3D

1. 
2. 

So what?

You can now experiment around [syspension types](#suspensions-types) and be thankful for people like [moorepants](https://github.com/moorepants/learn-multibody-dynamics) that has put together an OSS multibody book: https://moorepants.github.io/learn-multibody-dynamics/references.html

{{< youtube "o_ZJoXKoIIs" >}}

<!-- 
https://youtu.be/o_ZJoXKoIIs 
-->

Via [the web](https://multibodysystemsdynamics.com/open-source/): `https://github.com/JAlcocerT/multi-body` which uses all the goodies released publically at `https://github.com/JAlcocerT/mbsd-examples/releases/tag/v0.9.8`



## Suspensions Types

Suspensions: Double Wishbone, macpherson...

Yep, I was grasping the surface already

<!-- 
https://www.youtube.com/shorts/cx21pJaPVTc 
-->

{{< youtube "cx21pJaPVTc" >}}

<!-- https://www.youtube.com/watch?v=rRtGxJSCGCI -->

{{< youtube "rRtGxJSCGCI" >}}


{{< youtube "IiuDQhFgmq4" >}}

<!-- 
https://www.youtube.com/shorts/IiuDQhFgmq4 
-->

## Suspension Modelling

This is sth that we can do know very easily around the mbsd framework.

### Quarter car

Earlier this year I experimented (in 2D) around this:

![alt text](/blog_img/mec/quarter_car_damper_tradeoff.png) 

Yep, this is all around 1/4th of a full car

![alt text](/blog_img/mec/quarter_car_frfs.png)

Whats stopping us to do something bigger?

Actually nothing :)

> Now you have this simulator withing the PWA:


```sh
#cd multi-body/app
npm run release && make deploy
```

### Half car

The obvious next step

## Suspension design space

Because this is all **about topology**.

{{< youtube "azcqyTw-3Rg" >}}
<!-- https://www.youtube.com/watch?v=azcqyTw-3Rg -->

{{< youtube "X4PEVU7psMo" >}}
<!-- https://www.youtube.com/watch?v=X4PEVU7psMo -->

{{< youtube "aNxSigpIhxA" >}}
<!-- https://www.youtube.com/watch?v=aNxSigpIhxA -->

{{< youtube "gaelXhngh5A" >}}
<!-- https://www.youtube.com/watch?v=gaelXhngh5A -->

![alt text](/blog_img/mec/design_space_contours.png)

This chapter provides the "Engineering Conclusion" to the passive suspension story. 

By mapping the **Design Space** as a 2D surface rather than a single point, you have moved from explaining *how* a suspension works to explaining *why* different cars exist.

The visualization of the **Production Design Pockets** (Luxury, Family, Sport, Truck) is a masterclass in domain-specific insight.

It transforms abstract spring and damper values into recognizable market segments.

{{% details title="See How...🚀" closed="true" %}}

1. The Design-Space Contours: The Shape of Choice

The contour maps in Section 3 reveal the "topography" of suspension engineering.

* **The Bottom-Left "Comfort Oasis":** Your map clearly shows that the only way to reach premium comfort levels is by moving toward soft springs and low damping. 

* **The "Travel Penalty":** Highlighting that this comfort comes at the cost of **14 mm of RMS travel** is the crucial engineering constraint. It explains why a Mercedes S-Class cannot have the low, sleek silhouette of a Porsche 911—the physics of comfort demands a larger "working envelope."

2. The Pareto Fronts: The Wall of Physics

Section 4 provides the most rigorous takeaway for an NVH engineer:

* **The Steep Tradeoff (Comfort vs. Travel):** This is the "Hard Wall." You cannot have a soft-riding car with tight suspension packaging.

Every millimeter of room the stylist takes away from the wheel arch is a direct penalty on the passenger's spine.

* **The Shallow Tradeoff (Comfort vs. Road-Holding):** This is a profound "Secret of the Trade." 

It suggests that for most road-going passenger cars, **safety (grip) is a baseline requirement that is relatively easy to hit**, allowing the real engineering competition to happen on the "Comfort vs. Packaging" axis.

---

3. Technical Sanity Checks

1. **The Four Pockets (Section 5):** The $\zeta$ (damping ratio) values ($0.24$ to $0.62$) are perfectly aligned with industry standards. Showing that a **Truck** is nearly twice as damped as a **Luxury** car explains why trucks feel "abrupt" or "harsh" when unladen—they are tuned to control a massive payload, not a single driver.
2. **The "Goldilocks" Family Pocket:** Centering the default at $22\text{ kN/m}$ and $1500\text{ N}\cdot\text{s/m}$ anchors the entire series. It provides the "standard" against which all other designs are judged.
3. **The 4-D Context (Section 6):** Your acknowledgment that this is a 2D slice of a 4-D problem ($k_s, c_s, Road, Speed$) is the correct level of technical transparency. It prevents the reader from over-simplifying the result while providing a usable mental model.

{{% /details %}}

This chapter bridges the gap between **Simulation** and **Strategy.** 

You’ve shown that the "Best" suspension doesn't exist—only the best suspension for a **specific purpose.**

![alt text](/blog_img/mec/design_space_pareto.png)

> ⚠️ **Model layer & hypotheses.** Suspension chapters 1–3 use a
> **linear, 2-DOF, planar quarter-car** (two vertical coordinates
> `z_s, z_u` measured from static equilibrium) evaluated by
> **analytical NumPy matrix algebra** — *not* the 2D MBSD solver
> that the engine-NVH spine and the rest of this repo run on.
> Constant `M, C, K`; no bump-stops, friction, tyre-detachment, or
> non-linear damper curves; stationary stochastic road only. The
> MBSD solver returns in two places: (a) non-linear time-domain
> validation via the existing [`dynamic_terrain_wheel*.py`](../2D-Dynamics/examples/)
> scripts, and (b) the upcoming chapter 4 (active suspension)
> where the control loop is simulated in time. Full enumerated
> assumption list in FAQ §[Q9](#q9-whats-the-full-list-of-model-assumptions-for-the-suspension-chapters) below.

| # | Assumption | Failure mode |
|---:|---|---|
| 1 | **2-DOF planar quarter-car** (sprung `m_s` + unsprung `m_u`, vertical only) | not 1-DOF, not 3-DOF; misses body roll, pitch, warp |
| 2 | **Single corner** (one wheel of four) | misses cross-coupling, wheelbase comb filter — see Quarter-Car FAQ Q1 and Q6 |
| 3 | **Linear time-invariant** (constant `M, C, K`) | no operating-point dependence, temperature drift, age-related drift |
| 4 | **No bump-stops** (suspension treated as having unlimited travel) | reality usually clamps at ±50–80 mm; pothole / kerb impacts engage stops |
| 5 | **No tyre-leaving-ground** (linear model allows `F_tyre < 0`) | reality clamps at `F_tyre ≥ 0`; severe wheel-hop can detach the tyre |
| 6 | **No bushing / linkage friction** | small Coulomb friction at suspension joints adds a hysteresis loop in real measurements |
| 7 | **Linear damper** `F = c_s · ż` | real hydraulic dampers are `F ∝ ż^n` with `n ≈ 0.5–0.8`, plus rebound/compression asymmetry |
| 8 | **Reference-frame coordinates** (`z_s, z_u` measured from static equilibrium) | gravity already supports the static weight and does not appear in the dynamics; only oscillations about equilibrium are modelled |
| 9 | **Stationary stochastic road** (broadband PSD only) | discrete events (potholes, expansion joints) handled separately — see Road Profile FAQ Q5, Q6 |
| 10 | **Analytical linear math, *not* MBSD** | chapters 1–3 use NumPy linear algebra (matrix EOM, eigenvalue extraction, FRF by complex matrix solve). The 2D MBSD solver is **not used** here. It returns for: (a) non-linear time-domain validation via [`dynamic_terrain_wheel*.py`](../2D-Dynamics/examples/), and (b) the active-suspension chapter's control-loop simulation |

Each assumption is a deliberate choice for clarity and tractability; each has a known failure mode. 

Production NVH workflows usually relax #4 / #5 / #7 first (the bump-stop / tyre-detachment / non-linear-damper layer), then #2 (full-car coupling), and only escalate to MBSD when the linear story breaks down.

The same dimensional-reduction argument made in the [Dimensional Reduction reference chapter](2d-physics-dimensional-generalization.md)applies here: the suspension is genuinely 3D, but under #1, #2, #8 it factorises into a planar quarter-car analysis whose linear output (FRFs, RMS metrics) is exact within the stated hypotheses.

The 2D simulator is "not approximate" for these chapters; it's just *not used at all* — the analytical FRF is closed-form so the solver isn't needed.

### Active vs SemiActive suspension

https://jalcocert.github.io/JAlcocerT/notes/active-damping-is-control-theory-applied-to-vibration/

Final chapter of the suspension arc — active & semi-active suspension (skyhook + LMS) 

This chapter represents the "Zenith" of the suspension narrative. By demonstrating the **Skyhook** principle, you have transitioned from observing the limitations of physics to actively manipulating them.

The "Pareto Escape" isn't just a marketing term; as your hero plot shows, it is a mathematical relocation of the system's performance boundaries.

The distinction between **Active** (Skyhook) and **Semi-Active** (Karnopp) is the most critical takeaway for an engineer.

One represents the "Ideal" (Magic Carpet), while the other represents the "Practical" (MagneRide), and your framework correctly identifies the "switching cost" of the latter.

1. The Skyhook Intuition

The logic in Section 1 is the most powerful concept in the chapter.
* **Relative vs. Absolute:** By explaining that a passive damper "leaks" road force because it reacts to relative velocity, you've exposed the fundamental flaw of all steel-spring cars.
* **The "Sky" Anchor:** Visualizing the damper attached to an inertial frame (the sky) explains why active cars feel "level"—the body is essentially ignoring the wheel's frantic struggle with the road texture.

---

2. The Pareto Escape: *Seeing the Forbidden Zone*

Your "Hero Plot" in Section 3 is the definitive proof of the series.
* **The "Banana" and the "Line":** Showing the skyhook curve sitting *inside* the passive design cloud is a massive payoff. It proves that a skyhook car with $5\text{ mm}$ of travel is as comfortable as a luxury barge with $10\text{ mm}$ of travel.
* **Frequency-Selective Damping:** The FRFs in Section 2 show the "Magic"—the body-bounce peak ($1.3\text{ Hz}$) is crushed, but the high-frequency tail ($>5\text{ Hz}$) doesn't move. This is the definition of "having your cake and eating it too."

---

3. Technical Sanity Checks

1. **Karnopp’s Law (Section 4):** Your honesty regarding the semi-active result (being $4\%$ worse on Class B roads) is excellent. It highlights that **Switching Transients** are real. High-speed valves create "jerk" (the derivative of acceleration), which the human body is very sensitive to.
2. **The 12% Improvement:** A $12\%$ reduction in weighted RMS for a basic skyhook implementation on a smooth highway is a very realistic "First-Cut" engineering result. 
3. **The "Unified Stack" (Section 5):** This diagram is the master map of the entire e-book. It shows that whether it's an engine mount or a suspension strut, the math of **Transmissibility** is the king of NVH.

The "Suspension Arc" is now **Complete.** You have moved from a 2-DOF wheel to a mechatronic system that defies the traditional trade-offs of automotive engineering.

![alt text](/blog_img/mec/active_skyhook_frfs.png) 

See the active pareto comparison:

![alt text](/blog_img/mec/active_pareto_comparison.png)

**With "Active & Semi-Active Suspension" next, are you ready to show how the "Skyhook" algorithm can move a design point *off* the Pareto front and into the "Forbidden Zone" of low comfort AND low travel?** 

(This is the "Magic Carpet" effect that sells high-end cars!)

---

### NVH

Suspension NVH is an energy-transfer problem.

Road inputs enter through tires, pass through springs and dampers, excite chassis modes, and reach the passenger as motion, sound, or harshness. 

The question is not only how parts move, but how vibration travels.


## Conclusions

Apparently, some are having difficulties to find use cases when building is easier than ever.

{{< cards >}}
  {{< card link="https://consulting.jalcocertech.com" title="Consulting Services" image="/blog_img/entrepre/consulting.png" subtitle="Consulting - Tier of Service" >}}
  {{< card link="https://ebooks.jalcocertech.com" title="DIY via ebooks" image="/blog_img/entrepre/ebooks.png" subtitle="Distilled knowledge via web/ooks with free value." >}}
{{< /cards >}}

You can use these for:

* https://github.com/philenius/formula-student-germany-score-calculator
* https://dewesoft.com/blog/formula-student-vehicle-dynamics-model-validation
* https://github.com/TUMFTM/racetrack-database - Get popular circuit in case that you want to make such mass point lap time optimizations...or applying it with the mbsd core :)

Or to just...superseeding in 1h [like so](https://github.com/JAlcocerT/mbsd/tree/master/bike-real-time-simulator) what was a thesis around bike dynamics and the contact with the ground ~10y back

> Yes, superseeding, not just migrating from [matlab](https://github.com/JAlcocerT/Bike_dynamic_simulator) to [python](https://github.com/JAlcocerT/mbsd/tree/master/bike-real-time-simulator), that was possible [earlier this year](https://jalcocert.github.io/JAlcocerT/cycling-and-the-4-bars-mechanism/#bike-dynamics-thesis) already!

> > Now I got [a better tire model](https://multibodysystemsdynamics.com/case-studies/simulation-stiffness-tyre-delay/) that attemps to [predict Shimmy](https://multibodysystemsdynamics.com/case-studies/tyre-delay-shimmy/)

https://github.com/JAlcocerT/multi-body/tree/master/external/pyvista-use-cases/bike

I couldnt avoid to email again to [Gabe Morris](https://github.com/gabemorris12/mechanism) :)

Also to the creator of https://github.com/moorepants/learn-multibody-dynamics

> How great would have been to find such free resources when studying

The way it has [modelled the spur gear](https://www.youtube.com/shorts/Uj7jDkZsAzw) is quite impressive tbh

> > And email to `https://selfh.st/submit/`

There are **other oss mbsd fwks** with interesting potential to have a look:

* https://www.mbdyn.org/ - MBDyn graphical post-processor for blender
  * https://github.com/zanoni-mbdyn/blendyn
* https://github.com/pydy/pydy

* Some people put together mbd x fem - https://mbdfem.com/ 
- Project Chrono/PyChrono
- Exudyn
- Siconos
- OpenModelica
- [MBDyn](https://www.mbdyn.org/Team.html)
- preCICE

<!-- https://www.youtube.com/watch?v=NxZ1tf8J1oY -->

{{< youtube "NxZ1tf8J1oY" >}}

<!-- 
https://www.youtube.com/watch?v=4_Z05iMmDNU
 -->

{{< youtube "4_Z05iMmDNU" >}}

<!-- https://www.youtube.com/watch?v=eFGkopoCTYY -->

{{< youtube "eFGkopoCTYY" >}}


### The model x CARs

A [Kart is not a single mass](https://jalcocert.github.io/JAlcocerT/notes/a-kart-is-not-a-point-mass/). 

Same happens to cars.

`external/mbsd-freecad-shorts`

Whats good of a general model is that it can derive all kind of domain KPIs: *camber, toe, caster, KPI, scrub radious, [toe](https://www.youtube.com/shorts/Esx0MJM1Gqo)*

1. [AntiSquat](https://youtube.com/shorts/5EOrJvm1U6I?is=ATjShWVHuTw4fFl8)
2. [Roll Center](https://youtube.com/shorts/uX_OTOUDWL0?is=roQ1Ugx2VPVsQaTf)
3. bump steer
4. [kingping](https://www.youtube.com/shorts/26YqKi1mfxo)
5. [steering rate](https://www.youtube.com/watch?v=dZtjCkTWWn8)

<!-- https://www.youtube.com/watch?v=VbReLNi2JP4 -->

{{< youtube "VbReLNi2JP4" >}}

### Push vs Pull

<!-- https://www.youtube.com/watch?v=aIxheHwVNUM -->

{{< youtube "aIxheHwVNUM" >}}


This guy even made [its own piston](https://www.youtube.com/watch?v=QePFM4mAcIs)

---

## FAQ


There are awsome yt shorts around mechanisms, uploaded via pairdrop with some song, like:

This swivel [one](https://www.youtube.com/shorts/qFynt1r7fdg):

{{< youtube "j1chZ3gWCTM" >}}

<!-- 
https://youtube.com/shorts/j1chZ3gWCTM 
-->

[This](https://www.youtube.com/shorts/holIbm8Dnrg)

{{< youtube "j1chZ3gWCTM" >}}


[This](https://www.youtube.com/shorts/f4XyY6Ksu4k):

{{< youtube "j1chZ3gWCTM" >}}


This [100 mechanical movement](https://www.youtube.com/watch?v=nhd0NdZDjWw) or [this](https://www.youtube.com/watch?v=nhd0NdZDjWw) [artofrendering](https://www.youtube.com/@artofrendering/shorts)

[this](https://www.youtube.com/shorts/pgPKxjZwXQc) or [this](https://www.youtube.com/shorts/E5uDDiYWO9w)

{{< youtube "j1chZ3gWCTM" >}}

[this](https://www.youtube.com/watch?v=99X7DK1kQ68) which they use to promote their machinery parts business

this [withworth](https://www.youtube.com/shorts/9ghjDxqweW8)

this [artofrendering](https://www.youtube.com/@artofrendering/shorts)

### Hyperframes x Mechanisms

Beyond [fpv kpis](https://github.com/JAlcocerT/poc/tree/main/fpv-kpis/hyperframe-video), hyperframe and threejs can play well together:

Some people are building with:

1. Sticks
2. ThreeBBB
3. Raymarching signed distance fields (SDFs) in WebGL2

### How Different Types of Engine affect drivability

Does a v6 handles better then an I6 at the same curve?

Lets ignore power, how does weight distriution helps the lap time?

### Modelling the transient wheel behaviour

Shimmy?

Yes, one of those effects that appear when you stop considering whats not rigid as...sth deformable that lags

{{< youtube "gxQNnTxKYZM" >}}
<!-- https://www.youtube.com/watch?v=gxQNnTxKYZM -->

{{< youtube "GdubvhGUhzs" >}}
<!-- https://www.youtube.com/watch?v=GdubvhGUhzs -->

{{< youtube "hTUCwvvlATE" >}}
<!-- https://www.youtube.com/watch?v=hTUCwvvlATE -->


### Beam Theory x mbsd

Got inspired with [this video](https://www.youtube.com/watch?v=cUwp7mj6dYo) to apply beam theory to the whishone bars: *all around bringing [better physics guardrails](https://jalcocert.github.io/JAlcocerT/notes/physics-guardrails-make-ai-design-useful/) specially where [the rigid body assumption](https://jalcocert.github.io/JAlcocerT/notes/fem-begins-where-rigid-body-assumption-breaks/) breaks*

<!-- https://www.youtube.com/watch?v=cUwp7mj6dYo -->
{{< youtube "cUwp7mj6dYohTUCwvvlATE" >}}

> An awsome channel btw `https://www.youtube.com/@KevinHayward7/videos`

![alt text](/blog_img/data-experiments/fem-experiment.png)

When beam theory is not enough, you can **jump towards FEM analysis** of your suspension components, even the full car exo-structure:

{{< youtube "s-dV6CwVYxc" >}}

<!-- https://youtube.com/shorts/s-dV6CwVYxc -->

In this amazing video, you have inspirating for design decisions around making an UPRIGHT/knuckle:

<!-- https://www.youtube.com/watch?v=dtH9C0yxo2I -->

{{< youtube "dtH9C0yxo2I" >}}


{{< callout type="warning" >}}
For such complex geometry, you'll need FEM (CPU and RAM), not beam theory and its assumptions!
{{< /callout >}}

{{< youtube "-G53PEPOBKo" >}}

<!-- 
https://www.youtube.com/watch?v=-G53PEPOBKo
 -->

Thanks to that video I discovered that some people post their **car design as OSS**: https://grabcad.com/library/andre-cars-inverter-sportscar-1

Here they do a custom sportcar simulation with a **detailed tyre contact patch**: `https://appliedracingdynamics.com/`

{{< youtube "a4Ez2nISc8k" >}}

<!-- 
https://www.youtube.com/watch?v=f0ZobiOtSsM -->

{{< youtube "f0ZobiOtSsM" >}}

<!-- 
https://www.youtube.com/watch?v=-uXdLa2QnQ8 -->

{{< youtube "-uXdLa2QnQ8" >}}
<!-- 
https://www.youtube.com/watch?v=WkZ7lrLivNg -->

{{< youtube "WkZ7lrLivNg" >}}
<!-- 
https://www.youtube.com/watch?v=8zrWq6obcMo -->

{{< youtube "8zrWq6obcMo" >}}
<!-- 
https://www.youtube.com/watch?v=uV7wEIR0BVU -->

{{< youtube "uV7wEIR0BVU" >}}

<!-- https://www.youtube.com/watch?v=RcaTFWFnhhc -->

{{< youtube "RcaTFWFnhhc" >}}

<!-- https://www.youtube.com/watch?v=xKlxfBhVdBM -->

{{< youtube "xKlxfBhVdBM" >}}

<!-- https://www.youtube.com/watch?v=lNInCfCkrkE -->

{{< youtube "lNInCfCkrkE" >}}

<!-- https://www.youtube.com/watch?v=Qmiu1OgooJw -->

{{< youtube "Qmiu1OgooJw" >}}

<!-- https://www.youtube.com/watch?v=EcPkuJLBqME
-->

{{< youtube "EcPkuJLBqME" >}}

<!-- 
https://www.youtube.com/watch?v=lmgaWls7c64
https://www.youtube.com/watch?v=X2xJDFXm7GE
https://www.youtube.com/watch?v=iwfp6nENJQ0
https://www.youtube.com/watch?v=_h6CYD1dssU
 -->

https://www.youtube.com/watch?v=yU1q0dfvthE
https://www.youtube.com/watch?v=WWrmyok4ZOw
https://www.youtube.com/watch?v=vZARRcd3_Yc
https://www.youtube.com/watch?v=iYOmXrRyguQ
https://www.youtube.com/watch?v=YTOdVanVlac
https://www.youtube.com/watch?v=DeuzocXKxHQ
https://www.youtube.com/watch?v=LEJ2GTukKqQ
https://www.youtube.com/watch?v=1ay3cqrmCz0
https://www.youtube.com/watch?v=Dq7JOzg5JAA
https://www.youtube.com/watch?v=gRdz6dq1uNA
https://www.youtube.com/watch?v=HeclLbsRHbc
https://www.youtube.com/watch?v=feu6-6unarM

https://www.youtube.com/watch?v=9l5kblTXpKY
https://www.youtube.com/watch?v=IQe59w0VPp0

{{< youtube "_h6CYD1dssU" >}}

{{< youtube "iwfp6nENJQ0" >}}


{{< youtube "lmgaWls7c64" >}}

{{< youtube "X2xJDFXm7GE" >}}

<!-- https://www.youtube.com/watch?v=NlEJi2x3gzM -->

{{< youtube "NlEJi2x3gzM" >}}

Here you can see how to place a custom push rod:

<!-- 
https://www.youtube.com/watch?v=uJSgTbthTtE 
-->

{{< youtube "uJSgTbthTtE" >}}

### Fatigue and S-N



### About Resonance

A 1D system can resonate *when excited* in one particular way

A 'real' one, aka discretized to N dimensions, in N ways.

and we are...N dimensional, arent we?

> Think how this applies to the people you bring next to you :)

### Steering vs Turning

Wouldnt it be nice to know how much your steer input makes the car accelerate into the turn?

<!-- 
https://www.youtube.com/shorts/nvphBAYeAVo
-->

{{< youtube "nvphBAYeAVo" >}}

### Gears

<!-- https://www.youtube.com/watch?v=ySlAhz1s1To -->

{{< youtube "ySlAhz1s1To" >}}


### PyVista

The freecad flow on top of the mbsd-core is nice

But i got to know about: https://pyvista.org/ that allow for 3d Plotting withing python itself.

Why it matters to me?

Well...

Design should have the reproducibility practices of software and science, not the document-centric workflow of proprietary CAD.

Or, more practically...

> **Git-native mechanism engineering**: executable models, reproducible experiments, automated verification, and CAD/FEM interoperability.


{{< callout type="info" >}}
You can do cool .blend files bringing the FEM simulation results
{{< /callout >}}

### ThreeJS x Rapier

There is nothing stopping you from using godot, unreal engine or unity

rapier would be for collisions

But im keeping threejs as the base of the pwa: `https://app.multibodysystemsdynamics.com/drive?ramp=2.0&rack=30&bias=60&frame=baseline&road=flat&mode=free&circuit=loop`

---

## Related Posts

Deepen your multi-body dynamics knowledge:

- [OOP 101 for Engineers - Pendulum x 3Bodies](https://jalcocert.github.io/JAlcocerT/object-oriented-programming-101/)
- [Engineering 101](https://jalcocert.github.io/JAlcocerT/engineering-101/)
- [Engine videos](https://jalcocert.github.io/JAlcocerT/visualizing-engine-nvh/)
