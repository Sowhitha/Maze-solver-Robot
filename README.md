# Maze-solver-Robot

This project involves designing and developing an autonomous maze-solving robot that intelligently navigates a maze by detecting paths and making decisions at intersections. The robot is built around an Arduino Nano microcontroller, which acts as the brain of the system.

It uses a 5-sensor IR array to detect black lines on a white surface, interpreting the maze layout in real-time. The robot follows the left-hand (or right-hand) rule algorithm to explore and solve the maze efficiently. The onboard logic allows the robot to differentiate between straight paths, left/right turns, and dead ends.

**Key Components:**
Arduino Nano – Core controller for processing sensor inputs and controlling motion
IR Sensor Array – For detecting the path and navigating turns
L298N Motor Driver Module – To control two DC motors for differential steering
DC Motors with Wheels – For robot mobility
Li-ion Battery Pack – Power supply for portability
Chassis – Lightweight and compact for maze compatibility
