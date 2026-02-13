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
![Speed Profile](results/forward_speed.png)

Steering command:
![Steering](results/steer_output.png)

Path Following:
![Path](results/trajectory.png)

## Simulation Demo
![Demo](results/demo.gif)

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