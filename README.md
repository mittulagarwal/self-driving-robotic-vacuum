# Self-Driving Robotic Vacuum Cleaner

My BCA graduation project: an autonomous robotic vacuum that navigates forward and avoids obstacles using an ultrasonic sensor.

## Features

- Forward automatic movement
- Obstacle detection via HC-SR04 ultrasonic sensor
- Stop-and-turn obstacle avoidance
- Built on Arduino with L298N motor driver

## Hardware Used

- Arduino Uno/Nano
- L298N Motor Driver
- 2 × DC Motors + Wheels
- HC-SR04 Ultrasonic Sensor
- Chassis + Battery Pack

## How It Works

1. Ultrasonic sensor measures distance ahead.
2. If distance > 20 cm → robot moves forward.
3. If obstacle < 20 cm → robot stops, turns right, then continues.

## Pin Connections

| Component | Arduino Pin |
|-----------|-------------|
| Motor ENA | 5 |
| Motor IN1 | 6 |
| Motor IN2 | 7 |
| Motor ENB | 9 |
| Motor IN3 | 10 |
| Motor IN4 | 11 |
| Ultrasonic TRIG | 2 |
| Ultrasonic ECHO | 3 |

## Skills Demonstrated

- Embedded C++ (Arduino)
- Sensor interfacing
- Motor driver control
- Basic robotics / obstacle avoidance

## Note

For a more advanced version with servo-based scanning and suction motor control, see the [robotic-vacuum-cleaner](https://github.com/mittulagarwal/robotic-vacuum-cleaner) repository.

## Author

**Mittul Agarwal** — BCA Graduate | Data Specialist at YipitData
