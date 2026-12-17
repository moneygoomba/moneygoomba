# Anthony | Electrical engineering portfolio

My background is in commissioning utility-scale battery storage. These are small, reproducible studies of things I want to understand better: what a fault looks like in the logs, why a current loop gets stuck at a limit, and how much a site can actually deliver after losing equipment.

**[Browse the full Projects showcase](https://moneygoomba.github.io/bess-yard-studio/projects.html)**

## Start here

**[Gridyard Studio](https://moneygoomba.github.io/bess-yard-studio/)** · [Source](https://github.com/moneygoomba/bess-yard-studio)  
Orbit a fictional 32 MW battery yard, jump to the feeder outage and compare how two dispatch policies handle it.

**[Digital Current Loop](https://github.com/moneygoomba/digital-current-loop)**  
Compare plain PI against back-calculation anti-windup after a deliberately unreachable setpoint. Includes a 27-corner sweep and the response plot.

**[Power Quality Event Lab](https://github.com/moneygoomba/power-quality-event-lab)**  
Separate a voltage sag from a harmonic burst using RMS, phase-sequence components and a nominal-cycle DFT.

## Three-minute engineering walkthrough

1. **[Gridyard Studio](https://moneygoomba.github.io/bess-yard-studio/): Where does the missing MW go?** Enter the yard and jump to the feeder fault at minute 24. Switching from fixed shares to adaptive dispatch raises delivery from **21 to 24 MW** against a **28 MW** request. Redistribution recovers unused headroom; it cannot replace the lost feeder. The model is a dispatch replay, not a load-flow study.
2. **[Digital Current Loop](https://github.com/moneygoomba/digital-current-loop#check-the-committed-benchmark): What happens once the voltage limit clears?** Open the response plot and compare the two controllers after the command drops to 10 A. With back calculation the nominal simulated loop settles in **30.6 ms**; the plain PI loop does not settle within the recorded window. Run `python verify.py` to regenerate the benchmark.
3. **[Power Quality Event Lab](https://github.com/moneygoomba/power-quality-event-lab#off-nominal-frequency-312-synthetic-windows): Can a clean wave look distorted?** Look at the 63 Hz point in the frequency sweep. Clean synthetic input reads as high as **9.51% THD** through a fixed 60 Hz window. It's spectral leakage, not a real harmonic. Reproduce the plot and CSV with `python frequency_sweep.py --check`.

## Everyday tools

**[ShiftGap](https://moneygoomba.github.io/shiftgap-check/)** · [Source](https://github.com/moneygoomba/shiftgap-check)

Compare shifts you logged with recorded hours by date. Handles overnight shifts and breaks; no sign-in or upload.

**[Log Pair](https://moneygoomba.github.io/log-pair/)** · [Source](https://github.com/moneygoomba/log-pair)

Compare timestamped CSV logs after applying a clock offset. See missing or ambiguous rows with source-line references, without uploading the files.

## More engineering notebooks and tools

| Project | Question it answers |
| --- | --- |
| [Fleet Replay](https://moneygoomba.github.io/bess-fleet-replay/) · [source](https://github.com/moneygoomba/bess-fleet-replay) | What can an eight-cabinet fleet still deliver during an outage and a thermal derate? |
| [Fault Replay](https://github.com/moneygoomba/bess-fault-replay) | Which alarms actually line up with an upstream loss once the clocks are aligned? |
| [State Observer](https://github.com/moneygoomba/bess-state-observer) | Can the charge estimate stay useful during sensor dropouts and spikes? |
| [Grid Frequency Study](https://moneygoomba.github.io/bess-yard-studio/frequency-study/) | How much does fast battery support change a synthetic frequency dip, and what happens when the reserve runs out? |
| [Availability Monte Carlo](https://github.com/moneygoomba/bess-availability-monte-carlo) | Why can a split feeder reduce unserved energy but increase shortfall hours? |
| [Dispatch Lab](https://github.com/moneygoomba/bess-dispatch-lab) | How do efficiency, inverter limits and reserve change an idealized dispatch schedule? |
| [RC Step Response](https://github.com/moneygoomba/rc-step-response) | Does the LTspice transient match the closed-form RC result? |
| [Telemetry Check](https://github.com/moneygoomba/bess-telemetry-check) | Can a small parser make heartbeat gaps easier to see? |

These are independent portfolio projects, not university submissions or production control code. All site data is synthetic. Each repo documents what the model does, how to reproduce the output, and where it stops being a good approximation.
