AC Line Break Detection System ⚡

A real-time monitoring system designed to detect faults or breakages in low-voltage AC power lines and notify users instantly. The project uses a NodeMCU microcontroller and software logic to continuously monitor the electrical line and detect abnormalities such as line breaks or voltage failure.

Overview

Power line faults in low-voltage distribution networks often go unnoticed for long periods, leading to:

power outages

delayed maintenance

safety hazards

This project proposes a real-time fault detection system that identifies line break conditions and reports them immediately through a monitoring interface.

The system continuously observes the state of the power line and triggers alerts when a fault condition is detected.

Features

⚡ Real-time monitoring of AC line status

⚡ Automatic detection of line break or voltage loss

⚡ Fast fault identification (within seconds)

⚡ Microcontroller-based monitoring using NodeMCU

⚡ Web interface for monitoring system status

⚡ Low-cost and scalable design

System Architecture

The system consists of three main components:

AC Line Monitoring Circuit
Detects the presence or absence of voltage in the power line.

NodeMCU Microcontroller
Processes the input signal and determines if a fault condition exists.

Monitoring Dashboard
Displays the status of the power line and alerts users when faults occur.

Flow of operation:

AC Line → Detection Circuit → NodeMCU → Processing Logic → Web Dashboard / Alert
Technologies Used
Hardware

NodeMCU (ESP8266)

Voltage detection circuit

AC power line monitoring components

Software

C++ (microcontroller programming)

HTML

CSS

JavaScript

Working Principle

The monitoring circuit detects the presence of voltage in the AC line.

If the line breaks or voltage drops unexpectedly:

The sensor signal changes.

NodeMCU reads the change.

The system identifies it as a fault condition.

The dashboard updates the line status and generates an alert.

Applications

Power distribution monitoring

Electrical infrastructure maintenance

Smart grid systems

Rural power line monitoring

Fault detection in electrical networks

Future Improvements

Possible enhancements for the system:

Mobile notification system

IoT cloud monitoring

Fault location detection

Historical data analysis

Integration with smart grid infrastructure

Author

Anuj Kumar Mishra
B.Tech Computer Science & Engineering
GL Bajaj Institute of Technology & Management
