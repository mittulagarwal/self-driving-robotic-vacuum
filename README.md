# Self-Driving Robotic Vacuum Cleaner

This project is my BCA/Bachelor graduation project: a small **autonomous robotic vacuum** that can move forward and avoid obstacles using an ultrasonic sensor.

## Features
- Moves forward automatically
- Uses ultrasonic sensor to detect obstacles
- Stops and turns when an obstacle is close
- Built on Arduino with a motor driver and DC motors

## Hardware Used
- Arduino (e.g. Uno / Nano)
- L298N motor driver
- 2 x DC motors + wheels
- Ultrasonic sensor (HC-SR04)
- Chassis + battery pack

## How It Works
1. The ultrasonic sensor measures distance in front of the robot.
2. If distance > 20 cm → robot moves forward.
3. If an obstacle is detected (< 20 cm) → robot stops and turns right, then continues.

## Skills Demonstrated
- Embedded C++ (Arduino)
- Interfacing sensors and motor drivers
- Basic robotics and obstacle avoidance logic

## About Me
I'm **Mittul Agarwal**, learning software development, IoT and full stack web development.  
This project is part of my graduation and showcases my interest in robotics and automation.
