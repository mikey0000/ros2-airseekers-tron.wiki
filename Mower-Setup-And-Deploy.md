# Mower setup and deploy

Everything runs from the dev laptop. The mower keeps all data under `/userdata`; its root fs is full.

## Before you start

- You have root on the mower ([[Getting-Root-On-The-Mower]]).
- The mower is idle on the dock.
- Set the login once:

```bash
export SSHPASS=<password>
export MOWER_HOST=<mower-ip>
export MOWER_USER=root          # or airseekers
```

## First-time mower prep

1. Ship the tree: `./scripts/deploy_to_mower.sh sync`.
2. Install the host services (udev rules, stereo host setup, stereo watchdog, power button, zram):

```bash
sudo /userdata/ros2_stack/scripts/install_host_services.sh
sudo /userdata/ros2_stack/scripts/install_host_services.sh status
```

3. Check: `ls -l /dev/serial_*` shows the stable names, `swapon --show` lists `/dev/zram0`.
4. Set up the cameras: `scripts/setup_cameras_device.sh` (see the stack docs for camera tuning).
5. Create the device-owned GUI config `config/gui/mowgli_robot.yaml` from `mowgli_robot.yaml.seed`. It holds the map datum and GUI-saved settings. The dock pose is saved next to the maps under `/userdata/ros2`.
6. `uninstall` reverses all host changes.

## Deploy loop

```bash
./scripts/deploy_to_mower.sh sync    # rsync the working tree
./scripts/deploy_to_mower.sh image   # only when docker/Dockerfile.jazzy changed
./scripts/deploy_to_mower.sh build   # colcon build on the mower
./scripts/deploy_to_mower.sh down    # stop the stack
./scripts/deploy_to_mower.sh up      # start stack + GUI
```

- **`sync` does not restart anything.** Restart with `up` or `docker restart mower_jazzy`.
- A Python-only change needs `sync` and a restart.
- New packages, C++, messages and launch files also need `build`.
- `sync` never overwrites `config/gui/mowgli_robot.yaml`.
- `sync` ships uncommitted edits too. Run tests first.

## GUI image

```bash
ARCH=arm64 ./gui/build.sh
docker save mower-gui:arm64 | gzip | sshpass -e ssh $MOWER_USER@$MOWER_HOST 'gunzip | docker load'
sshpass -e ssh $MOWER_USER@$MOWER_HOST 'cd /userdata/ros2_stack && docker compose \
  -f docker/docker-compose.yml -f docker/docker-compose.gui.yml up -d --force-recreate mower_gui'
```

If the loaded tag differs from the one compose expects, `docker tag` it. Hard-refresh the browser afterwards (Ctrl+Shift+R; the service worker caches the old app).

The image load is slow over a weak Wi-Fi link; do it while the mower is docked near the access point, or over Ethernet. Deploy the stack and the GUI together: the GUI's Bluetooth and Wi-Fi features depend on the matching stack version.

## After a restart, check

- `docker ps` shows `mower_jazzy` and `mower_gui` up.
- `./scripts/deploy_to_mower.sh logs`: no node in a respawn loop, Nav2 nodes active.
- `http://<mower-ip>:4006` loads and shows pose, battery and mission state.
- The header Wi-Fi chip is shown.
- GNSS shows an RTK fix before you start a mow.
- `./scripts/crash_report.sh` lists crashes since the deploy.
