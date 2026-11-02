# Architecture overview

All nodes start from `ros2 launch mower_bringup mower.launch.py` inside the `mower_jazzy` container.

## Packages

| Package | Responsibility |
|---|---|
| `mower_mcu_driver` | Serial link to the MCU: wheels, blade, bumper, battery, `/odom` |
| `um960_gps_driver` | RTK GNSS receiver: `/fix`, heading sentences |
| `wit_imu_driver` | WIT IMU: `/imu/data` |
| `mower_cameras` | OA, rear and stereo cameras, stereo IMU, stereo depth |
| `mower_localization` | Dual EKF, GPS gate, heading aligner |
| `mower_map` | Areas, no-go zones, drawn paths, route graph, dock pose |
| `mower_coverage` | Coverage planning with Fields2Cover |
| `mower_navigation` | Nav2 config, controllers, collision monitor |
| `mower_control` | `cmd_vel_slew`, slip detector, IMU calibration, supervisor, bag recorder |
| `mower_docking` | Undock and dock on the marker |
| `mower_mission` | Mission state machine |
| `mower_teleop` | `twist_mux` and the joystick WebSocket relay |
| `mower_gui_bridge` | ROS side of the web GUI |
| `det_ros`, `det_range`, `mower_vision` | NPU object detection, ranging, obstacle policy |
| `mower_sim` | Headless simulator |
| `mower_interfaces` | Messages and services |

## Control chain

```
controller -> velocity smoother -> collision monitor -> twist_mux -> cmd_vel_slew -> mower_mcu_driver -> MCU
```

- `twist_mux` picks between navigation, teleop and emergency inputs.
- `cmd_vel_slew` shapes the command, stops at once on zero, and only passes motion in states that allow it.
- A stale command, lost link or crashed node stops the wheels.

## Localisation

- Two EKFs: `ekf_odom` (wheels and IMU, no GPS) and `ekf_map` (adds RTK).
- `gps_gate` passes only good-quality fixes.
- The heading aligner sets the absolute yaw from RTK course-over-ground, the dock seed and the stereo gyro.
- START is refused until the heading is aligned.

## Mission

`mower_mission` runs a finite state machine.
START undocks, waits for RTK, aligns the heading, plans the areas, transits, mows each sub-path, returns and docks.
It pauses for obstacles, returns home on low battery or rain, and resumes where it stopped.
Failure states are STUCK_NEEDS_HELP, MOWING_INCOMPLETE, NAV_TO_DOCK_FAILED, UNDOCK_FAILED and EMERGENCY.

## GUI backend and bridge

The `mower_gui` container runs the MowgliNext Go backend and web app on port 4006 (HTTPS on 4443).
It talks to ROS through `foxglove_bridge` (port 8765) and a joystick relay (port 8766).
`mower_gui_bridge` maps the stack's topics and services to what the GUI expects, and owns the map datum.
See [[GUI-And-Connectivity]].
