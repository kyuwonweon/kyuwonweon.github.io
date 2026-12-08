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

[![View Code on GitHub](https://img.shields.io/badge/View%20Code-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/kyuwonweon/pediatric-exoskeleton)

A lower-limb pediatric exoskeleton for children with cerebral palsy. My main focus: a **gait-phase controller** that detects where the wearer is in the stride and applies hip torque at the right moment.

**My contributions:**

  **(1) Gait-phase controller**: phase estimation, torque map, safety layer, treadmill tests

  **(2) Simulation**: a virtual bench on recorded human walking, and an RL-trained simulated wearer that walks with the controller in the loop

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

---

## Simulation: RL-Trained Wearer

<video width="100%" autoplay loop muted playsinline controls>
    <source src="/videos/exo_sim_walking.mp4" type="video/mp4">
    Your browser does not support the video tag.
</video>

Left: no exo. Right: exo at 2 Nm.


The virtual bench replays recorded walking, so the controller never affects the walker. To close the loop, I trained a torque-driven skeleton in LocoMuJoCo with PPO to imitate one Reznick et al. 2021 subject, checked its hip, knee and ankle torques and ground forces against that subject's measured data, then attached the exo. The **actual controller code** reads the skeleton's hip angle and its torque is applied as on the bench.

**Does the simulated walker move like a real person?** Its joint torques follow the measured ones (hip r = 0.96, ankle 0.97, knee 0.78).

<img src="/images/exo_sim_vs_reznick.png" alt="Simulated joint torques vs measured human joint torques">

**Does the exo push at the right time?**

<img src="/images/exo_sim_timing_v3.png" alt="Gait phase tracking and assist timing in simulation">

1. The estimated stride progress runs **31 ± 20 ms** ahead of the true one.
2. The assist follows the hip's push-off torque, peaking **52 ms** after it: the 70 ms motor delay minus the early estimate. With perfect timing the peaks line up, so the gap comes from the delay, not the torque profile.

**How it fits together:**

| | Walking test (real) | Virtual bench | Simulated wearer |
|---|---|---|---|
| Wearer | me, treadmill | 10 recorded people | RL skeleton |
| Controller in the loop | yes | no (replay) | yes |
| Assist peak vs hip peak | ~15 ms | — | 52 ms late |
| Exo worn, motor off vs no exo | — | +1.8% | +0.5 / +0.9% (R/L) |
| 2 Nm vs no exo | — | −1.9% | −1.1 / −0.3% |

The sim's 52 ms uses the 70 ms bench motor delay; the shorter delay seen on the treadmill suggests the real one is smaller. Energy shows the same trend as the bench: carrying the exo costs a little, 2 Nm with correct timing pays it back. Values are hip positive work per stride.

Earlier I tried MyoAssist (22-muscle model), but muscles fired at the wrong times, so I moved to the torque-driven model for this timing question.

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
