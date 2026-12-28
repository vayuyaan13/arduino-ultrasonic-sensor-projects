---
title: "Smart Dustbin Using Arduino and HC-SR04"
description: "Make an automatic smart dustbin with Arduino, an HC-SR04 ultrasonic sensor and a servo motor. Understand the detection and lid-control sequence."
excerpt: "Build a touch-free smart dustbin that detects a hand near the lid and opens it with a servo motor controlled by Arduino."
featured_image: "../images/smart-dustbin-featured.svg"
image_alt: "Arduino smart dustbin with ultrasonic hand detection and an automatically opening lid"
---

![Arduino smart dustbin with ultrasonic sensor and servo-operated lid](../images/smart-dustbin-featured.svg)


# Smart Dustbin Using Arduino and HC-SR04

A smart dustbin can use an HC-SR04 to detect a hand near the lid and a servo motor to open the lid automatically.

## Components

- Arduino Uno
- HC-SR04 ultrasonic sensor
- Servo motor
- Breadboard
- Jumper wires
- Suitable power source



![Smart dustbin mechanism showing ultrasonic hand detection and servo lid movement](../images/smart-dustbin-mechanism.svg)

## Basic workflow

1. Measure the distance in front of the lid.
2. Check whether a hand or object is within the chosen threshold.
3. Move the servo to the open position.
4. Wait for a short period.
5. Return the servo to the closed position.

For more project ideas, see the [Vayuyaan ultrasonic sensor projects guide](https://vayuyaan.com/blog/top-10-ultrasonic-sensor-projects-for-engineering-students/).
