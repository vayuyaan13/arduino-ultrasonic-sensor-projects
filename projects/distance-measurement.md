---
title: "HC-SR04 Distance Measurement with Arduino"
description: "Learn how to connect an HC-SR04 ultrasonic sensor to Arduino Uno, wire the TRIG and ECHO pins, and calculate distance in centimetres."
excerpt: "Build an Arduino distance meter with the HC-SR04 ultrasonic sensor. Follow the wiring, understand the echo-time calculation, and test object distance."
featured_image: "../images/distance-measurement-featured.svg"
image_alt: "Arduino Uno connected to an HC-SR04 ultrasonic sensor for distance measurement"
---

![Arduino Uno and HC-SR04 ultrasonic distance measurement](../images/distance-measurement-featured.svg)


# HC-SR04 Distance Measurement with Arduino

Measure the distance between an HC-SR04 ultrasonic sensor and an object with an Arduino Uno.

## Components

- Arduino Uno
- HC-SR04 ultrasonic sensor
- Breadboard
- Jumper wires



![HC-SR04 to Arduino Uno wiring: VCC to 5V, GND to GND, TRIG to D9 and ECHO to D10](../images/distance-measurement-wiring.svg)

## Wiring

| HC-SR04 | Arduino Uno |
|---|---|
| VCC | 5V |
| GND | GND |
| TRIG | D9 |
| ECHO | D10 |

## How it works

The Arduino sends a short trigger pulse. The HC-SR04 emits an ultrasonic burst and raises its ECHO output for the travel time of the reflected signal.

The code converts that time into centimeters using the approximate speed of sound in air.

See [the example sketch](../code/hc-sr04-distance.ino).
