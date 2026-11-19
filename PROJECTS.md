# Projects index

A one-line index of the public repositories. Every "key result" below is copied from the
project's own `results/` folder and README; see each repository for the full tables and
Limitations section.

| Project | Question | Key result (one line) | Language | Link |
|---|---|---|---|---|
| stc-corridors | How does corridor lookahead H trade safety, delay and bandwidth under packet loss? | 100% clean runs lossless in 4/5 scenarios; 90-100% collision-free at 30% loss with H=12 | Python | [repo](https://github.com/olamida/stc-corridors) |
| stc-formal | How safe is the corridor protocol exactly, and what is the smallest failure that breaks it? | All 4,104 two-agent 3x3 instances safe lossless; 2 blackout ticks break 384 (sensing) / 624 (no sensing) | Python | [repo](https://github.com/olamida/stc-formal) |
| embedded-autonomy-sim | How few bits can a fixed-point line-following controller get away with? | Q5+ completes all 120 laps; Cortex-M0 fixed 380 B / 0 helper calls vs float 568 B / 40 | C, Python | [repo](https://github.com/olamida/embedded-autonomy-sim) |
| pipeline-patrol-swarm | How gracefully does a mixed UAV/UGV patrol degrade when agents are lost? | Gossip mean TTD 20.8 vs cyclic 27.7; at 60% failures gossip leaves 1.4% events undetected | Python | [repo](https://github.com/olamida/pipeline-patrol-swarm) |
| iot-energy-lab | How much battery life does a smarter reporting policy buy, and what does it cost? | Adaptive 10-120 s: 8.08 y at 59 s event latency vs periodic-300 s 8.23 y at 151 s | C, Python | [repo](https://github.com/olamida/iot-energy-lab) |
| mesh-routing-sim | How do routing metrics trade delivery, energy and network lifetime in a lossy mesh? | ETX PDR 0.83 vs hop 0.55 / flood 0.33; energy-aware delays first death ~777 ticks vs ETX | Python | [repo](https://github.com/olamida/mesh-routing-sim) |
| rtos-sched-lab | Can textbook real-time scheduling results be checked against a simulation? | Analysis and simulation agree on all 3,600 task sets; priority inversion H response 8 -> 87 ticks without a protocol | Python | [repo](https://github.com/olamida/rtos-sched-lab) |
| stc-multi-vehicle-coordination | Can 4-8 ground vehicles cross a shared workspace safely with no central planner? | 100% success, zero collisions; conflicts resolved 0 / 11 / 21 for 4 / 6 / 8 agents | Python | [repo](https://github.com/olamida/stc-multi-vehicle-coordination) |

Planned, not yet started: `stc-human-aware` (predicted pedestrian intent) and
`grid-edge-theft-detection` (small edge model for non-technical loss).
