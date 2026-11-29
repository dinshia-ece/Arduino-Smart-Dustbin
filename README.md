# Arduino Smart Dustbin

## Project Overview
The Arduino Smart Dustbin is an automated waste disposal system that detects metal objects using an inductive proximity sensor. When metal is detected, the dustbin lid opens automatically using a servo motor.

## Components Used
- Arduino UNO
- Inductive Proximity Sensor (PRD18PU)
- SG90 Servo Motor
- 16x2 LCD with I2C module
- Connecting wires
- Power supply

## Mechanical Design and Fabrication
A 3D-printed box was designed and fabricated to form the main structure of the smart dustbin. It provides a compact enclosure for the system and supports the mounting of electronic components and the lid mechanism.

The 3D-printed structure helps integrate the electronic and mechanical parts into a single unit, making the prototype neat and suitable for demonstration.

## Working Principle
1. Initially, the LCD displays "NOTHING FOUND".
2. When the inductive proximity sensor detects a metal object, the Arduino receives the sensor signal.
3. The LCD displays "METAL DETECTED" and "PLEASE DISPOSE".
4. The servo motor opens the dustbin lid.
5. After the specified delay, the lid closes automatically.
6. The LCD returns to its initial display.

## Software Used
- Arduino IDE
- Embedded C/C++

## Project Files
- Smart_Dustbin.ino – Arduino source code.

## Applications
- Smart waste management
- Automated waste collection
- Waste segregation systems
