# Welcome to the UAV Mapping and Localization System wiki!

## Project Goal
The main goal with this project is to develop a robust software component enabling a simulated UAV to estimate its real-time pose and incrementally construct an environmental map. To evaluate the performance of our system, we expect it to perform the following core capabilities: simulated sensor data ingestion (odometry + range/depth), real-time localization and incremental occupancy mapping, fault-tolerant handling of invalid or missing sensor data, and persistence (save/reload map functionality).

One of the key concepts our group studied in order to properly create the program was SLAM (Simultaneous Localization And Mapping). With SLAM, the robot's objective is to map an undiscovered environment and be able to position itself based on the map that was instantaneously built with the information gained via sensors. For this project, our sensors are: ???

A inertial measurement unit (IMU) is used to measure the linear and rotational acceleration of the robots.

## Table of Contents