# OpenScout

OpenScout is a Wi-Fi and wireless-controlled mobile robot platform built around
an Arduino GIGA R1 WiFi robot controller and an Arduino Uno remote.

## Repository layout

```text
arduino/
  robot/        Robot controller sketch and supporting Arduino source
  transmitter/  Arduino Uno wireless remote control sketch
  tests/        FreeRTOS test sketch and example library archive
docs/
  arduino_setup.md
  circuit_assembly_instructions.md
  circuit_assembly_wireless.md
  library_setup.md
  InstructionManual.pdf
  images/       Wiring diagrams and screenshots
mechanical/
  3d-models/    STL mesh files
  cad/          SolidWorks and Fusion 360 source files
ros2/
  Dockerfile
  docker-compose.yml
  ros_bridge.py
  launch.sh
  quick_start.sh
  start_teleop.sh
```

## What you need

- Arduino GIGA R1 WiFi
- Arduino Uno
- L298N motor driver
- One 12 V DC motor supply
- HC-12 wireless module
- 16 x 2 LCD display
- 4 x 4 keypad
- Arduino IDE
- Docker with Docker Compose
- ROS 2 Humble (inside the provided container)

## Quick start

1. Install the Arduino libraries listed in
   [`docs/library_setup.md`](docs/library_setup.md).
2. Follow [`docs/circuit_assembly_instructions.md`](docs/circuit_assembly_instructions.md)
   to wire and upload the robot controller.
3. Optionally follow [`docs/circuit_assembly_wireless.md`](docs/circuit_assembly_wireless.md)
   to build the Arduino Uno remote.
4. Add your Wi-Fi credentials in
   [`arduino/robot/wifi_manager.cpp`](arduino/robot/wifi_manager.cpp).
5. Upload `arduino/robot/OpenScoutArduinoCode.ino` to the Arduino GIGA R1.
6. Upload `arduino/transmitter/OpenScoutTransmitterCode.ino` to the Arduino Uno.

## Start the ROS 2 bridge

Run all commands from `ros2/`:

```bash
cd ros2
docker compose build
./quick_start.sh
```

Enter the Arduino GIGA IP address when prompted. In another terminal:

```bash
cd ros2
./start_teleop.sh
```

The bridge converts ROS 2 `/cmd_vel` messages into TCP commands for the
Arduino at port `8888`.

## Documentation

- [Arduino setup](docs/arduino_setup.md)
- [Robot and circuit assembly](docs/circuit_assembly_instructions.md)
- [Wireless remote assembly](docs/circuit_assembly_wireless.md)
- [Arduino library setup](docs/library_setup.md)
- [Printed instruction manual](docs/InstructionManual.pdf)