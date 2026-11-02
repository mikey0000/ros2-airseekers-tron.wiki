# Simulation and testing

## Unit tests

```bash
./scripts/dev_build.sh test
./scripts/dev_build.sh test --packages-select <pkg>
```

## Sim gate

One command mows the real-map world from dock to dock and judges it.
Every behaviour change must pass it before it goes to the field.

```bash
./scripts/sim_gate.sh                  # ideal drive
./scripts/sim_gate.sh -d -s 2 -x 3     # disturbance, seed 2, 3x real time
```

Criteria, judged from simulator ground truth:

- **a**: no sample more than 0.10 m outside the allowed areas.
- **b**: zero hard-boundary trips.
- **c**: mowing complete, then docked and charging.
- **d**: no STUCK_NEEDS_HELP, no skipped sub-paths, no costmap-fallback transits.
- **e**: corner deviation at most 0.15 m.
- **f**: zero one-wheel ticks on `/cmd_vel`.
- **g**: time pivoting vs moving (reported).
- **h**: mowing cross-track p99 at most 0.10 m on lines, arcs and corners.
- **i**: mower body over the plan (side, nose, sweep) and in transit.

## Validity rules

- The controller loop must hold at least 18 Hz in sim time. Below that the run is INVALID (exit 4).
- The power profile must be `performance`. The gate refuses to start otherwise.
- Keep the host quiet: no other builds, sims or heavy apps.
- Criteria a and i vary by about ±0.05 m between identical runs.
- So compare several runs per side before calling a small change better or worse.
- Run one gate at a time on a machine.

## Where verdicts live

- `log/sim_gate/<name>/verdict.txt`: the PASS/FAIL table.
- `log/sim_gate/<name>/result.json`: the numbers.
- `mission.log`, `launch.log` and the bag sit next to them.
- Exit code 0 means PASS.

See also [[Setup-Guide]] and [[Troubleshooting]].
