<!-- GitHub profile README: create a public repo named exactly like your username (olamida) and put this file in it as README.md -->

# Yusuf Ndanusa Yahaya

**Decentralized coordination for ground + aerial autonomous systems: resource-constrained, communication-degraded, safety-critical.**

Electrical & computer engineer (B.Eng., COREN-registered) · M.Tech Embedded Systems (JNTU Hyderabad) · power-sector engineering, monitoring and evaluation · Abuja, Nigeria

I build small, honest simulations to answer one question at a time, publish the code, the numbers and the limitations, and then try to break my own results. I am preparing PhD applications in multi-agent autonomy and am open to conversations with supervisors.

---

## Featured project

### [`stc-corridors`](https://github.com/olamida/stc-corridors)
Decentralized **Spatio-Temporal Corridor** negotiation for mixed ground and aerial agents under packet loss.

![demo](https://raw.githubusercontent.com/olamida/stc-corridors/main/figures/demo_mixed_city.gif)

* 16 agents (drones landing on streets + ground vehicles), no central server, 30% of messages dropped.
* Against a reactive baseline, completed runs with zero collisions in 100% of cases (vs 0-17%) in four of five scenarios when the network is lossless; **stays collision-free in 90-100% of runs at 30% loss** with a 12-step lookahead in three scenarios.
* The README documents the failure modes, including a single-lane deadlock I have not yet solved.

`Python` · `space-time A*` · `lossy-network simulation` · `ablation study` · `14 tests + CI`

---

## Roadmap (public, in order)

| Status | Project | Question |
|:--:|---|---|
| ✅ v0.1 | `stc-corridors` | How does corridor lookahead trade safety, delay and bandwidth under packet loss? |
| ✅ v0.1 | `embedded-autonomy-sim` | How much autonomy fits a fixed-point C control loop? (modern re-do of my M.Tech driverless-car project) |
| ✅ v0.1 | `stc-formal` | Can a safety filter and a loss-probability bound be validated against counter-examples? |
| ⏳ next | `stc-human-aware` | What does it cost to respect pedestrians' predicted intent? |
| ✅ v0.1 | `pipeline-patrol-swarm` | How gracefully does a UAV/UGV patrol degrade when agents are lost? |
| ✅ v0.1 | `iot-energy-lab` | How much battery life does an adaptive reporting policy (portable C, 218 B on Cortex-M33) buy, and what does it cost in latency and accuracy? |
| ✅ v0.1 | `mesh-routing-sim` | How do routing metrics trade delivery, energy and lifetime in a lossy low-power mesh? |
| ✅ v0.1 | `rtos-sched-lab` | Do textbook real-time scheduling results survive a simulation check? |
| ✅ v0.1 | `riscv-iss-lab` | How do compiler flags and cache size change cost on a simulated RV32IM core? |
| ✅ v0.1 | `tinyml-edge-lab` | How few bits can a tiny neural net use on a microcontroller, and does QAT beat PTQ? |
| ✅ v0.1 | `ota-power-loss-lab` | Which firmware-update designs survive power loss at every flash operation? |
| ✅ v0.1 | `grid-edge-theft-detection` | Which detector finds energy theft on a feeder, how many inspections does it save, and how small can the model be? |
| ✅ v0.1 | `gps-denied-nav-lab` | How fast does navigation drift without GNSS, and can a monitor catch slow spoofing? |
| ✅ v0.1 | `counter-uav-acoustic-lab` | How far can a cheap acoustic node detect a small drone without firing on vehicles and birds? |
| ✅ v0.1 | `intermittent-compute-lab` | Which checkpoint policy lets a batteryless node finish its job with the right answer? |

---

## Research theme

All repositories study one question: *how do decentralized and edge systems stay dependable when resources are limited and faults are normal?* See [RESEARCH_MAP.md](https://github.com/olamida/olamida/blob/main/RESEARCH_MAP.md) for the map, and each README's Limitations for what the simulations cannot show. Everything is simulation so far; hardware validation on Silicon Labs EFR32MG21/MG24 boards is planned ([HARDWARE_PLAN.md](https://github.com/olamida/olamida/blob/main/HARDWARE_PLAN.md)).

## Background

* **Embedded & robotics:** M.Tech thesis on a driverless car (C on ATmega, IR path following, ultrasonic obstacle avoidance); mobile-robot workshop (line follower, light chaser, swarm robot); OpenCV skeleton-tracking project; drone design & operation certificate (NSQ Level 3).
* **Energy & infrastructure:** rural electrification studies, solar and wind projects, a hardware + dashboard prototype for electrical distribution-line theft monitoring, national power-sector training evaluation.
* **Quality & systems:** ISO 21001 Lead Auditor.

## Toolbox

**Daily:** Python · C/C++ · embedded firmware (ATmega/ARM) · OpenCV · Git
**Learning in public:** ROS 2 · model predictive control · Signal Temporal Logic · control barrier functions

## Skills demonstrated

| Skill | Repository that shows it |
|---|---|
| Decentralized multi-agent coordination | `stc-corridors`, `pipeline-patrol-swarm` |
| Formal safety and runtime verification | `stc-formal`, `rtos-sched-lab` |
| Embedded C, fixed point and numerics | `embedded-autonomy-sim`, `iot-energy-lab` |
| TinyML and quantisation | `tinyml-edge-lab`, `grid-edge-theft-detection`, `counter-uav-acoustic-lab` |
| Firmware update safety and fault injection | `ota-power-loss-lab`, `intermittent-compute-lab` |
| Low-power networking and routing | `mesh-routing-sim`, `iot-energy-lab` |
| Navigation and sensing under denial | `gps-denied-nav-lab`, `counter-uav-acoustic-lab` |
| Instruction-set simulation and toolchains | `riscv-iss-lab` |

Every row is simulation evidence only; see each README's Limitations and [HARDWARE_PLAN.md](HARDWARE_PLAN.md).

## Contact

[LinkedIn](https://www.linkedin.com/in/yusuf-n-yahaya) · yusufnyahaya@gmail.com
