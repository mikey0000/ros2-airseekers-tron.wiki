# Hardware

## Host computer

- Rockchip RK3588S, 4x Cortex-A76 + 4x Cortex-A55.
- About 4 GB RAM, 16 GB eMMC plus `/userdata`.
- NPU (~6 TOPS) used for object detection.
- Ubuntu 20.04 with a Rockchip BSP kernel. The ROS 2 stack runs in docker.
- Wi-Fi, Bluetooth LE module, Quectel LTE modem.

## Microcontrollers

- Artery AT32 MCUs for chassis, cutter, battery and RTK rover.
- They keep their stock firmware. Never reflash them.
- The host talks to the chassis MCU over serial.

## Sensors

- RTK GNSS: Unicore UM960 receiver.
- RTK corrections: LoRa link to the stock base station (NTRIP also possible).
- WIT IMU on serial.
- Front stereo module (Metoak) with its own IMU (ICM-40608) and a magnetometer.
- OA (obstacle-avoidance) camera streams from the stereo module.
- Rear USB camera.
- Bumper.
- Lift sensor.
- Tilt detection.
- Rain sensor.
- Charge contacts and dock marker for docking.

## Actuators

- Two drive motors (differential drive).
- Blade motor and cutting-height motor.
- Lights.

## Not used

- Lidar: the stock software supports one, but it is not fitted.
- Stock VIO is replaced; OpenVINS is optional and off by default.

## Dual-antenna heading upgrade

A UM982 dual-antenna receiver would give an absolute heading at every start.
The driver already parses its heading sentences.
See `docs/HEADING_RECEIVER_2026-11.md` in the stack repo for candidates, antenna baseline and wiring.
