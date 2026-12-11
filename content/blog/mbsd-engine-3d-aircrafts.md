---
title: "3D Dynamics - Vibrations and aircrafts"
date: 2026-10-26T10:20:21+01:00
draft: false
tags: ["Mechanical Engineering","MBSD v0-9-0 x Airplanes Engine Mount","ULM/PPL","OpenCFD"]
description: 'Simulating before jumping to a plane. (AeroSandbox vs OpenFOAM) x STL'
url: 'aircraft-engine-analysis'
---

**Tl;DR**

The moment 2D mechanics is not enough.

**Intro**

* WHY Im writting this post: *Bc I want to fully understand all 3d effects and [CFD](#cfd) that will affect me during my ULM/PPL prep and as a way to test my mbsd oss fwk*
* What [Ive learnt](#conclusions) with it: *Ive ended up simulating [how an RC plane works from its STLs](https://github.com/JAlcocerT/multi-body/tree/master/external/pyvista-use-cases/plane), with Aerosandbox, Paraview,...*

The dimension reduction worked great for cars.

But how about airplanes?

Can we use [2D or 3D is a must](#summary-2d-vs-3d-for-aircraft)?

## 3D Dynamics x Airplanes

While 2D is the "speed king" for automotive refinement, the airplane use case is where the **Dimensional Reduction Lemma** finally hits a hard wall. 

In an aircraft, you aren't just sitting on a chassis that moves up and down; you are strapped to a power plant that is physically trying to twist the entire airframe.

For an airplane, **3D is a must** for three primary reasons:

1. The Gyroscopic Precession (The "Cross-Axis" Moment)

A spinning propeller and crankshaft act as a giant gyroscope. 

In a car, the chassis stays relatively level. 

In a plane, you are constantly pitching (climbing/diving) and yawing (turning).

* **The Physics:** If you have a massive propeller spinning at 2500 RPM and you suddenly kick the rudder to **yaw** the plane left, the gyroscopic effect generates a massive **pitch** moment that tries to pull the nose up or down.

* **The Solver Requirement:** This is a cross-product effect ($\vec{M} = \vec{\omega} \times \vec{L}$).

{{< callout type="warning" >}}
Since it couples the rotation of one axis to a moment in another, it cannot be modeled in a single 2D plane
{{< /callout >}}


2. Thrust-Moment Coupling

In our 2D engine model, we focused on "shake" (inertial forces). In an airplane, the **Thrust** is a massive constant vector acting along the $z$-axis (the one we ignored in 2D).

* **The Offset:** If the engine is mounted even slightly above or below the center of gravity of the wing or fuselage, that thrust creates a permanent **pitching moment**.

* **Engine Mounts:** Airplane mounts (often called "Lord mounts") have to handle this constant axial tension/compression while still isolating the $1\times$ and $2\times$ vibration from the cockpit. A 2D model literally cannot see the $z$-axis thrust.

3. Six-Degree-of-Freedom (6-DOF) Airframe Response

In a car, "Ground" is a stiff, heavy chassis.

In a plane, the "Chassis" is a lightweight, flexible aluminum or carbon fiber tube.

* **Complex Transmissibility:** An engine vibration might start as a vertical shake at the nose, but because the fuselage is long and flexible, it might manifest as a **tail-wagging** vibration at the rear. 

* **The Mount Matrix:** Airplane mounts are often arranged in a "ring" or "dynafocal" configuration, where the mounts are angled so their focal point is the engine's CG. This makes the $K$ (stiffness) matrix a dense 6×6 block that couples every single translation to a rotation.

| Feature | 2D Multi-Body | 3D Multi-Body |
| :--- | :--- | :--- |
| **Piston Inertia** | Perfect | Same |
| **Combustion Force** | Perfect | Same |
| **Propeller Thrust** | **Hidden** | Visible |
| **Propeller Gyroscopics** | **Impossible** | Required |
| **Tail-Wagging (Yaw)** | **Impossible** | Required |

If you are designing the **internal balance** of the engine (e.g., "Do I need counterweights on this Lycoming O-360 crankshaft?"), the **2D phasor framework** is still the best and fastest tool. 

But the moment you want to know **"Will the pilot feel a vibration in the rudder pedals during a steep turn?"**, you have to leave the 2D world and embrace the full **6-DOF 3D dynamics**.

### MBSD 0-9-0 Simulation

Coming from [the 0-8-0 release](https://jalcocert.github.io/JAlcocerT/starting-with-3dprinting/#mbsd), its time for the 0-9-0 where we take a good foundation around [quaternons](jalcocert.github.io/JAlcocerT/cad-design-mbsd/#about-euler-angles)

```sh
scp jalcocert@192.168.1.2:/home/jalcocert/multibody-tests/v-0-8-1-concerns.md . 
```

I got inspired by this project's roadmap: `https://dbackup.app/roadmap/`

In fact, thats sth i want to have in each of my project soon, with a `/changelog` as well, that feeds from the same the repo has.

No [open fatigue](https://openfatigue.ai/) around here.

{{% details title="For the 0-9-0 was like 🚀" closed="true" %}}

```sh
#http://192.168.1.2:3034/hermesagent/mbsd/src/branch/oss-core-2d/web
cd /home/jalcocert/Desktop/mbsd-framework/mbsd-core

git switch main
git merge --ff-only v0.9.0-dev
git tag -a v0.9.0 -m "MBSD Core v0.9.0"
git push origin main
git push origin v0.9.0

awk '
  /^## v0\.9\.0 / { found=1; next }
  /^## / && found { exit }
  found { print }
' CHANGELOG.md | gh release create v0.9.0 \
  --repo JAlcocerT/mbsd-core \
  --verify-tag \
  --title "MBSD Core v0.9.0 - Spatial Translational Dynamics" \
  --notes-file - \
  --latest
```

Then examples:

```sh
cd /home/jalcocert/Desktop/mbsd-framework/mbsd-examples

git switch main
git merge --ff-only v0.9.0-dev
git tag -a v0.9.0 -m "MBSD Examples v0.9.0"
git push origin main
git push origin v0.9.0

awk '
  /^## v0\.8\.0 / { found=1; next }
  /^## / && found { exit }
  found { print }
' CHANGELOG.md | gh release create v0.9.0 \
  --repo JAlcocerT/mbsd-examples \
  --verify-tag \
  --title "MBSD Examples v0.9.0 - Spatial Translational Dynamics" \
  --notes-file - \
  --latest
```

The remaining roadmap: fixed-orientation constrained translational dynamics

5. [0.9.0](https://github.com/JAlcocerT/mbsd-core/releases/tag/v0.9.0): ~~real rotational dynamics and orientation integration~~
6. 0.9.1: rotational joints, forces and torques.
7. 0.9.2: 2D/3D API symmetry, documentation and API freeze.
8. 1.0.0: stable minimal 2D/3D kinematics and dynamics.

v0.8.1 contains no dynamics. All four v0.8.0 concerns are now addressed:

- Contradictory drive value/velocity laws are rejected.
- Trajectory diagnostics compare pose derivatives with reported linear and angular velocities.
- model_id identifies structure; excitation_id identifies sampled drive behavior.
- Highly underconstrained systems use rank-aware minimum-norm projection.
- Nested result validation remains fully hardened.

Verification:

- Core: 95 tests passed.
- Examples: 28 tests plus all runnable examples passed.
- Ruff, builds, Twine and isolated wheel smoke tests passed.
- Both dev branches are clean.

Latest commits:

- Core: 3c81df0
- Examples: 7a4c19c

And yes: the former 0.8.2 dynamics preview belongs in 0.9.0. After releasing 0.8.1, we should create a fresh v0.9.0-dev from it and selectively bring over the useful old dynamics work rather than releasing v0.8.2-dev.

All six findings are addressed on v0.8.1-dev.

- Correct rotating-frame centrifugal, Coriolis and Euler forces.
- Correct physical reaction sign: -Cq.T @ lambda.
- Reject non-unit quaternions and invalid/mismatched diagnostics.
- Export and validate unit-separated spatial residual metrics.
- Include CAM and point-on-line Jacobian time derivatives.
- Clearly label the spherical example as an underdetermined kinematic path.

Verification:

- Core: 101 tests passed.
- Examples: 28 tests and all examples passed.
- Ruff, builds, Twine and isolated-wheel smoke tests passed.
- Both repositories are clean.

No spatial dynamics was added. 

That work starts with the fresh v0.9.0-dev line after releasing 0.8.1.

All five videos and `engine-gallery.mp4` (placed at `multi-body/external/mbsd-freecad/exports/engine-gallery.mp4`) were rebuilt and verified.

Re-render with:

```sh
make inline-engine-videos
make engine-reel
```


Prepared the paired 0.9.0 release candidate across mbsd-core and mbsd-examples.

Key changes:

- Added restricted simulate_fixed_orientation() spatial translational dynamics.
- Added world-frame force descriptors, accelerations, multipliers, and physical reactions.
- Added position-, velocity-, and acceleration-level diagnostics.
- Added strict dynamic-result JSON schema and reader.
- Added optional coordinate-drive acceleration laws.
- Replaced fixed-step derivative validation with adaptive Richardson estimation.
- Made spatial result arrays read-only and strengthened in-memory validation.
- Clarified and renamed rotating-frame pseudo-force handling while retaining compatibility.
- Added analytic force-driven and constrained-translation examples.
- Updated versions, lockfiles, changelogs, compatibility manifests, CI references, documentation, and the roadmap.

Important files:

- spatial dynamics implementation (mbsd-core/src/mbsd/spatial/dynamics.py)
- spatial builder API (mbsd-core/src/mbsd/spatial/builder.py)
- Core changelog (mbsd-core/CHANGELOG.md)
- force-driven example (mbsd-examples/examples/spatial_force_driven_translation.py)
- constrained translation example (mbsd-examples/examples/spatial_constrained_translation.py)
- roadmap (roadmap.md)

Validation completed:

- Core: 112 passed
- Examples: 31 passed
- Ruff passed in both repositories.
- Full example workflow passed.
- Built mbsd-0.9.0 wheel and source distribution.
- Built mbsd_examples-0.9.0 wheel and source distribution.

The release boundary remains explicit: *no quaternion integration, torque response, offset-COM dynamics, contact, or coupled six-DOF rotational dynamics.*

**MBSD 0.9.0** — Spatial Translational Dynamics

The release boundary should remain explicit: *it is spatial because translation can occur along arbitrary 3D directions, but it does not yet include rotational dynamics, torque response, quaternion integration, offset-center-of-mass effects, contact, or fully coupled 6-DOF motion.*

{{% /details %}}

I put together [an engine lab](https://github.com/JAlcocerT/mbsd/tree/master/integrated-engine-lab) around the old mbsd fwk with [some typst reports](https://github.com/JAlcocerT/mbsd/tree/master/integrated-engine-lab/physical-layout-atlas)

But it was about time to try [freecad around the new multi-body](https://github.com/JAlcocerT/multi-body/tree/master/external/mbsd-freecad):

{{< youtube "3W7d2ajYpPI" >}}

<!-- https://youtu.be/3W7d2ajYpPI -->

With the next version:

{{< youtube "mFcojiog0S4" >}}

<!-- 
https://youtu.be/mFcojiog0S4 -->


{{< cards >}}
  {{< card link="https://github.com/JAlcocerT/mbsd-core" title="mbsd Core OSS ↗" icon="github" >}}
  {{< card link="https://github.com/JAlcocerT/poc_webs_magnet" title="Web Audit Magnet ↗" icon="github" >}}
{{< /cards >}}

> https://app.multibodysystemsdynamics.com/?demo=slider-crank&r=0.35&l=1.15&e=0&rpm=60&steps=241


#### V6 x Plane

Created roadmap-v6-airplane.md (multi-body/external/mbsd-freecad/roadmap-v6-airplane.md).

The physics needs one clarification: acceleration along one axis does not automatically cause rotation around another. Cross-axis rotation needs:

- A force acting away from the aircraft’s center of mass.
- Engine or propeller reaction torque.
- Gyroscopic reaction from pitching/yawing a spinning propeller.
- Asymmetric aerodynamic forces.
- Inertial-axis coupling.

MBSD 0.9.2 is ready for a useful demonstration where the entire aircraft is one rigid body and engine/propeller effects are documented input loads. It supports translation, quaternion rotation, full inertia tensors, offset forces, torques, and Euler gyroscopic terms.

It is not ready to dynamically couple separate pistons, crankshaft, propeller, mounts, and airframe. 


{{< callout type="warning" >}}
Those require the planned `0.9.3` coupled six-DOF foundation and especially `0.9.4` constrained rotational dynamics.
{{< /callout >}}


The roadmap proposes seven scenarios, including:

- Centered versus offset thrust.
- Pitch producing gyroscopic yaw.
- Yaw producing gyroscopic pitch.
- Engine spin-up producing roll reaction.
- Idealized V6 shaking.
- A combined take-off sequence.
- Reversible spin and manoeuvre directions to verify every torque sign.

<!-- 
https://youtu.be/9gR15loGB1I 
-->

{{< youtube "9gR15loGB1I" >}}

#### V6 x Plane x 0-9-4

After releasing the next bit *towards the v1.0*:

<!-- https://youtu.be/XqoFzL-wUiA -->

{{< youtube "XqoFzL-wUiA" >}}


---

## Conclusions

Who could have guessed: *for bicycles and for airplanes we have to level up the modelling to 3D*

{{< cards >}}
  {{< card link="https://consulting.jalcocertech.com" title="Consulting Services" image="/blog_img/entrepre/consulting.png" subtitle="Consulting - Tier of Service" >}}
  {{< card link="https://ebooks.jalcocertech.com" title="DIY via ebooks" image="/blog_img/entrepre/ebooks.png" subtitle="Distilled knowledge via web/ooks with free value." >}}
{{< /cards >}}



---

## FAQ


### Preparing the Practical

After passing the [theoretical exam for ULM/PPL](https://jalcocert.github.io/JAlcocerT/engineering-102/#prep-ulm-x-ppl):

```sh
cd ./poc/ulm-ppl #https://ulm-ppl-test.pages.dev/
```

> `https://jalcocertech.com/ulm-ppl`

You will need to review the awsome series from `Mi Rincon Aeronautico`: https://www.youtube.com/playlist?list=PLJZONA27OlBqEmWMyuyXD6p1xiFxQXk_K who is now [building an ICP](https://www.youtube.com/@mirinconaeronautico3020)

<!-- 
https://www.youtube.com/watch?v=TPko_rVc0sY&list=PLJZONA27OlBqEmWMyuyXD6p1xiFxQXk_K&index=20
https://www.youtube.com/watch?v=rPCMsYS-4oE&list=PLJZONA27OlBqEmWMyuyXD6p1xiFxQXk_K&index=1&pp=iAQB -->

{{< youtube "rPCMsYS-4oE" >}}

<!-- www.youtube.com/watch?v=ijI3iOOcEog -->

In [the US some ppl](https://www.youtube.com/watch?v=VZirEFp24-I) pass the practical in ~2weeks

{{< youtube "ijI3iOOcEog" >}}

### Outro

A very nice project from Neuronautics:

{{< youtube "TiTb08qBEKY" >}}

<!-- 
https://www.youtube.com/watch?v=TiTb08qBEKY -->
<!-- https://www.youtube.com/watch?v=qfWpPEgea2A -->

{{< youtube "qfWpPEgea2A" >}}


{{< youtube "rlLwSr-wIAg" >}}
<!-- 
https://www.youtube.com/watch?v=rlLwSr-wIAg -->



<!-- engine starting
https://www.youtube.com/shorts/mzWr2ZGf7OU

https://www.youtube.com/watch?v=gmV4qwLfOMY
derivatives

The Trillion Dollar Equation
https://www.youtube.com/watch?v=A5w-dEgIU1M
 -->
<!-- 
https://www.youtube.com/shorts/D8Q0Y6R4NiI -->

#### CFD

Got to know about: https://github.com/peterdsharpe/AeroSandbox

As a lighter alternative than [OpenFOAM](https://jalcocert.github.io/JAlcocerT/fluids/#oss-programs-and-python-libraries-for-fluid-mechanics) (with tradeofs, ofc)

> Aircraft design optimization made fast through computational graph transformations (e.g., automatic differentiation). Composable analysis tools for aerodynamics, propulsion, structures, trajectory design, and much more.

{{< callout type="info" >}}
Ive tested out with some [dron simulations](https://github.com/JAlcocerT/multi-body/tree/master/external/pyvista-use-cases/drone)
{{< /callout >}}

Unlike the rigid solid simplifications, to do sth valuable with fluids, we need time and also point per point analysis

![alt text](/blog_img/data-experiments/blade-resolved-case-0.12s.gif)

{{< callout type="warning" >}}
This means that CFD simulations are expensive computationally!
{{< /callout >}}

Expensive as [this](https://github.com/JAlcocerT/multi-body/blob/master/external/pyvista-use-cases/drone/48-transient-blade-resolved-cfd/learnings.md): 0.005s of simulation took 10min, 0.12s took 98min and 7.7gb of space for [a dron propeller flow](https://www.youtube.com/watch?v=mNsjqgwPZNM)

{{< callout type="info" >}}
With the mesh I chose: ~1s -> 1000min -> 80gb
{{< /callout >}}

You can still follow this: question + model + assumptions + executable setup + result + validation + limitations + next decision

Be smart, use a fidelity ladder, rather than the most expensive model from the beginning, like: analytical estimate
→ reduced-order model
→ steady CFD
→ transient CFD
→ resolved geometry and turbulence
→ coupled multiphysics or FSI

For visualizations, i got to know ParaView: https://www.paraview.org/

#### FPV KPIs x CFD

You can blend such [fpv-KPIs](https://github.com/JAlcocerT/poc/tree/main/fpv-kpis) that I put together few weeks back

With the CFD based:


#### M2


Trying for the first time the mac ecosystem was also interesting with a M2 CPU: from blender renders, to [CFD](https://github.com/JAlcocerT/multi-body/tree/master/external/pyvista-use-cases/drone/48-transient-blade-resolved-cfd) and some [rust desktop with the bike](https://github.com/JAlcocerT/multi-body/tree/master/external/pyvista-use-cases/bike/16-rust-desktop-app)

{{< callout type="warning" >}}
OpenFOAM needs an Ubuntu VM for macs (compile OpenCFD), and tap for brew to start liking Calculix/gmsh, its not an out of the box experience like in linux
{{< /callout >}}

The `maxCo` settings matter for ![the experiments](https://github.com/JAlcocerT/multi-body/blob/master/external/pyvista-use-cases/drone/48-transient-blade-resolved-cfd/work/m2-co1-visuals/wake-development.gif), in case that you are trying to compare the performance of the platforms

{{< callout type="info" >}}
M2 + Multipass was x2 faster than 5600G + Ubuntu thanks to its unified RAM bandwith 
{{< /callout >}}

{{< callout type="info" >}}
my x300 allow thought for 48c and 48d FEM experiments for upright, which required up to 37gb ram
{{< /callout >}}

{{< youtube "o_ZJoXKoIIs" >}}

<!-- 
https://youtu.be/o_ZJoXKoIIs 
-->

{{< youtube "ibawvCZHJ2g" >}}

<!-- 
https://youtu.be/ibawvCZHJ2g
 -->


---

## Related Posts

Deepen your multi-body dynamics knowledge:

- [OOP 101 for Engineers - Pendulum x 3Bodies](https://jalcocert.github.io/JAlcocerT/object-oriented-programming-101/)
- [Engineering 101](https://jalcocert.github.io/JAlcocerT/engineering-101/)
- [Engine videos](https://jalcocert.github.io/JAlcocerT/visualizing-engine-nvh/)