# GUI and connectivity

Open `http://<mower-ip>:4006` on the same network as the mower.
The GUI has no login. Keep it on a network you trust.

## Pages

- **Home**: state, battery, health check, start / pause / home.
- **Map**: live pose, plan preview, mow progress, joystick, emergency stop.
- **Map editor**: record boundaries by driving, add no-go zones, obstacles and drawn paths.
- **Areas**: per-area pattern, angle, edge laps, cutting height, speed.
- **Schedule**: mow times and rules (rain, low battery).
- **Diagnostics**: sensors, nodes, alerts.
- **Logs**: node log output.
- **Settings**: robot, battery, connection, network, remote access.

## Wi-Fi

- The header shows a Wi-Fi chip with the link quality.
- If the chip is missing, see [[Troubleshooting]].
- The mower's radio roams poorly between access points.
- Lock the mower's SSID to one band and one access point on your router if you can.
- A strong 5 GHz signal at the dock and across the lawn matters most for the joystick.
- The joystick stops the mower if commands stop for 0.25 s.

## Bluetooth

The whole GUI except video can run over the mower's Bluetooth LE module.

Requirements:
- Chrome or Edge on Android, Windows, macOS or Linux. iPhone is not supported.
- A secure origin: open the app over HTTPS once.

Steps:
1. On Wi-Fi, open Settings → Remote access → "Secure origin (HTTPS)" and install the mower's CA.
2. Open `https://<mower-ip>:4443` once. The app stores the Bluetooth token.
3. Settings → Connection → "Connect a Bluetooth mower". Pick the `AIRSEEKERS_…` device.
4. Switch between Wi-Fi and Bluetooth in Settings → Connection or with the header chip.

Expect about 5 KB/s down, 1.5 KB/s up and 80 ms round trip. Reconnecting can take 20-30 s.

## Tailscale remote access

- The GUI can start a Tailscale sidecar container (Settings → Remote access).
- It publishes the GUI at `https://<node>.<tailnet>.ts.net` with a real certificate.
- This also counts as a secure origin for Bluetooth.
- In the Tailscale admin console, enable MagicDNS and HTTPS certificates first.
- It works over the mower's LTE link.
- Video is not served over Tailscale.

## Wi-Fi setup from the GUI

Settings → Network (Tron profile): current link, band lock (Auto / 2.4 GHz / 5 GHz), power save,
scanned networks with Join, saved networks with Connect and Forget. Changes need the app's stored
token (the same one Bluetooth uses; fetched automatically on Wi-Fi) and drop the current link, so
pair Bluetooth first as the way back in. If the page says Wi-Fi setup is not available, the GUI
container cannot reach NetworkManager over D-Bus: check the `/run/dbus/system_bus_socket` mount
in `docker/docker-compose.gui.yml` and any AppArmor profile on the container.

Band advice: this mower's radio is single-antenna. 5 GHz gives the fastest link near the access
point; 2.4 GHz reaches further but can fall to legacy rates on a busy channel, which makes the GUI
reconnect constantly. Check the round-trip time in the Connection section after a change.
