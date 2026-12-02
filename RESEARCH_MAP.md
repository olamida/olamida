# Research map: one question, fourteen studies

**Theme.** *How do decentralized autonomous and edge systems stay dependable when resources and communication are limited and faults are normal?*
Each repository isolates one fault or constraint, models it explicitly, measures a decision-relevant quantity, and states what the model cannot show.
Everything is simulation; none of it is hardware evidence yet (see `HARDWARE_PLAN.md` for the validation plan).

| Constraint or fault | Repository | Decision it informs | Funding / research theme it touches |
|---|---|---|---|
| Lost messages between agents | `stc-corridors`, `stc-formal` | How much lookahead a fleet must broadcast; what a simulation success rate does not prove | Multi-UAV / multi-robot coordination, safety verification |
| Agent loss, tampering events | `pipeline-patrol-swarm` | Patrol policy for pipelines and lines when agents fail | Infrastructure protection, swarm robotics |
| GNSS denial and spoofing | `gps-denied-nav-lab` | Aiding needed to bound drift; whether a monitor catches slow spoofing | GPS-denied navigation, resilient autonomy |
| Rotor sound against noise and distractors | `counter-uav-acoustic-lab` | Range and false-alarm trade-off of a cheap acoustic node, in MCU compute | Counter-UAS, edge AI |
| Tampering and losses in power distribution | `grid-edge-theft-detection` | Which detector, and how many inspections, for energy theft, with an MCU-sized model | Smart grid CPS, TinyML |
| Tiny compute budget | `tinyml-edge-lab`, `embedded-autonomy-sim` | How few bits a model or controller needs, with measured footprint | TinyML, hardware/software co-design |
| Limited energy | `iot-energy-lab`, `mesh-routing-sim` | Reporting policy and routing metric for battery nodes | Low-power IoT, wireless sensor networks |
| No energy at all (harvesting) | `intermittent-compute-lab` | Checkpoint policy that finishes the job and gets the right answer | Batteryless / intermittent computing |
| Power loss during update | `ota-power-loss-lab` | Which update-design ingredients prevent bricking | IoT security, firmware integrity |
| Deadlines | `rtos-sched-lab` | Admission test and locking protocol that meet deadlines | Real-time systems |
| Trust in the tools | `riscv-iss-lab` | Whether an instruction-set simulator can support compiler and cache studies | RISC-V, co-design |

## What this portfolio does not yet show (say so in applications)
* No hardware measurements: all power, latency and acoustic values are modelled. The Silicon Labs EFR32MG21 and MG24 boards are the route to the first measured results.
* No SLAM or visual-inertial pipeline, no ROS 2 or PX4 integration, no CARLA or Gazebo scenario, no post-quantum cryptography.
* No peer-reviewed publication. A single well-scoped preprint is the next artefact (see `SCHOLARSHIP_STRATEGY.md`).

## Method that every repository follows
Named published methods as the baseline; a seeded experiment; every README number copied from a CSV; a Limitations section; tests that include at least one that would catch a wrong result.
