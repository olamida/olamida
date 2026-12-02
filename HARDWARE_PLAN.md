# Hardware validation plan (Silicon Labs EFR32MG21 / EFR32MG24)

Goal: turn the simulation claims that matter most into measured ones, with a protocol a supervisor can audit. Do not publish a number from hardware until it follows the rules in section 4.
Items marked [verify] depend on your exact board and SDK version; check the Silicon Labs documentation for your kit before relying on them.

## 1. Measurements, in priority order
| # | Claim to test | Repo | Measurement | Output file |
|---|---|---|---|---|
| 1 | Energy per reporting cycle and lifetime estimates use placeholder power values | `iot-energy-lab` | Current in deep sleep, active (CPU only), sensor read, radio TX, radio RX, with the Simplicity Studio Energy Profiler or Advanced Energy Monitor if your kit has it [verify]; export the trace | `data/hw_current_<state>.csv` |
| 2 | An int8 MLP costs a few hundred bytes and a few hundred MACs | `tinyml-edge-lab`, `counter-uav-acoustic-lab` | Flash and RAM from the linker map; cycles per inference from the DWT cycle counter (Cortex-M33); energy per inference from the current trace around a GPIO marker. If your SDK offers the MVP accelerator path, run the same model on CPU and MVP [verify] | `data/hw_inference.csv` |
| 3 | A/B updates with verification never brick | `ota-power-loss-lab` | Cut power at random points during a bootloader update using a GPIO-controlled supply or relay; after each cut, record whether the board boots, which image, and whether it recovers. At least 100 cuts per design | `data/hw_ota_cuts.csv` |
| 4 | Acoustic detection range and false alarms | `counter-uav-acoustic-lab` | Record a MEMS microphone (PDM or I2S on a board that supports it [verify]) for drone, vehicle, wind and bird sources at measured distances; report levels with a calibrated sound-level meter or a phone app clearly labelled as uncalibrated | `data/audio/*.wav` + `data/labels.csv` |
| 5 | Energy-harvesting checkpoint behaviour | `intermittent-compute-lab` | A capacitor charged through a resistor from a bench supply, brown-out reset, and a non-volatile store. MG21 and MG24 have no FRAM, so use external FRAM or accept flash write energy and say so [verify] | `data/hw_intermittent.csv` |

## 2. Measurement protocol (all items)
* Record: board name and revision, SDK and compiler version, firmware commit hash, supply voltage, temperature (approximate), date, and who ran it.
* Warm up, then repeat each measurement at least 10 times; report the median and the spread (min to max, or a 95% interval) and the number of repeats.
* Keep the raw trace files in the repo (`data/`), unprocessed, with a small script that regenerates every table from them.
* Calibrate the measurement chain before you trust it: a known resistor load, or a multimeter in series, to confirm the profiler reads correctly.
* Change one thing at a time and write down what changed in the log.

## 3. Updating the repositories after measuring
1. Add a `data/` folder and a `scripts/analyse_*.py` that reads the raw files and writes `results/hw_*.csv`.
2. Add a "Measured on hardware" section to the README, separate from "Simulated", with the board, setup photo and the table.
3. Replace placeholder values only with measured or cited datasheet values, and cite the source or the trace file.
4. Keep the simulation-versus-hardware gap visible: a table with simulated value, measured value and the ratio is more convincing than agreement.

## 4. Rules for claims
* Report what was measured, on which board, with how many repeats. Do not extrapolate battery life beyond the measured states without saying so.
* If a measurement contradicts the simulation, publish both and explain; that is a research result, not a failure.
* Never describe a vendor figure as measured by you, or the reverse.
