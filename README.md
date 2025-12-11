ANAV — Autonomous Navigation for an Aerial Vehicle (Python)

ANAV is a **Python-based, GPS-independent autonomous navigation system** designed for UAVs operating in unstructured terrain.  
This project simulates a full navigation pipeline:

- Environment & obstacle modeling  
- LiDAR sensing  
- Dead-reckoning + scan-based corrections (lightweight SLAM-like)  
- A\* global path planning  
- PID-based waypoint tracking  
- Mission manager & automation  
- Visual trajectory comparison  

we designed and implemented a complete GPS-independent autonomous navigation system for a UAV using Python, including:

Building a custom simulation environment with obstacles and terrain.

Implementing LiDAR-based sensing, dead-reckoning, and scan-based localization corrections (SLAM-like).

Developing an A*-based global path planner that computes collision-free routes in unstructured terrain.

Implementing a PID controller to make the UAV follow waypoints smoothly.

Creating a mission manager that automates the full loop: sense → localize → plan → control → navigate.

Adding visualization tools, logging, and CLI commands for experiments and testing.

Packaging the entire system into a clean, modular, production-style GitHub repository with documentation and scripts.



