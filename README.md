# Human Following Robot

## Project Overview

The Human Following Robot is a sensor-based robotic system developed using an Arduino Uno. The main purpose of the robot is to follow the direction of a person's hand.

The robot uses an ultrasonic sensor to detect the distance of the hand/object in front of it and two IR sensors to detect the left and right direction. The Arduino Uno processes the sensor inputs and controls the DC motors through an L293D motor driver.

When the hand is detected in front of the robot within the specified distance, the robot moves forward. When the hand moves towards the left or right, the corresponding IR sensor detects the direction and the robot turns accordingly.

## Objectives

- To develop a robot that responds to hand direction.
- To detect the distance of the hand/object using an ultrasonic sensor.
- To detect left and right hand direction using IR sensors.
- To control the movement of the robot using DC motors.
- To implement a simple sensor-based robotic system using Arduino Uno.

## Components Used

- Arduino Uno
- L293D Motor Driver
- HC-SR04 Ultrasonic Sensor
- 2 × IR Sensors
- Servo Motor
- 4 × DC Motors
- 4 × Wheels
- Battery
- Jumper Wires

## Working Principle

The robot uses three sensors for detecting the position and direction of the hand:

1. **Ultrasonic Sensor**
   - Detects the distance of the hand/object in front of the robot.
   - Helps determine whether the hand is within the required detection range.

2. **Left IR Sensor**
   - Detects the hand/object towards the left side.
   - The Arduino processes this input and commands the robot to turn left.

3. **Right IR Sensor**
   - Detects the hand/object towards the right side.
   - The Arduino processes this input and commands the robot to turn right.

The Arduino Uno acts as the main controller. Based on the sensor inputs, it sends signals to the L293D motor driver, which controls the direction of the DC motors.

### Basic Movement

| Sensor Condition | Robot Movement |
|---|---|
| Hand detected in front | Moves forward |
| Hand detected on left | Turns left |
| Hand detected on right | Turns right |
| Hand/object outside detection range | Stops |

## System Architecture

```text
        Hand / Object
              ↓
    ┌───────────────────┐
    │  Ultrasonic Sensor│
    │    + 2 IR Sensors │
    └─────────┬─────────┘
              ↓
        ┌─────────────┐
        │  Arduino Uno│
        └──────┬──────┘
               ↓
       ┌───────────────┐
       │ L293D Motor   │
       │    Driver     │
       └───────┬───────┘
               ↓
          DC Motors
               ↓
          Robot Movement
