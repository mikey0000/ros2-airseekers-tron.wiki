# Troubleshooting

| Symptom | Likely cause | Where to look |
|---|---|---|
| START refused, "heading not aligned" | No RTK fix yet, or stereo gyro missing after a host reboot | GUI hint card; `install_host_services.sh status` (stereo must be in IIO mode) |
| STUCK_NEEDS_HELP | Wheels slipping, steep slope, or outside the boundary | GUI banner shows the cause; press Reset, then Resume; `mission.log` |
| Dock refused or falls back to Nav2 | Mower is off the route graph (no drawn path connects it) | Map editor: add a drawn path to the dock corridor; `map_server_node` log |
| MOWING_INCOMPLETE, then idle | Strips skipped; `return_home_on_incomplete` decides what happens next | GUI banner; Settings → Battery |
| Corrupt bag chunks | Container killed mid-write or disk full | `deploy_to_mower.sh bags`; free space under `/userdata` |
| Wi-Fi chip missing in the header | Old GUI image, or `wifiStatus` not reaching the backend | Rebuild and reload the GUI image; hard-refresh the browser |
| Sim gate says INVALID | Loop below 18 Hz: wrong power profile or busy host | `powerprofilesctl set performance`; close other jobs; rerun |
| Laptop root fs full | Docker images, build trees and sim bags | `docker system df`; delete old `log/sim_gate/*` runs |
| `/dev/shm` fills up | Stale shared-memory segments from restarted nodes | `scripts/shm_gc.sh` (run by the container entry) |
| Node in a respawn loop | Crash at start, often a missing build | `deploy_to_mower.sh logs`; `scripts/crash_report.sh` |
| `No module named ...` in the sim | A changed package was not rebuilt | `./scripts/dev_build.sh build` |
| Mower root fs full | Something wrote outside `/userdata` | Keep everything under `/userdata` |

General tips:
- Inside the container run `ros2 daemon stop` before using the `ros2` CLI.
- After a re-flash, check the host services again ([[Getting-Root-On-The-Mower]]).
