---
title: "Lower-Limb Pediatric Exoskeleton: Shirley Ryan AbilityLab"
date: 2026-05-28
math: true
summary: "Assistive pediatric exoskeleton research for gait rehabilitation for children with celebral palsy"
tags: ["Exoskeleton", "Rehabilitation", "Control", "ROS 2", "Python", "Mechanical Design", "Biomechanics"]
weight: 1
cover:
    image: "/videos/Exoskeleton.mp4"
    alt: "Lower-Limb Exoskeleton"
    relative: true
    hiddenInSingle: true
---

## Project Overview

<video width="100%" autoplay loop muted playsinline controls>
    <source src="/videos/RIGHT LEG WALKING DATA.mp4" type="video/mp4">
    Your browser does not support the video tag.
</video>

A lower-limb pediatric exoskeleton for children with cerebral palsy. My main focus: a **gait-phase controller** that detects where the wearer is in the stride and applies hip torque at the right moment.

**My contributions:**

  **(1) Gait-phase controller**: phase estimation, torque map, safety layer, treadmill tests

  **(2) Simulation**: a virtual bench that runs the controller on recorded human walking

  **(3) Feedforward motor control**: cancels back-EMF and rotor-inertia drag

  **(4) Mechanical design**: modular, adjustable hip joint for pediatric anatomy

---

## Gait-Phase Estimation Controller

### Goal

Detect where the wearer is in the gait cycle from the hip angle, then apply the hip torque a healthy hip produces at that point, predicted from the Reznick et al. 2021 walking data.

### How It Works

1. **Phase estimation**: thigh angle is plotted against its integral, which traces a circle each stride. The angle around that circle is the gait phase (Villarreal & Gregg 2016; Quintero et al. 2018):

$$
\phi = \operatorname{atan2}\left(\int (\theta - \bar\theta)\,dt,\; \theta - \bar\theta\right)
$$

2. **Torque map**: phase → normal human hip torque (fit to Reznick et al. 2021), scaled to a set peak.
3. **Safety**: torque cap, rate limit, joint stops, sensor-jump check.
4. **Motor board**: custom MicroPython controller.

Steps 1–3 run in a **ROS 2** node, sending commands to the boards over Wi-Fi at ~50 Hz.

---

## Walking Test

Treadmill walking, right hip, assist off → on → off, torque capped at **0.5 Nm** for safety.

<img src="/images/exo_phase_timing.png" alt="Gait-phase controller walking results">

- **(A)** Phase resets every stride, and torque repeats at the same point each stride.
- **(B)** Applied torque lands within **~15 ms** of the human torque pattern.
- **(C)** Assist adds **+0.23 J per stride**, turning the motor from drag of around −0.20 J to slight help, resulting in +0.03 J.

The 0.5 Nm cap is <1% of hip torque in walking, so this test checks **timing**, not benefit.

---

## Simulation: Virtual Bench

<video width="100%" autoplay loop muted playsinline controls>
    <source src="/videos/exo_virtual_bench.mp4" type="video/mp4">
    Your browser does not support the video tag.
</video>

Recorded walking from 10 people (Reznick et al. 2021) is fed through the **actual controller code** with a 70 ms motor delay. Exo torque is subtracted from each person's hip torque to see what the muscles still have to do.

| Setting | Hip muscle positive work vs no exo |
|---|---|
| Exo worn, motor off | +1.8% |
| 0.5 Nm (walking-test setting) | +0.9% |
| 1 Nm | ≈ 0 |
| 2 Nm (design max) | **−1.9%** (10/10 people) |
| 2 Nm, wrong timing | +5.5% |

The exo arm's own weight costs effort with about 1 Nm is needed to break even. Wrong timing mode intentionally reads the torque map half a stride late resulting in same torque but wrong moment. It makes things worse, so the benefit comes from timing.

Limitation: assumes the wearer walks the same with the exo on.

### Future Work: RL Simulation of the Wearer

The virtual bench assumes the wearer doesn't adapt. To capture adaptation, I started simulating walking with reinforcement learning (PPO imitation of human walking):

