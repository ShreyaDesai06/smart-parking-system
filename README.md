# Automatic Car Parking System using Arduino

An academic smart parking project designed to automate vehicle entry and exit and monitor parking availability using infrared sensors and a microcontroller.

## Objectives
- Detect vehicles using IR sensors.
- Control a parking barrier using a servo motor.
- Display parking availability locally and explore mobile monitoring through Wi-Fi.

## Components
| Component | Purpose |
|---|---|
| Arduino Uno | Sensor processing and gate control |
| IR sensors | Vehicle detection |
| Servo motor | Barrier operation |
| LCD | Local status display |
| ESP8266 | Proposed Wi-Fi connectivity |
| Breadboard, wires and power supply | Circuit integration |

## Circuit diagram

![Original project circuit diagram](circuit-diagram.jpg)

The diagram is extracted from page 3 of the original project report. It shows the Arduino, two IR sensors, servo and LCD; the Wi-Fi module is described separately in the report.

## Working principle
1. IR sensors detect vehicles at the parking system.
2. The microcontroller processes sensor signals and checks availability.
3. The servo operates the gate according to the parking logic.
4. The LCD provides local status information.
5. The documented IoT design proposes transmitting availability through Wi-Fi to a mobile-accessible interface.

## Project scope and limitations
The available report describes the design and expected outcomes. Original firmware, measured performance data and evidence of a specific deployed cloud platform are not included in the available materials. Firebase and Blynk are mentioned as possible platforms, not verified deployments. This repository documents the academic design rather than a ready-to-deploy parking controller.

## Future enhancements
- Automated payments and number plate recognition.
- Mobile availability notifications.
- Expansion to larger parking facilities.
- Solar-powered operation and predictive parking analytics.

## Team and academic context
- Rakshita
- Shreya
- Shrinidhi A J
- Vinutha M

Guides: Prof. Sushma S R and Prof. Savyasachi G K.

Department of Electrical and Electronics Engineering, Vidyavardhaka College of Engineering, Mysuru. Microcontrollers Open Ended Experiment (BEEMC403), 2024–25 (Even semester).
