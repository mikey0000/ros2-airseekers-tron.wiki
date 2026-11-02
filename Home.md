# Airseekers Tron ROS 2

This wiki covers an open-source ROS 2 Jazzy stack that replaces the stock software on the Airseekers Tron robot mower.
The stack runs in docker on the mower's RK3588 host computer.
A MowgliNext-based web GUI maps the garden and controls the mower from a phone or laptop.
No cloud account is needed.
The project is unofficial and not affiliated with Airseekers.

## Start here

1. [[Hardware]]: what is inside the mower.
2. [[Getting-Root-On-The-Mower]]: get a root login and back up the stock image.
3. [[Image-Script]]: set passwords in a copy of the rootfs image.
4. [[Setup-Guide]]: set up the dev laptop, build, run the simulator.
5. [[Simulation-And-Testing]]: unit tests and the sim gate.
6. [[Mower-Setup-And-Deploy]]: prepare the mower and deploy the stack.
7. [[GUI-And-Connectivity]]: the web app, Wi-Fi, Bluetooth, remote access.
8. [[Architecture-Overview]]: packages, control chain, localisation, mission.
9. [[Troubleshooting]]: common symptoms and where to look.
10. [[Contributing]]: branch, code and docs rules.

## Safety

- The blade is sharp and can start under software control. Keep hands and feet clear.
- For bench tests, lift the mower so the wheels are off the ground.
- Do not send motion commands to a mower on the ground unless you are watching it and can reach the stop button.
