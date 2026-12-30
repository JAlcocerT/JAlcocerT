---
title: "Controlling: cars, bikes and heat pumps or whatever"
date: 2027-01-01
draft: false
tags: ["MBSD x 3D Simulation","PID vs LQR","FRF vs Transfer Function","Optimization","PySymverse","Nyquist vs Bode","casADI vs SymPy","sg90"]
description: 'From Control/System Theory, SISO, MIMO...to Hydronic design?'
url: 'pid-controlling'
math: true
---

**Tl;DR**

How different control theory from my automatic watering setup for crop intelligence?

**Intro**

* WHY Im writting this post: 
* What [Ive learnt](#conclusions) with it: *Ive ended*

Be a system theory pro with PIDs?

<!-- https://www.youtube.com/watch?v=dFudZiQ5ocY -->

{{< youtube dFudZiQ5ocY >}}

How could I not play by opening and closing windows to see how the temp/humidity that [the PicoW and/or the ESP32 are pusshing via MQTT](https://github.com/JAlcocerT/RPi/tree/main/Z_MicroControllers/dht-webapp)

Yea, that kind of [setup that you do when you are so bored](https://jalcocert.github.io/JAlcocerT/plants-102-and-iot/#current-setup-mqtt-dht22-pgsql).

Then...for some reason, I thought about [calculus](https://jalcocert.github.io/JAlcocerT/calculus-101/) with its [ODE's](https://jalcocert.github.io/JAlcocerT/calculus-101/#ode---ordinary-differential-equations), control theory, the frequency domain and transfer functions...

what?

## System Theory

The relationship between the sensors, the window motor, and the air inside is a classic example of **Control Theory**, which is a major branch of **Systems Theory**.

{{< callout type="warning" >}}
You might travel to the world of frequencies and [FFT](https://jalcocert.github.io/JAlcocerT/inline-4-engine-balance/#fast-fourier-transform)
{{< /callout >}}

Here is how the two relate to a greenhouse project:

1. Systems Theory: The "Big Picture"

Systems theory is the study of how different parts interact to create a whole. 

In your case, the "System" isn't just the greenhouse; it's an interconnected web:

* **The Environment:** Sun, outside wind, and ambient temperature.
* **The Plant:** The physical structure and the actual biological plants (which breathe and release moisture).
* **The Hardware:** Sensors, motors, and windows.

Systems theory looks at **emergent behavior**. 

For example, if you open the window to lower heat (Temperature System), you accidentally drop the moisture levels (Humidity System).

Systems theory helps you understand that you can't change one knob without affecting the other.

2. Control Theory: The "Action"

Control theory is the math and logic used to make that system behave the way you want.

It focuses on the **Feedback Loop**.

In your greenhouse, you are building a **Closed-Loop System**:
1.  **Sense:** The sensors measure the current state.
2.  **Compare:** The controller compares the "Actual" to your "Setpoint."
3.  **Compute:** The PID logic decides how much to move the window.
4.  **Actuate:** The motor moves the window.
5.  **Repeat:** The new temperature is sensed, and the loop starts over.

If you are only looking at one input (like your temperature sensor) to control one output (the window motor), that is a **SISO** system.

## The Acronyms of Control Theory

Engineers love these four-letter categories to describe how "busy" a system is:

* **SISO (Single-Input Single-Output):** * *Example:* One temp sensor controlling one window. 
    * *Vibe:* Simple, classic PID territory.
* **MISO (Multiple-Input Single-Output):** * *Example:* Using a temp sensor **and** a light sensor to decide how far to open that one window.
* **SIMO (Single-Input Multiple-Output):** * *Example:* One temp sensor tells the system to open the window **and** turn on a fan at the same time.
* **MIMO (Multiple-Input Multiple-Output):** * *Example:* Temp and Humidity sensors controlling windows, fans, and a mister system all at once.
    * *Vibe:* Complex. This is where variables start "fighting" each other.

The **Transfer Function** is exactly that: a mathematical bridge that moves you from the **Time Domain** (where things are messy and involve calculus) to the **Frequency Domain** (where things are algebraic and much easier to manipulate).

Here’s why we do that:

1. Why Frequency Space? (The Laplace Transform)

In the real world (Time Domain), your greenhouse temperature changes according to an ODE.

Solving those usually involves integration, which is a pain. 

By using the **Laplace Transform**, we swap the time variable ($t$) for a complex frequency variable ($s$). 
* **Derivatives** in time become **multiplication** by $s$.
* **Integrals** in time become **division** by $s$.

This turns your "ODE" into a simple fraction, which is your **Transfer Function**, $G(s)$:

$$G(s) = \frac{Y(s)}{U(s)}$$

Where $Y(s)$ is your output (Temp) and $U(s)$ is your input (Window Position).

2. What the "Frequency" actually tells you

In a greenhouse, "frequency" isn't about radio waves; it’s about **response speed**.
* **Low Frequency:** Slow changes, like the sun moving across the sky over 12 hours. Your PID handles this easily.
* **High Frequency:** Rapid changes, like a sensor "flickering" or a sudden gust of wind. If your controller reacts too fast to these high frequencies, your window motor will jitter and burn out.

By looking at the transfer function in frequency space, you can design a **Filter** to ignore the high-frequency noise and only react to the actual temperature trends.

3. The "Bode Plot" (The ultimate ODE Diagram)

The **Bode Plot** is the king of frequency space diagrams. 

It shows:
1.  **Magnitude:** How much does the window movement actually affect the temp?
2.  **Phase:** How long is the "lag" between the window opening and the sensor feeling the drop?

If the lag (phase shift) is too big and your "Gain" (magnitude) is too high, the system will start oscillating wildly. This is called **Instability**, and the Bode Plot tells you exactly when it's going to happen.

4. Bringing it back to your Greenhouse

Even if you never write the $G(s)$ equation, you are "feeling out" the frequency response when you tune your PID:

* If you increase the **Integral (I)** term, you are improving the "Low Frequency" accuracy (making sure the temp hits the target eventually).
* If you increase the **Derivative (D)** term, you are trying to predict "High Frequency" changes (catching the temp before it overshoots).

**Why SISO is the "Gold Standard" for Beginners**

If you can treat your greenhouse as a **SISO** system, your life becomes much easier. 

Even if you have humidity sensors, many people choose to "ignore" them for the primary control logic and just run a **SISO PID loop** for temperature. 

They then treat humidity as a **"Safety Override"** (e.g., "If humidity > 90%, open windows regardless of what the temp PID says").

### The "Transfer Function" Concept

In a SISO system, control theorists often look for the **Transfer Function**. This is a mathematical shorthand (usually written as $H(s)$ or $G(s)$) that describes exactly how much the output changes for every unit of change in the input.

$$G(s) = \frac{Output(s)}{Input(s)}$$

Even without the math, you are essentially trying to "find" this relationship by tuning your PID gains. 

You're asking: *"If I move the window 10%, how many degrees does the temperature drop?"* 

That ratio is the heart of SISO control.

3. The "Black Box" vs. "White Box"

Do you need the equations at all? It depends on which box you pick:

* **White Box (Model-Based):** You use ODEs because you know exactly how the system works internally. You have equations for the thermal conductivity of the glass and the airflow of the vents.
* **Black Box (Data-Driven):** This is what you are doing with a PID. You don't care about the internal physics equations; you just watch the input (sensor) and the output (window) and adjust the "gains" until it works.

4. Why this matters for your Greenhouse

Because you are dealing with two variables (Temp and Humidity) but only one primary tool (the Windows), you are entering the world of **MIMO (Multiple-Input Multiple-Output)** control.

If you just use a simple PID for temperature, your humidity might go crazy. Control theory offers a few "hacks" for this without needing hard math:
* **Priority Logic:** "Keep temp at 75°F, UNLESS humidity drops below 40%, then close the windows, *but never while it is hot*." Without that last part it is dangerous: with strong sun, a closed greenhouse is an oven. In [my simulation](#the-greenhouse-with-numbers) that rule reached 50.6 °C.
* **Deadbands:** Don't move the windows if the temp is "close enough" (e.g., between 73°F and 77°F). This prevents your motors from wearing out by moving every time a cloud passes by.



### Ode Diagrams x Control Theory

ODE diagrams are foundational to **control theory**.

In this field, we aren't just interested in what a system *does*—we want to know how to *change* what it does.

Here is why they are essential and how they are used:

1. Visualizing System Stability

In control theory, the "health" of a system is defined by its stability. We use **Phase Portraits** to see if a system will return to its desired state after a disturbance.

* **Attractors (Sinks):** If the diagram shows all paths spiraling toward a center point, the controller is doing its job; the system is stable.
* **Limit Cycles:** These show up as closed loops, indicating the system is oscillating (like a thermostat constantly clicking on and off).
* **Divergence:** If the arrows point away from the target, the system is unstable and could potentially break or "run away."


2. Modeling Input-Output Relationships

Control theory relies heavily on **Block Diagrams**. Because an ODE describes the relationship between an input (like pressing a gas pedal) and an output (the car's speed), diagrams help map this flow.

* **The Plant:** The actual physical machine (represented by an ODE).
* **The Controller:** The logic we add to the system to correct errors.
* **Feedback Loops:** The diagram shows how the output is measured and fed back to the start to adjust the input. This is the "closed-loop" system that makes modern automation possible.


3. Simplified Analysis (The Transfer Function)

Instead of dealing with messy calculus, control engineers often transform ODEs into the **Laplace Domain**. This turns differential equations into algebraic ones.

* **Pole-Zero Plots:** This is a specific type of ODE diagram where we plot the "roots" of the equation on a complex plane. 
* **The Rule of Thumb:** If any "poles" (marks on the diagram) are on the right side of the vertical axis, the system is unstable. This allows engineers to see at a glance if a design is safe without running a single simulation.

Why use a diagram instead of just the math?

1.  **Intuition:** It’s easier to see a "loop" or a "spiral" than to interpret a string of exponential and trigonometric functions.
2.  **Communication:** In engineering teams, a block diagram serves as a universal language between software, mechanical, and electrical engineers.
3.  **Synthesis:** Diagrams allow you to "stack" systems. If you know the diagram for a motor and the diagram for a gear, you can literally snap them together to see the ODE of the entire machine.



### FPV PID

If you are into fpv drones, betaflight gives you control for the PID to set how the dron replies to your controls :)

<!-- https://youtube.com/shorts/tZ2Ku_vZ3qw -->


{{< youtube "tZ2Ku_vZ3qw" >}}

A drone is **MIMO**: four motors, and each one touches roll, pitch, yaw and lift. But Betaflight flies it with **three SISO loops**, one per axis.

The trick is the **mixer**. The loops ask for "some roll" or "some pitch", and a fixed table turns that into the right change on all four motors.

I took 48 minutes of black box from my iFlight 5 inch to check it:

* The mixer works: in flight, roll, pitch and yaw practically do not disturb each other.
* The pitch loop has a **[phase margin](#margen-de-fase) of 44°** at 12 Hz.
* That means about **10 ms of extra delay** would make it unstable. This is why too much filtering brings oscillations.
* In a model fitted to those flights, removing the D takes the margin from 40° to 4°.

![A real pitch move: what was asked, what each term did, and the four motors](/blog_img/mechanics/drone-pitch-move.png)

Feedforward gives the sharpest pushes, whenever the stick moves quickly. P corrects the error that is left, and D resists the rotation.

{{< callout type="warning" >}}
One quad, with the default tune. Do not copy gains from here to yours.
{{< /callout >}}

And 93% of that flying was in Angle or Horizon mode. There, a slower loop on the tilt helps to set the target of the fast one. That is called a **cascade**.

To play with the mixer and the gains without crashing: [the drone page](https://github.com/JAlcocerT/poc/blob/main/physics-control-drone/index.html) (private repo, for now).


## PID x DHT Sensors


The short answer is: **You can absolutely use PID logic without writing a single formal equation.**

In fact, this is how most industrial and hobbyist greenhouse systems work. 

You don't need to be a mathematician to build a great controller, but it helps to understand why the PID works even when the math is "hidden."

![DHT Webapp](https://raw.githubusercontent.com/JAlcocerT/RPi/main/Z_MicroControllers/dht-webapp/dht-webapp.png)


1. Why you don't need equations (The PID way)

A PID controller is designed to be a "black box" controller. It doesn't care *why* the temperature is dropping; it only cares about the **Error** (the difference between your target temperature and the current sensor reading).

* **Proportional (P):** "How far away am I?" If it's 10 degrees too hot, open the windows wide. If it's only 1 degree too hot, just crack them open.
* **Integral (I):** "How long have I been wrong?" If the windows have been open for 10 minutes and the temp hasn't budged, this term kicks in to push them open even further.
* **Derivative (D):** "How fast is it changing?" If the temp is dropping incredibly fast (maybe a cold gust of wind), the D-term will start closing the windows early to prevent "overshooting" and making the greenhouse too cold.

2. When equations *would* be used

Engineers use ODE equations when they want to **simulate** the greenhouse on a computer before actually building it.

This is called "Model-Based Design." You would use equations if you wanted to:

* Predict how much heat you'll lose through the glass at night.
* Calculate the exact cubic meters of air moved by the windows.
* Find the "perfect" PID settings without trial and error.

3. The "Heuristic" (Trial and Error) Approach

Since you aren't using equations, you will use a process called **Tuning**. 

This is where you adjust the three "Gains" ($K_p$, $K_i$, $K_d$) based on how the greenhouse reacts in real life.

The basic tuning workflow:

1.  **Set all to zero.**
2.  **Increase $K_p$** until the windows react strongly to a temp change but don't "hunt" (swing open and shut constantly).
3.  **Increase $K_i$** slowly to make sure the temperature eventually hits the *exact* setpoint.
4.  **Add a tiny bit of $K_d$** only if the windows are moving too aggressively or "chattering."

4. A Word of Caution: Nonlinearity

Greenhouses are tricky because opening a window 10% when it's 20°C outside has a much different effect than opening it 10% when it's -5°C outside. 

Because you aren't using equations to account for the outside weather, your PID might be "perfect" for a spring day but "bad" for a winter night.

This is why many greenhouse controllers use **Gain Scheduling**—basically having one "gentle" PID setting for winter and a "strong" one for summer.

In a greenhouse, temperature and humidity are "coupled" (opening a window drops temp *and* usually drops humidity). 

If you try to run two separate PIDs—one for temp and one for humidity—using the same windows, they might "fight" each other. 

### Feedforward vsSimpe Feedback Controllers

This is the jump from a **Simple Feedback Controller** to **Feedforward Control**.

In a standard PID loop (Feedback), the controller is "reactive." 

It waits for the humidity to change, realizes there is an error, and then moves the window. 

The problem?

By the time the sensor sees the spike, your plants are already damp.

By measuring the outside temperature and humidity, you are adding "Intelligence" to the system so it can anticipate trouble before it happens.

1. Feedforward Control: The "Look Ahead"

In control theory, **Feedforward** is an open-loop path that adjusts the output based on a **disturbance** (like the outside weather) before that disturbance actually hits your inside sensors.

* **The Logic:** If it’s 95% humidity outside and you open the window to cool the greenhouse, the inside humidity will spike instantly. 
* **The Math:** Your controller says: `Output = PID_Calculation(Inside) + Offset_Calculation(Outside)`.
* **The Benefit:** It "pre-positions" the window. If the outside air is bone-dry, the controller knows it only needs to crack the window to drop the humidity. If the outside air is muggy, it knows it needs to open the window much wider (or not at all).


2. Dealing with "Coupled" Variables

The reason a "seasonal setup" is usually a bad idea: **the physics change.**

In the winter, a 1-inch gap in the window might drop the humidity by 20% in one minute because the cold air is so dry.

In the summer, that same 1-inch gap might do nothing.

This is known as a change in **System Gain**.

Instead of a seasonal switch, you can use your sensors to calculate the **Delta ($\Delta$)**:
* **$\Delta$ Temperature:** (Inside Temp - Outside Temp)
* **$\Delta$ Humidity:** (Inside Humidity - Outside Humidity)

And add the **wind**.

The same gap lets much more air in on a windy day, whatever the temperatures say.

You can use these deltas to "scale" your PID.

If the Delta is huge, you turn the PID "Gain" ($K_p$) down so the window doesn't move too aggressively.

If the Delta is small, you turn the Gain up so the window moves more to get the same effect.

3. The "Psychrometric" Logic

If you want to be a real Greenhouse Pro, you don't just measure temperature and humidity—you calculate the **Vapor Pressure Deficit (VPD)**. 

Humidity alone is a bit of a "liar" because 80% humidity at 60°F feels very different to a plant than 80% humidity at 90°F.

VPD tells you exactly how much "drying power" the air has.

* **SISO with a Twist:** Your "Input" to the PID isn't % Humidity; it's the calculated VPD value. 
* **The Result:** Your windows will move to maintain the perfect evaporation rate for the plants, automatically accounting for the relationship between heat and moisture.

4. Should you do it?

**Yes.**

Measuring the outside "State" makes your system significantly more stable. 

It prevents the "Hunting" behavior where the windows swing open and shut because the controller was surprised by how cold or dry the outside air was.

**In Python or C++, this is easy:**

Instead of a fixed $K_p$, you just make $K_p$ a variable:
`Kp = base_gain * reference_delta / max(abs(inside_temp - outside_temp), min_delta)`

The bigger the difference, the more each centimetre of window does, so the gain goes down.

If you have an anemometer, scale it by the air that each opening lets in too:
`Kp = Kp * reference_flow / max(flow_per_opening(wind, inside_temp - outside_temp), min_flow)`

On a simulated cold and windy day, dividing by the temperature difference alone was not enough: the loop was still unstable. 

With the air flow included, the motor travelled 0.2 strokes in 5 hours instead of the 7.4 of a fixed gain.

This is **gain scheduling**. Nothing is learnt, it is a rule you write.

The controller is gentle when the "Force" of the outside air is high and more aggressive when the outside air is stagnant.

### The greenhouse, with numbers

I wanted to see all this working, so I simulated a 4 x 6 m greenhouse with a crop, a motorised window and a mister, using real weather from Seville.

{{< callout type="info" >}}
The weather is real. The greenhouse and the crop are typical values, not measured. Trust the patterns more than the exact hours.
{{< /callout >}}

The window is really **two knobs in one**: it changes temperature and dryness together. On a hot day, opening it fully cools about 5 °C, but the air gets far too dry.

So who should control what? The obvious answer is window for temperature, mister for dryness. It is only right when it is cool outside:

![Which knob should control temperature, against the outdoor temperature](/blog_img/mechanics/greenhouse-pairing.png)

The *relative gain* says how well a knob and a measurement go together. 

Above 0.5 the window should take the temperature, below 0.5 it should not.

Above roughly 23 °C it is better to **swap them**: the window looks after dryness and the mister after temperature.

| Hours in the good range (out of 168) | April | July |
|---|---|---|
| Window on temperature, no mister | 13 | 6 |
| Window on temperature, mister on dryness | 31 | 44 |
| Window opens if hot *or* humid, mister on dryness | 114 | 50 |
| Window on dryness, mister on temperature | 124 | 90 |
| Looking ahead with the model | 123 | 91 |

* In April most of the improvement comes from airing at night, not from the swap itself.
* The fancy controller that looks ahead only matched two simple loops that are well paired.
* No controller saves July: at best, about 20 of the 93 daylight hours are good. A 50% shade cloth took the peak from 44 to 39 °C. **Fix the greenhouse first, then the controller.**

To try the pairings yourself: [the greenhouse page](https://github.com/JAlcocerT/poc/blob/main/physics-control-greenhouse/index.html) (private repo, for now).


## Controlling house temp

The greenhouse was the black box. 

For the house I went the white box way: take the equations of a heat pump calculator, give them **time**, and then close the loop.

![Block diagram of the heat pump control loop](/blog_img/mechanics/heatpump-loop.png)

{{< callout type="info" >}}
All the numbers here are simulated: a 120 m² house that loses 6 kW at -2 °C, with heat pump tables from a real manufacturer. The thermal masses and delays are typical values, not measured in my house.
{{< /callout >}}

### A house has three memories

A calculator says *heat in = heat out*.

In reality the difference gets stored, and it is stored in three places:

| Store | With radiators | With underfloor heating |
|---|---|---|
| Room air | 6 min | 6 min |
| Water (or the floor screed) | 37 min | 6.5 h |
| Walls | 21 h | 42 h |

Add 1 kW and the water reacts quickly, the room moves a bit, and then everything drifts for days while the walls catch up.

![Water, room and walls after adding 1 kW of heat](/blog_img/mechanics/heatpump-stores.png)

Good news for the calculator: over a real fortnight, a well-controlled house used within 2% of the electricity that the version without time predicts.

### SISO: one sensor, one heat pump

I tried it with the coldest fortnight in Madrid between 2015 and 2024: storm Filomena, January 2021. 

Radiators and an 8 kW unit:

| Control | Typical error | Electricity |
|---|---|---|
| On/off thermostat | 0.57 °C | 678 kWh |
| Weather compensation only (feedforward) | 0.73 °C | 516 kWh |
| PI (feedback) | 0.14 °C | 487 kWh |
| PI + weather compensation | 0.08 °C | 485 kWh |
| PI, but 17 °C at night | 0.92 °C | 489 kWh |

![Room and outdoor temperature during the fortnight](/blog_img/mechanics/heatpump-fortnight.png)

* The **on/off thermostat is a limit cycle**: it never settles, by design. It also used 39% more electricity than the PI for the same heat, because full power needs hotter water and that kills the COP.
* **Weather compensation is pure feedforward**. It acts before the room gets cold, but it never checks the result.
* **Lowering the temperature at night** saved 5% of the heat and no electricity. The morning recovery needs hotter water.

### MIMO: two rooms, one heat pump

Now two rooms share the water. There are three things to move (heat pump and two valves) and three to hold (two rooms and the water).

Put one thermostat in the sunny room and look what happens to the other one:

![Room 2 goes cold when the sun heats room 1](/blog_img/mechanics/heatpump-two-rooms.png)

The thermostat sees sun, slows the heat pump down, and room 2 ends up **2.6 °C** too cold. Nobody was measuring it.

* One valve per room, each with its own loop, brings that down to about 0.1 °C.
* A fancy controller that knows all the couplings (LQR) did **no better** than separate loops that are well tuned.
* The saving was somewhere else. Once both rooms are held, the water temperature is a free choice. Lowering it until one valve is almost fully open saved around 4% in this example.

### Looking ahead: predictive control

PID reacts. **Model Predictive Control (MPC)** uses the model, the weather forecast and the electricity price to plan the next 36 hours, applies the first half hour, and plans again.

The walls and the floor become your battery.

![PI against predictive control with underfloor heating and 3 kWp of solar](/blog_img/mechanics/heatpump-predictive.png)

Both had to keep the house at about 19.5 °C or more, with a made-up tariff of 0.09, 0.13 and 0.20 €/kWh:

| | PI | Predictive | Difference |
|---|---|---|---|
| Radiators | 63.4 € | 60.8 € | -4% |
| Radiators + 3 kWp solar | 56.7 € | 52.8 € | -7% |
| Underfloor | 58.9 € | 48.5 € | -18% |
| Underfloor + 3 kWp solar | 51.1 € | 41.5 € | -19% |

The slower the house, the more it pays to know the future. 

A floor that needs hours to react has to be kept too warm all the time, just in case.

This is the best case: the weather forecast is perfect and the controller knows the house well. 

With "tomorrow will be like today" as the forecast, it still kept most of the saving, but the room dipped to about 19 °C.

To move the gains and the setpoints: [the heat pump page](https://github.com/JAlcocerT/poc/blob/main/physics-control-heatpump/index.html) (private repo, for now).

## A MIMO system doesn't always need a MIMO controller

The three examples are MIMO, and in none of them did I need one big controller that decides everything:

| | House | Greenhouse | Drone |
|---|---|---|---|
| Knobs | Heat pump and valves | Window and mister | Four motors |
| To hold | Rooms and water | Temperature and dryness | Roll, pitch, yaw, lift |
| How it becomes simple loops | Each valve with its own room | Pair by weather, and swap when hot | A fixed mixer |
| Rhythm of the loop | 2.7 h | 26 min | 84 ms |
| Extra delay it survives | 27 min | 4 min | 10 ms |
| What pays most | Looking ahead | Choosing the pairing | Cutting delay |

*House and greenhouse are simulated and tuned for a phase margin of 60°. The drone is measured.*

[The bike](#controlling-a-bike) goes one step further: a single knob for four things, solved with loops inside loops.

A real MIMO controller earns its place when:

* no pairing works, because everything is too coupled
* there are limits, prices or forecasts to respect, like in the [predictive control](#looking-ahead-predictive-control) of the house

## The geek section: deriving a transfer function

Everywhere you read *"use Laplace and you get G(s)"*. 

Here is the whole path for that house, step by step.

**1. Heat balances.** Whatever comes in and does not go out is stored. 

Water $T_w$, air $T_a$ and walls $T_m$, with $T_o$ outdoors:

<div style="overflow-x:auto">
$$
\begin{aligned}
C_w\dot T_w&amp;=Q-K\,(T_w-T_a)^n\\
C_a\dot T_a&amp;=K\,(T_w-T_a)^n+Q_{\text{free}}-H_v(T_a-T_o)-H_{am}(T_a-T_m)\\
C_m\dot T_m&amp;=H_{am}(T_a-T_m)-H_{me}(T_m-T_o)
\end{aligned}
$$
</div>

The $C$ are heat capacities. The $H$ say how easily heat flows: $H_v$ through windows and ventilation, $H_{am}$ from air to walls, $H_{me}$ from walls to outdoors.

**2. Make it linear.** A radiator is not linear ($n = 1.3$). So pick an operating point and look only at small changes $\theta$ around it. The first term of Taylor gives:

<div style="overflow-x:auto">
$$
K\,(T_w-T_a)^n\approx\bar Q+k_e\,(\theta_w-\theta_a),\qquad k_e=\frac{n\,\bar Q}{\bar T_w-\bar T_a}
$$
</div>

That $k_e$ grows with hotter water. This is why the same PID does not feel the same in January and in April, and why gain scheduling exists.

**3. Laplace.** Integrate by parts, starting from rest, and a derivative becomes a multiplication:

<div style="overflow-x:auto">
$$
\mathcal L\{\dot\theta\}=\int_0^\infty\dot\theta\,e^{-st}dt=s\,\Theta(s)-\theta(0)=s\,\Theta(s)
$$
</div>

Three differential equations become three normal ones. With $H_a = k_e + H_v + H_{am}$ and $H_m = H_{am} + H_{me}$, and the outdoors held still:

<div style="overflow-x:auto">
$$
\begin{aligned}
(C_ws+k_e)\,\Theta_w&amp;=Q+k_e\Theta_a\\
(C_as+H_a)\,\Theta_a&amp;=k_e\Theta_w+H_{am}\Theta_m\\
(C_ms+H_m)\,\Theta_m&amp;=H_{am}\Theta_a
\end{aligned}
$$
</div>

**4. Eliminate.** Take $\Theta_w$ from the first, $\Theta_m$ from the third, and put them into the second:

<div style="overflow-x:auto">
$$
\left[(C_as+H_a)-\frac{k_e^2}{C_ws+k_e}-\frac{H_{am}^2}{C_ms+H_m}\right]\Theta_a=\frac{k_e}{C_ws+k_e}\,Q
$$
</div>

Clear the fractions, and there it is, from heat to room temperature:

<div style="overflow-x:auto">
$$
G(s)=\frac{\Theta_a}{Q}=\frac{k_e\,(C_ms+H_m)}{\big[(C_ws+k_e)(C_as+H_a)-k_e^2\big](C_ms+H_m)-H_{am}^2(C_ws+k_e)}
$$
</div>

With the numbers of this house at 5 °C outdoors ($s$ in 1/h):

<div style="overflow-x:auto">
$$
G(s)=\frac{6.94\,s+3.67}{1.36\,s^3+15.55\,s^2+22.03\,s+1}
$$
</div>

**5. Read it.**

* Three stores, so $s^3$, so **three poles**. Their time constants $-1/p$ are 21 h, 37 min and 6 min: the table from before.
* At $s = 0$ everything cancels except $1/UA$, with $UA$ the total heat loss of the house: **3.67 °C per kW**. The calculator again.
* During the first hours the walls have not moved, and 1 kW gives only $1/(H_v + H_{am})$: **0.35 °C**. Ten times less! You tune the loop with this number and you pay the bill with the other one.

**6. Close the loop.** The complete chain $L(s)$ is the PI, the house, the lags of the heat pump and the sensor, and the dead time $\tau_d$:

<div style="overflow-x:auto">
$$
L(s)=K_p\,\frac{T_is+1}{T_is}\cdot G(s)\cdot\frac{1}{\tau_Qs+1}\cdot\frac{1}{\tau_ss+1}\cdot e^{-s\tau_d}
$$
</div>
<div style="overflow-x:auto">
$$
\Theta_a=\frac{L}{1+L}\,R+\frac{1}{1+L}\,G_d\,\Theta_o
$$
</div>

$R$ is the setpoint and $G_d$ is how the outdoor temperature reaches the room. Everything interesting happens when $1 + L$ gets close to zero. That is what [the phase margin](#margen-de-fase) measures.

I checked this derivation against the matrix version $c(sI - A)^{-1}B$ and against the full nonlinear simulation, and they agree.

The long version, with all the equations: [the maths page](https://github.com/JAlcocerT/poc/blob/main/physics-control-heatpump/theory.html) (private repo, for now).

## Controlling a Bike

The greenhouse has two knobs for two things. A bike is the opposite: **one knob, the handlebar, and four things to hold**: position, heading, lean and the handlebar itself.

And if you do it wrong, you fall.

I already had a [bike simulator with 9 degrees of freedom](#where-all-this-lives) from my university days. On its to do list there was: *"add a simple PD controller that steers the bicycle to follow a predefined path"*.

So I tried it. At 10 m/s, the bike is on the ground in less than 5 seconds. That PD goes straight from heading to handlebar, and nobody is deciding **how much to lean**.

### To go left, steer right

You do this every time you ride, probably without noticing:

![Leaning to the left starts with the handlebar to the right](/blog_img/mechanics/bike-countersteer.png)

To turn left you have to lean left. And to lean left, the wheels have to move out from under you, so the handlebar goes **right first**. It is called countersteering.

The short version of the maths: a bike is an upside-down pendulum of height $h$ whose base you move by steering. With lean $\varphi$, handlebar $\delta$ (both positive to the left), wheelbase $W$, and $b$ how far the mass is ahead of the rear wheel:

<div style="overflow-x:auto">
$$
h\,\ddot\varphi = g\,\varphi - \frac{v^2}{W}\,\delta - \frac{b\,v}{W}\,\dot\delta
$$
</div>

The first term makes you fall. The second one, turning, lifts you back up. And it grows with the **speed squared**.

### Can it ride without hands?

Take your hands off and there is no controller at all. Will the bike stay up?

This is where the **poles** pay off. Same recipe as in [the geek section](#the-geek-section-deriving-a-transfer-function): get the transfer function, from the torque of the hands to the handlebar, and look at its denominator:

$$
A s^4 + B s^3 + C s^2 + D s + E = 0
$$

Four poles this time, and they move with the speed. If all of them are on the left side, the bike balances itself:

![The wobble dies out above 8.3 m/s, and the slow tipping starts above 13.6 m/s](/blog_img/mechanics/bike-poles.png)

* **Too slow** (below 8.3 m/s): a wobble that grows.
* **In between**: it rides alone, steering into the fall by itself.
* **Too fast** (above 13.6 m/s): no wobble, it just tips over. But so slowly that at 14 m/s the lean takes about a minute to double, so any rider corrects it without noticing.

And you don't even need to find the poles.

With the five coefficients positive, the **Routh-Hurwitz** test only asks for one more thing:

$$
B C D > A D^2 + B^2 E
$$

That one is about the wobble. The tipping is about $E$, which becomes negative when you go too fast.

There is one more surprise: the top part of the fraction has a **zero on the right side**. That means that the answer starts in the wrong direction. It is the countersteering from before, hidden in the maths.

*This is for my simulated bike, with very thin tyres that don't slip. With tyres 4 cm wide, it only rides alone at around 7.5 m/s.*

### Loops inside loops

One knob and four goals becomes a cascade, where each loop gives orders to the next one:

```text
position -> heading -> lean -> handlebar -> torque
```

Each one is a simple SISO loop. The trick is in the lean loop, whose gain has to follow the speed:

$$
\delta = \frac{g W}{v^2} (2 \varphi + 0.8 \dot\varphi)
$$

It is the same [gain scheduling](#feedforward-vssimpe-feedback-controllers) idea as the greenhouse windows.

With the gain fixed for 6 m/s, the bike falls at 3 m/s because it steers too little, and at 15 m/s because it steers too much. 

With this one it stays up from 2 to 15 m/s, and changes lane where the PD fell.

### Is the simulator right?

Before trusting it, I compared it with the published bicycle equations (Meijaard and others, 2007). 

The multibody part was fine: Jacobians, masses and gravity. 

Three things around it were not:

* The **tyre slip** used the speed of the wheel centre, not of the contact point. Leaning looked like sliding.
* The **steering torque** pushed the whole bike from outside, instead of acting between handlebar and frame.
* The **front tyre** chose its contact side from the lean of the frame, not from its own.

With those fixed, and very thin tyres like the theory assumes, both agree from 2 to 15 m/s.

### How does the bike know its lean?

All of the above assumes that you can measure the lean. Can you?

Here comes the good part: in the third year of engineering we had a lab practice with a **real instrumented bike**.

An inclinometer for the lean, a potentiometer on the handlebar, 9 magnets on the rear wheel, and two IMUs. I still have the log of the ride.

The practice was to measure the ride, rebuild the motion with a model of four rigid bodies and nine coordinates, and then work out the torques of the rider.

The signals were cleaned with a **Butterworth** filter (second order, 10 Hz), because that is what the handout asked for. 

This time I gave the same ride to a **Kalman filter**:

![Lean needed by each turn, against the Kalman filter and the inclinometer](/blog_img/mechanics/bike-lean-kalman.png)

The grey line is the lean that each turn needs, calculated from just the handlebar and the wheel speed. The inclinometer **misses the turns completely**.

It makes sense once you see it: an inclinometer behaves like a plumb line.

In a balanced turn the sideways push cancels the lean, so it says that you are upright.

| Lean from | Match with the turns (1 = perfect) | Typical error |
|---|---|---|
| Inclinometer, as in the practice | -0.10 | 5.2° |
| Gyro alone | 0.93 | 2.5° |
| Kalman, without telling it about turns | 0.88 | 3.4° |
| **Kalman** | **0.96** | **1.8°** |

The filter combines two sensors. The gyro gives the quick changes, but it drifts.

The accelerometer corrects the drift, as long as you subtract the turning:

$$
a_y = v \omega_z - g\sin\varphi
$$

So, Butterworth or Kalman?

| | Butterworth | Kalman |
|---|---|---|
| **Pros** | Simple, one number to choose, no model needed | Combines sensors, corrects the drift of the gyro, little delay |
| **Cons** | Adds delay (about 20 ms here), and cannot fix a sensor that is wrong | Needs a good model, noise values and aligned sensors |

For analysing a ride afterwards, Butterworth was a reasonable choice. The problem was not the filter, it was the sensor. That also means that our results in the turns were probably wrong. Sorry, professor.

And to balance the bike live? In simulation, with the noise of the real sensors, the recipe of the practice falls in less than 3 seconds at every speed I tried. With Kalman it stays up, although it can end up to 2 m away from the lane centre, because one degree of error in the lean is enough for that.

*There is no "true" lean in the log: the reference assumes balanced turns. The balancing part is simulated, on a flat road and without wind.*

### Where all this lives

Both repos are private for now, so this is mostly a map for my future self:

| Repo | Folder | What is there |
|---|---|---|
| `poc` | [`physics-control-bike/`](https://github.com/JAlcocerT/poc/blob/main/physics-control-bike/index.html) | Everything in this section, interactive. The findings and limits are in `learnings.md` |
| `poc` | `physics-control-bike/bike9.py` | Rides the simulator and compares it with the theory, with and without the three corrections |
| `poc` | `physics-control-bike/poles.js` | The transfer function, the poles and the conditions to ride alone |
| `poc` | `physics-control-bike/estimate.js` | The Kalman filter, and the balancing with noisy sensors |
| `mbsd` | `bike-real-time-simulator/` | The 9 degrees of freedom simulator, now with the three corrections and a test against the theory (`Python_version/test_benchmark.py`). The PD idea is in `pid-poc.md` |
| `mbsd` | `bike-practicas-cdm/` | The lab practice in MATLAB, with the handouts |
| `mbsd` | `bike-practicas-cdm-python/` | The practice translated to Python, with the raw log in `data/DATOS.txt` |

And these are all the interactive pages in `poc`. GitHub shows their code: to use them, clone the repo and open the HTML in your browser, no server needed.

| Page | What you can do there |
|---|---|
| [House and heat pump](https://github.com/JAlcocerT/poc/blob/main/physics-control-heatpump/index.html) | Control one room, then two, and look ahead with the weather forecast |
| [The maths of the house](https://github.com/JAlcocerT/poc/blob/main/physics-control-heatpump/theory.html) | From the heat balance to the transfer function, Bode, Nyquist and LQR |
| [Greenhouse](https://github.com/JAlcocerT/poc/blob/main/physics-control-greenhouse/index.html) | Pair the window and the mister, and see when to swap them |
| [Drone](https://github.com/JAlcocerT/poc/blob/main/physics-control-drone/index.html) | The mixer, a real pitch move, and a tuning simulator from my flight logs |
| [VTOL](https://github.com/JAlcocerT/poc/blob/main/physics-control-vtol/index.html) | Switch from drone to plane and back, and find out when it falls |
| [Bike](https://github.com/JAlcocerT/poc/blob/main/physics-control-bike/index.html) | Countersteer, move the poles with the speed, and balance with noisy sensors |
| [Kart](https://github.com/JAlcocerT/poc/blob/main/physics-control-kart/index.html) | The bike practice again, but for a kart: which sensors you need to know the grip at each end |


---

## Conclusions

Who could have guessed that in the end of the day reality matters more than models and fine tunings beats equations.

Boooom.

Well, almost. After doing [the heat pump](#controlling-house-temp) the white box way:

* The **model** was not needed to tune a decent PI. It was needed to understand *why* it works, and to know what is worth fixing.
* A sensor in the right place beats a smarter algorithm.
* The slower the system, the more it pays to look ahead.

Become *dangerously curious*:

{{< cards >}}
  {{< card link="https://consulting.jalcocertech.com" title="Consulting Services" image="/blog_img/entrepre/consulting.png" subtitle="Consulting - Tier of Service" >}}
  {{< card link="https://ebooks.jalcocertech.com" title="DIY via ebooks" image="/blog_img/entrepre/ebooks.png" subtitle="Distilled knowledge via web/ooks with free value." >}}
{{< /cards >}}

---

## FAQ

### Transfer Function vs FRF

The short answer is **yes, but with a nuance in perspective.**

While an **FRF (Frequency Response Function)** and a **Transfer Function** are mathematically cousins, they are typically used in different engineering cultures (Mechanical/Vibration vs. Electrical/Control).

1. The Mathematical Relationship

In the world of the **Laplace Transform**, we define the Transfer Function $H(s)$ as the ratio of output to input in the complex $s$-domain:

$$H(s) = \frac{Y(s)}{X(s)}$$

where $s = \sigma + j\omega$.

An **FRF** is simply the **Transfer Function** evaluated only along the imaginary axis ($s = j\omega$).

In other words, we assume the transient parts of the signal ($\sigma$) have died out, and we are only looking at the steady-state sinusoidal response.

$$FRF(\omega) = H(j\omega)$$

2. Structural Dynamics vs. Control Theory

The terminology usually changes based on what you are trying to measure:

| Feature | **FRF** (Mechanical/NVH) | **Transfer Function** (Control Theory) |
| :--- | :--- | :--- |
| **Domain** | Frequency ($j\omega$) | Complex $s$-plane ($s = \sigma + j\omega$) |
| **Data Source** | Usually **Experimental**. Measured via an impact hammer or shaker. | Usually **Analytical**. Derived from differential equations ($F=ma$). |
| **Focus** | Physical resonances, modal mass, and damping ratios. | Stability, gain margin, and transient response (overshoot). |
| **Common Plot** | **Bode Plot** (Magnitude & Phase vs. Freq). | **Root Locus**, Nyquist, or Bode. |

3. Is it the same "Nyquist"?

**Yes, absolutely.**

The Nyquist stability criterion used in control theory is directly applicable to the FRFs we’ve been discussing.

In Control Theory, you use a **Nyquist Plot** (a polar plot of the Transfer Function) to see if the system will become unstable (go "infinite") when you close a feedback loop.

In our **Active Mass Damping** chapter, the "Actuator Delay" we discussed is a classic Nyquist problem. 

If the phase shift caused by the delay reaches $180^\circ$ while the gain is still high, the Nyquist plot "encircles" the critical point $(-1, 0)$, and your vibration canceller becomes a vibration **amplifier**.

In the mbsd series, we have been using **FRFs** to describe:

* **Transmissibility:** How force moves from the engine to the mounts ($T(j\omega)$).
* **Chassis Response:** How force at the mount becomes acceleration in the cabin ($H(j\omega)$).

We call them FRFs because we are simulating the **steady-state** harmonics of the engine.

However, the moment we added the **LMS Controller**, we transitioned into **Control Theory**. 

To ensure that the LMS algorithm doesn't blow up (as seen in the "instability" demo), we are effectively ensuring that the system's Transfer Function obeys Nyquist's stability laws.

* **Transfer Function:** The "Master" equation for the system’s behavior everywhere.
* **FRF:** The "Slice" of the transfer function that tells you how the system vibrates at specific frequencies.
* **Nyquist:** The tool used to make sure your **Active Damping** (Mechatronics) doesn't turn your engine into a giant, oscillating mechanical disaster.

| | **FRF (mechanical / NVH)** | **Transfer function (control)** |
|---|---|---|
| Domain | `jω` only (steady state) | full `s`-plane (transient + steady) |
| Typical origin | experimental — hammer test, shaker, dyno | analytical — derived from differential equations |
| What you study | resonances, modal damping, frequency content | stability, gain margin, transient response |
| Common plot | Bode (magnitude / phase vs frequency) | Bode, Nyquist, root locus |

*Slight nuance worth being honest about:* 

"FRF = experimental" is the industry default (NVH engineers measure them in the lab) but not a
rule. 

Our `T(ω)` and `H_cabin(ω)` are FRFs derived analytically from linear models — same mathematical object as a measured FRF, just a different origin. Conversely, control engineers do measure transfer functions experimentally too (system identification).

### Phase Margin

The phase margin (*margen de fase*) answers: **how much more delay can my loop take before it goes crazy?**

A loop is on the edge of instability when the signal comes back with the same size and upside down: gain 1 and phase $-180^\circ$. So go to the frequency $\omega_c$ where the gain is 1 and see how far you are from there:

<div style="overflow-x:auto">
$$
\varphi_m=180^\circ+\angle L(j\omega_c),\qquad \text{extra delay}=\frac{\varphi_m}{\omega_c}
$$
</div>

As the loop is a product, the phases just add up. For [the heat pump](#controlling-house-temp) with a tuned PI, at a period of 2.7 h:

| Who spends it | Phase |
|---|---|
| House: water, air and walls | -80° |
| Heat pump lag (3 min) | -7° |
| Sensor lag (5 min) | -11° |
| Dead time (5 min) | -11° |
| Integral part of the PI | -11° |
| **Total** | **-120°** |
| **Phase margin** | **60°** |

Those 60° are 27 more minutes of delay.

The **gain margin** is the same idea with size: multiply the gain by 2.67 and it starts oscillating. 

The time simulation starts to diverge at that same gain.

### Bode vs Nyquist

They are the same data, $L(j\omega)$, drawn in two ways:

![Bode and Nyquist plots of the heat pump loop](/blog_img/mechanics/heatpump-bode-nyquist.png)

| | **Bode** | **Nyquist** |
|---|---|---|
| Draws | Gain and phase, each against frequency | One curve in the complex plane |
| The danger | Phase at -180° while the gain is still above 1 | Going around the point -1 |
| Good for | Tuning: you see which frequencies and who adds the lag | Deciding stability, also in the odd cases where the Bode margins mislead |
| What you lose | Closeness to -1 is split in two plots | The frequency is hidden along the curve |

In practice: tune with Bode, double-check with Nyquist.

### How does a PID look like?

In theory, a PID can be thought of as a **mathematical processor** that sits between your sensors and your actuators. 

In practice, it can take several physical forms depending on how high-tech you want to go.

1. What a PID "Looks Like" Mathematically

If you looked inside the "brain" of a PID controller, you would see three parallel paths.

Each path takes the **Error signal** ($e(t) = \text{Setpoint} - \text{Measured Value}$) and does something different to it:

* **The P-Branch:** Multiplies the error by a constant ($K_p$). It is the "Direct Action."
* **The I-Branch:** Integrates the error over time ($K_i \int e(t) dt$). It is the "Memory."
* **The D-Branch:** Calculates the rate of change of the error ($K_d \frac{de}{dt}$). It is the "Prediction"

They are then summed together to create the **Control Signal ($u(t)$)**.

2. What a PID "Looks Like" Physically

It is usually an electronic device, and it comes in three main flavors:

A. The "Black Box" Industrial Controller (Hardware)

If you buy an "Off-the-shelf PID Controller," it looks like a small plastic box with a digital screen that mounts on a panel. 
* **Inputs:** Terminals for your thermocouple (temp sensor) or humidity probe.
* **Outputs:** A relay or a 4-20mA signal that tells your window motor to move.
* **Logic:** The PID math is hardcoded into a microchip inside. You just "tune" it using buttons on the front.

B. The Microcontroller (Software/Firmware)

This is likely what you would use for a DIY greenhouse. 

You use a **Raspberry Pi, Arduino, or ESP32**.

* **The Device:** A small circuit board.
* **The Logic:** You write a few lines of code (or use a library) that runs the PID equation hundreds of times per second. 
* **Signals:** The sensor sends a voltage to the board; the board sends a PWM (Pulse Width Modulation) signal to the motor driver.

C. The Analog Circuit (Pure Electronics)

In the old days (before microchips were cheap), a PID was built using **Op-Amps (Operational Amplifiers)**, resistors, and capacitors.

* **Proportional:** Resistors set the gain.
* **Integral:** A capacitor stores charge over time (doing the "math" of integration physically).
* **Derivative:** A capacitor and resistor measure the "rush" of current (doing the math of differentiation).

3. The Signal Flow

Whether it's a software loop or a physical box, the signal flow is always:

1.  **Input:** Low-voltage signal from the sensor (e.g., 0V to 5V).
2.  **Processing:** The PID logic calculates the "Correction."
3.  **Output:** A control signal (often 0V to 10V or a digital signal).
4.  **Power Stage:** Since a microchip can't move a heavy window, the output signal goes to a **Motor Driver** or **Relay**, which provides the high-voltage "muscle" to move the window.

#### PID Examples

A microcontroller itself is just the "brain" (the hardware), but when you load **PID logic** onto it, it becomes a **PID Controller**. 

In modern engineering, we rarely build separate physical boxes for every task; we just run dozens of "PID loops" simultaneously inside the car's or drone's main computer.

1. The Drone: A High-Speed PID Balancing Act
A drone is the ultimate example of PID in action because a quadcopter is **inherently unstable**. If the computer stops calculating for even a second, it falls like a stone.

* **The Sensors:** Gyroscopes and Accelerometers (measuring tilt angle).
* **The Logic:**
    * **P (Proportional):** "I’m tilted 10 degrees left; spin the left motors faster!"
    * **I (Integral):** "I’ve been drifting left for 2 seconds; I need to push even harder to centered."
    * **D (Derivative):** "I’m moving back to center very fast; slow down the motor thrust now so I don't over-tilt to the right."
* **The Output:** Pulse Width Modulation (PWM) signals to the four Electronic Speed Controllers (ESCs) that drive the motors.

2. The Car: Fuel Injection and Cruise Control
Modern cars are essentially a network of dozens of PID loops talking to each other.

* **Fuel Injection (Lambda Control):** The car has an Oxygen sensor in the exhaust. If it senses too much oxygen (lean), the PID tells the fuel injectors to stay open a few milliseconds longer.
* **Idle Control:** When you turn on the A/C, it puts a load on the engine. The RPM drops. A PID loop senses the drop and opens the throttle plate just a tiny bit to keep the engine from stalling.
* **Cruise Control:** This is a classic **SISO** PID. 
    * **Input:** Speedometer.
    * **Output:** Electronic Throttle.
    * **The Math:** If you hit a hill and your speed drops, the "P" term opens the gas. As you crest the hill, the "D" term sees the speed increasing and backs off the gas before you go over the speed limit.


3. The "Loop" is the Key

The reason we call it a **PID Loop** is that the code usually looks something like this inside the microcontroller:

```python
dt = 0.01                 # seconds: 100 times per second
I = 0
last_reading = read_sensor()

while True:
    reading = read_sensor()
    error = setpoint - reading

    P = Kp * error
    D = -Kd * (reading - last_reading) / dt   # on the reading: no kick when you move the setpoint
    wanted = P + I + D
    output = min(max(wanted, OUT_MIN), OUT_MAX)

    # Anti-windup: do not keep integrating while the actuator is already at its limit
    if output == wanted or (wanted - output) * error < 0:
        I += Ki * error * dt

    send_to_motor(output)
    last_reading = reading
    sleep(dt)
```

Two details that most snippets skip:

* **`dt` is part of the maths.** Without it, changing how often the loop runs silently changes your tuning.
* **Anti-windup.** If the actuator is stuck at its maximum, the integral keeps growing and you pay for it later. In the [heat pump example](#controlling-house-temp), leaving it out turned a 0.4 °C overshoot into 3.1 °C.

4. Why Use a Microcontroller for Your Greenhouse?

For your greenhouse, using a microcontroller (like an ESP32 or Arduino) is better than a "dumb" mechanical thermostat because:

1.  **Precision:** You can hold the temperature within 0.1 degrees.
2.  **Logging:** You can send the data to your phone or a database to see a "history graph" of your greenhouse.
3.  **Complex Logic:** You can tell the windows to "Close if it starts raining" (using a rain sensor) or "Close if it's too windy" (using an anemometer), which a simple PID box can't do.

One Final Thought on "Stability"

In a drone, the PID loop runs **4,000 times per second** (mine does, according to its logs) because things change fast. 

In a greenhouse, the temperature changes slowly, so your PID loop might only need to run **once every 10 seconds**. 

If you run a greenhouse PID too fast, you'll wear out your window motors because they'll try to react to every tiny "flicker" in the sensor data!


### References

1. Okata


### Outro

#### mbsd suspension and steering transfer function 


#### Fujitsu x SmartHome

This can be useful for [energy solutions](https://jalcocert.github.io/JAlcocerT/selfhosting-energy-monitoring/#energy-data-points) and home automation ones around `https://www.jalcocertech.com/tools/heat-pump-calculator/`

A Fujitsu ACG36-KA is actually already a form of **aerotermia**.

The difference is that it is an air-to-air heat pump, whereas what is commonly sold as *aerotermia* in Spain is an air-to-water heat pump.

Both extract energy from the outdoor air, but distribute it differently.

Air-to-air heat pump. Distributes hot or cold air through ducts.

**Aerotermia aire-agua**

Heats or cools water for underfloor heating, fan coils and potentially domestic hot water.

For your 130 m² house, the approximate equivalent would be an **air-to-water heat pump in the 9–12 kW range**, subject to a proper heat-load calculation.

| Specification      | Your Fujitsu | Panasonic Aerotermia |
| ------------------ | ------------ | -------------------- |
| Heating power      | 10.8 kW      | 9 kW                 |
| Cooling power      | 9.5 kW       | 8.8 kW               |
| Heating COP        | 3.56         | 5.03 at 35°C         |
| Heating SCOP       | 3.90         | 4.96 at 35°C         |
| Heating SCOP       | 3.90         | 3.57 at 55°C         |
| Domestic hot water | No           | Yes, with tank       |
| Underfloor heating | No           | Yes                  |

**Which is better for Seville?**

| Feature              | Fujitsu ducted | Aerotermia air-water                            |
| -------------------- | -------------- | ----------------------------------------------- |
| Summer cooling       | Excellent      | Depends on emitters                             |
| Winter comfort       | Good           | Excellent with underfloor heating               |
| Humidity removal     | Yes            | Requires fan coils or separate dehumidification |
| Installation cost    | Lower          | Higher                                          |
| Maintenance          | Simpler        | More complex                                    |
| Hot water production | No             | Yes                                             |

What are you getting for the extra money?
- More uniform heating throughout the house.
- Warm floors in winter.
- Virtually silent heat distribution.
- No noticeable air currents when heating.
- Domestic hot water production.
- Potentially better heating efficiency.

{{< callout type="info" >}}
[Think of **UART**](https://jalcocert.github.io/JAlcocerT/aerospace-101/#what-it-is-uart) as the mechanism for transmitting bytes, and **Modbus** as a language defining what those bytes mean. See [canbus](https://jalcocert.github.io/JAlcocerT/electr-diode/#canbus-vs-others)
{{< /callout >}}

Technology	Purpose
UART	Serial transmission of data
RS-485	Electrical signaling, suitable for longer cables
Modbus RTU	Standardized communication protocol
Fujitsu protocol	Manufacturer-specific communication protocol
ESPHome	Software running on the ESP32
Modbus RTU commonly uses UART through an RS-485 transceiver. However, UART can also carry proprietary protocols that have nothing to do with Modbus.

I would investigate the direct UART approach first.

It is inexpensive, entirely local and doesn't require a proprietary cloud service.

---

## Related Posts

Foundational engineering and hardware resources:

- [(IoT) Sensors x PCB x Gerber](https://jalcocert.github.io/JAlcocerT/iot-sensors-101/)
- [Embedded x The ESP32 comeback](https://jalcocert.github.io/JAlcocerT/esp32-x-solar-x-plants/)
- [Mechanical Engineering - I still love you](https://jalcocert.github.io/JAlcocerT/mechanical-engineering-cool-stuff/)
- [Whats the right Messaging Protocol for me?](https://jalcocert.github.io/JAlcocerT/messaging-protocols/)