- **MyoAssist (MyoSuite 22-muscle model, with and without the exo):** muscle models suit cerebral palsy, where spasticity drives metabolic cost. Problems: muscles fired at the wrong times (tibialis anterior and iliopsoas pinned at 100%), and a higher effort penalty didn't fix it. My current question is simpler (does the torque assist or hinder?), so I moved to a torque-driven sim.
- **LocoMuJoCo (torque-driven skeleton, JAX):** answers the torque question directly. 4 training variants; stable walking, but it matched human hip torque only by walking unrealistically (wrong foot forces).

**Next steps:**
1. Improve the model where it fails (hip joint limits, foot contact) and train longer, checking hip torque and ground forces against measured data.
2. Add the exo to the simulated wearer and let the policy adapt to it.
3. Use that loop to tune the torque size and timing in simulation before testing on people.

---

## Back-EMF & Inertia Feedforward

On the earlier Novanta Everest drive setup, the motor's **back-EMF** and **rotor inertia** resisted the leg. A feedforward term cancels both each control tick:

$$
\tau_{commanded} = \tau_{desired} + K_{back\text{-}emf}\,\omega + K_{accel}\,\alpha
$$

**Test 1: hand rotation (transparent mode)**: back-EMF feedforward halved the braking current.

<img src="/images/phaseII.png" alt="Phase 2: Back-EMF feedforward only">

- Velocity–current slope: **−0.0066 → −0.0031 A/(deg/s)**

**Test 2: sinusoidal trajectory**: adding inertia feedforward cut current further.

<img src="/images/phaseIII.png" alt="Phase 3: Back-EMF + acceleration feedforward">

- Velocity–current slope: **−16.3%** · Acceleration–current slope: **−14.0%**

---

## Mechanical Design

Hip joint designed for pediatric use:

- **Low inertia**: less mass on the leg
- **Hip ab/adduction**: ±30°, via a torsional spring that returns to neutral, with a 30° hard stop

<div style="display: flex; gap: 12px; flex-wrap: wrap; margin: 1em 0;">
  <figure style="flex: 1 1 220px; margin: 0;">
    <video width="100%" autoplay loop muted playsinline controls>
      <source src="/videos/torsion_spring_preliminary.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    <figcaption style="text-align: center;">Preliminary design</figcaption>
  </figure>
  <figure style="flex: 1 1 220px; margin: 0;">
    <video width="100%" autoplay loop muted playsinline controls>
      <source src="/videos/torsion_spring_3dprinted.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    <figcaption style="text-align: center;">3D-printed torsion spring</figcaption>
  </figure>
  <figure style="flex: 1 1 220px; margin: 0;">
    <video width="100%" autoplay loop muted playsinline controls>
      <source src="/videos/torsion_spring_prototype.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    <figcaption style="text-align: center;">Torsional ab/adduction joint prototype</figcaption>
  </figure>
</div>

The spring rotates in its winding direction during both abduction and adduction, so it is never loaded against its wind.

- **Adjustable link length**: indexed slots, no tools needed
- **Self-aligning**: passive compliance keeps the robot joint aligned with the hip

---

## References

- Villarreal & Gregg, "Unified phase variables of relative degree two for human locomotion," *IEEE EMBC*, 2016.
- Quintero, Villarreal, Lambert, Kapp & Gregg, "Continuous-Phase Control of a Powered Knee-Ankle Prosthesis: Amputee Experiments Across Speeds and Inclines," *IEEE Transactions on Robotics*, 2018.
- Reznick et al., "Lower-limb kinematics and kinetics during continuously varying human locomotion," *Scientific Data*, 2021.

**Tech Stack:** SolidWorks · Python · ROS 2 · MicroPython · Novanta Everest SDK · CubeMars AKE60-8 · JAX · MuJoCo

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css" crossorigin="anonymous">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js" crossorigin="anonymous"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js" crossorigin="anonymous"
    onload="renderMathInElement(document.body, {
      delimiters: [
        {left: '$$', right: '$$', display: true},
        {left: '$', right: '$', display: false},
        {left: '\\(', right: '\\)', display: false},
        {left: '\\[', right: '\\]', display: true}
      ],
      throwOnError : false
    });">
</script>
