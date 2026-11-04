**Gazebo:** Gazebo represents a simulated world that tracks gravity, wind, weight, and ground
variables that help create the environment  

**Loop Closure:**  

**MAVROS:** provides an interface between ROS and systems that communicate using
MAVLink.  

**MAVLink:** A language that links the drone to the ground control (our pc). It is a simple protocol
designed to work on an existing wireless connection.  

**OctoMap:**  A 3D map made of cubes (voxels); compact and knows free, occupied, and unknown space 

**PX4:** PX4 is an open-source flight-control platform used with multicopters, fixed-wing aircraft,
VTOL aircraft, rovers, and other autonomous vehicles.  

**SLAM:**  Simultaneous Localization and Mapping. It estimates the UAV's pose and builds a map of an unknown environment at the same time.

**Software-in-the-Loop (SITL):** In this context it's a testing method that allows for compiled control code to run on a drone. In other words it allows for the drone to fly by code instead of flying by controller. In our case it allows
for the PX4 flight control software to run directly on our computer

**QGroundControl (QGC):** Plays the role of a ground control station, communicating with our drone via the
MAVLink protocol. It allows us to see the drone, its location buffers, the GPS, and it can plan
missions.

**Real-Time Appearance-Based Mapping (RTAB-Map):**  A RGB-D, Stereo and Lidar Graph-Based SLAM approach based on an incremental appearance-based loop closure detector. The loop closure detector uses a bag-of-words approach to determinate how likely a new image comes from a previous location or a new location. When a loop closure hypothesis is accepted, a new constraint is added to the map’s graph, then a graph optimizer minimizes the errors in the map.

