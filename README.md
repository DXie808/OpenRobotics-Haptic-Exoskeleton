# OpenRobotics-Haptic-Exoskeleton
Documentation of my technical contributions to UBC Open Robotics' 2026-27 Haptic Exoskeleton and Teleoperated Robot Arm project.


As of December, 2026, the team has just finished the research phase and entering the prototyping phase.

## System Architecture:
High Level System Diagram
![High Level System Diagram](https://github.com/DXie808/OpenRobotics-Haptic-Exoskeleton/blob/main/Project%20Overview/High%20Level%20System%20Diagram.png)
*Please note that this diagram was created collaboratively by the project team and is included for contextual reference.*

## My Technical Contributions:
### BLDC Motor Control Architecture and Hardware Evaluation
[**FOC, Gate Drivers, PWM, Motors, BLDC Board (PDF)**](Documentation/FOC%2C%20Gate%20Drivers%2C%20PWM%2C%20Motors%2C%20BLDC%20Board.pdf)

* Researched the architecture of Field-Oriented Control for a Brushless DC Motor
* Researched the purpose of gate drivers, MOSFET Half-Bridges, and PWM Generation
* Evaluated the pros and cons of 3-PWM vs 6-PWM architecture
* Assessed candidate BLDC Motors against project requirements, including torque, current, dimensions, mass, encoder availability, and costs

### Current Sensing and ADC Architecture
* Researched low-side, high-side, and inline current sensing for BLDC motor control
  * Investigated the hardware integration of said current sensing methods
* Compared 16-bit external ADC options based on resolution, sampling rate, simultaneous sampling currencies, communication interfaces, and costs
