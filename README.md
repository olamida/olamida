<!-- GitHub profile README: public repo named exactly like the username (olamida). -->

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
| ⏳ | `grid-edge-theft-detection` | How small can an edge model for non-technical-loss detection be? |

---

## Skills demonstrated

Each skill below is backed by a public repository with code, seeded results and a documented limitations section.

| Skill | Repository that proves it |
|---|---|
| Decentralized multi-agent planning & negotiation | [`stc-corridors`](https://github.com/olamida/stc-corridors), [`stc-multi-vehicle-coordination`](https://github.com/olamida/stc-multi-vehicle-coordination) |
| Multi-agent patrol & task allocation | [`pipeline-patrol-swarm`](https://github.com/olamida/pipeline-patrol-swarm) |
| Verification, runtime monitoring & schedulability analysis | [`stc-formal`](https://github.com/olamida/stc-formal), [`rtos-sched-lab`](https://github.com/olamida/rtos-sched-lab) |
| Embedded C and fixed-point numerics | [`embedded-autonomy-sim`](https://github.com/olamida/embedded-autonomy-sim), [`iot-energy-lab`](https://github.com/olamida/iot-energy-lab) |
| Low-power networking & routing | [`mesh-routing-sim`](https://github.com/olamida/mesh-routing-sim) |
| Reproducible simulation & experiment design | all of the above — seeded experiments, `results/` CSVs and CI on every repository |

---

## Background

* **Embedded & robotics:** M.Tech thesis on a driverless car (C on ATmega, IR path following, ultrasonic obstacle avoidance); mobile-robot workshop (line follower, light chaser, swarm robot); OpenCV skeleton-tracking project; drone design & operation certificate (NSQ Level 3).
* **Energy & infrastructure:** rural electrification studies, solar and wind projects, a hardware + dashboard prototype for electrical distribution-line theft monitoring, national power-sector training evaluation.
* **Quality & systems:** ISO 21001 Lead Auditor.

## Toolbox

**Daily:** Python · C/C++ · embedded firmware (ATmega/ARM) · OpenCV · Git
**Learning in public:** ROS 2 · model predictive control · Signal Temporal Logic · control barrier functions

## Contact

[LinkedIn](https://www.linkedin.com/in/yusuf-n-yahaya) · yusufnyahaya@gmail.com
