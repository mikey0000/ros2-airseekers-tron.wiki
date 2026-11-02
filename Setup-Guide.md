# Setup guide (dev laptop)

## Prerequisites

- An x86_64 Linux laptop.
- Docker and git.
- Plenty of free disk: the docker images and build tree take tens of GB.
- `sshpass` and `rsync` for deploying later.

## 1. Clone

```bash
git clone --recurse-submodules <repo-url>
cd ros2_stack
```

## 2. Build the base images

```bash
./scripts/build_f2c.sh                 # Fields2Cover layer, amd64
ARCH=arm64 ./scripts/build_f2c.sh      # arm64 layer, needed for the mower image
```

`dev_build.sh` builds the `mower:jazzy-dev-amd64` dev image when it is missing.
`scripts/build.sh` builds the arm64 mower image; you normally run it through [[Mower-Setup-And-Deploy]].

## 3. Build and test

```bash
./scripts/dev_build.sh build
./scripts/dev_build.sh test
./scripts/dev_build.sh build --packages-select <pkg>   # one package
./scripts/dev_build.sh shell                           # shell in the dev image
```

- Every mode runs localhost-only on a private DDS domain, so it never reaches the mower.
- After a ROS distro change run `./scripts/dev_build.sh clean` once.

## 4. Run the simulator with the GUI

1. Copy `third_party/mowglinext/gui/web/.env.example` to `.env` and add a Mapbox token.
2. Build the GUI for amd64 and start:

```bash
./scripts/sim_gui.sh build-gui
./scripts/sim_gui.sh up            # default world: garden
```

3. Open http://localhost:4006.
4. Stop with `./scripts/sim_gui.sh down`.

Rebuild the GUI after any GUI change. `up` warns when the image is older than the source.

## 5. Run a sim gate

```bash
./scripts/sim_gate.sh -d -s 2 -x 3 -n mytest
```

- It refuses to start unless `powerprofilesctl get` says `performance`.
- Run `powerprofilesctl set performance` first.
- Keep the host quiet: no other builds or sims. It prints the load average.
- A slow host gives an INVALID run, not a FAIL.

## Where outputs go

- Build: `build/`, `install/`, `log/` in `ros2_stack`.
- Sim gate: `log/sim_gate/<name>/` with `verdict.txt`, `result.json`, logs and the bag.

Next: [[Simulation-And-Testing]].
