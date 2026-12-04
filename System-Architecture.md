## Diagram of Current Schema for Project:  
<img width="1017" height="341" alt="image" src="https://github.com/user-attachments/assets/cd645d41-8dbe-4fb6-a134-788618955803" />

Detailed UML diagrams (use cases, components, deployment, classes, sequences, states): [UML Diagrams](https://github.com/ArnavSingh121/Proj_1/wiki/UML-Diagrams)


## Correlation between Agile Overview and Components:
|Topic | Components / Purpose |
|------|------------|
|Sensor Input|Gazebo sensors, bridge, /uav/topics|
|Sensor Preprocessing|check and clean sensor data|
|SLAM Backend|RTAB-Map visual odometry, mapping|
|Map Management|RTAB-Map database ~/.ros/rtabmap.db|
|Output & Visualization| /rtabmap/* topics, rtabmap_viz|

With QGroundControl, a user interface can be used to monitor the drone and change necessary parameters. In order to connect to the flight software, it utilizes MAVLink. PX4 SITL (Software-In-The-Loop) is the autopilot simulation that runs on our computer. It simulates the drone's flight dynamics and communicates with the ground station and ROS 2 with MAVLink. MAVROS serves as a bridge to translate MAVLink messages into ROS 2 messages. This enables the ROS 2 ecosystem to send commands and receive telemetry from the PX4 flight stack. Gazebo Harmonic hosts the simulated world and drone model, allowing for the exchange of motor commands and sensor readings with the PX4 flight software. ros_gz_bridge serves at the middleware bridge as it translates simulation data from the Gazebo format into readable standard ROS 2 input topics. RTAB-Map takes the sensor data via the ROS 2 topics and performs two functions: ``rgbd_odometry`` and ``rtabmap``. ``rgbd_odometry`` computes the drone's estimated position based on visual and depth data. ``rtabmap`` builds and maintains a map of the environment. Finally, ``rtabmap_viz`` publishes the processed output data to ROS 2 output topics and opens a live visual window to view the real-time mapping.

## INPUT topics (from sim/bridge.sh; also in the README):  
/uav/rgb/image           sensor_msgs/Image        color image, 640x480  
/uav/rgb/camera_info     sensor_msgs/CameraInfo   color intrinsics  
/uav/depth/image         sensor_msgs/Image        depth image, 640x480, meters (32-bit float)  
/uav/depth/camera_info   sensor_msgs/CameraInfo   depth intrinsics (fx = fy = 432.5, cx 320, cy 240)  
/uav/points              sensor_msgs/PointCloud2  3D points from the depth camera  
/uav/imu                 sensor_msgs/Imu          IMU
/uav/odom                nav_msgs/Odometry        GROUND TRUTH pose. For measuring accuracy only;
                                                    the SLAM does NOT use it.
/clock                   rosgraph_msgs/Clock      simulation time

## OUTPUT topics (from RTAB-Map; checked on the running system 10/20): 
/rtabmap/odom              nav_msgs/Odometry      estimated pose from visual odometry  
/rtabmap/localization_pose geometry_msgs/PoseWithCovarianceStamped  pose in the map  
/rtabmap/mapPath           nav_msgs/Path          trajectory flown  
/rtabmap/map               nav_msgs/OccupancyGrid 2D occupancy map, 5 cm cells  
/rtabmap/cloud_map         sensor_msgs/PointCloud2 3D point-cloud map  
/rtabmap/octomap_full      octomap_msgs/Octomap   3D occupancy (OctoMap)  
/rtabmap/mapData, /rtabmap/info   rtabmap_msgs   RTAB-Map internals (graph, statistics)


**Coordinate frames (TF):** 
map -> odom -> base_link -> camera_optical_frame