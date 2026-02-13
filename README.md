# Autonomous Vehicle Waypoint Tracking in CARLA 

## Overview
This project implements longitudinal and lateral controllers for waypoint tracking in the CARLA simulator. 



The vehicle follows a predefined trajectory using:
- PI speed controller
- Stanley lateral controller

## Control Architecture

### Longitudinal Control
- PI controller
- Anti-windup
- Feedforward throttle bias

### Lateral Control
- Stanley method
- Lookahead waypoint selection
- Steering rate limiting

## Results

Speed tracking:
![Speed Profile](controller_output/forward_speed.png)

Steering command:
![Steering](controller_output/steer_output.png)

Path Following:
![Path](controller_output/trajectory.png)

## Simulation Demo
![Demo](controller_output/demo.gif)

## Future Work
- Model Predictive Control (MPC)
- Curvature-based speed planning
- Dynamic bicycle model
- State estimation integration

## Technologies
- Python
- NumPy
- CARLA simulator
- Control systems design