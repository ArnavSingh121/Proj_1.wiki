**Below is a diagram depicting the current schema of our project:**  
QGroundControl <--MAVLink (UDP)--> PX4 SITL <--MAVLink (UDP)--> MAVROS <--> ROS 2  
(ground station)                  (flight software)             (ROS 2 <-> PX4 commands)  
                                         |  
                                         | motor commands / sensor readings   
                                         v  
                                  Gazebo Harmonic  (world + drone + camera/IMU/lidar)  
                                         |  
                                         | ros_gz_bridge  (sim/bridge.sh)  
                                         v  
                              ROS 2 input topics  /uav/*  
                                         |  
                                         v  
                RTAB-Map: rgbd_odometry (pose)  ->  rtabmap (map)   (sim/rtabmap.launch.py)  
                                         |  
                                         v  
                      ROS 2 output topics  /rtabmap/*   -> rtabmap_viz window (live view)



**How this matches the components in the Agile overview:**  
Sensor Input            = Gazebo sensors + bridge + /uav/* topics  
Sensor Preprocessing    = check and clean sensor data                          
SLAM Backend            = RTAB-Map visual odometry + mapping                   
Map Management          = RTAB-Map database ~/.ros/rtabmap.db                 
Output & Visualization  = /rtabmap/* topics + rtabmap_viz



**INPUT topics (from sim/bridge.sh; also in the README):**  
/uav/rgb/image           sensor_msgs/Image        color image, 640x480  
/uav/rgb/camera_info     sensor_msgs/CameraInfo   color intrinsics  
/uav/depth/image         sensor_msgs/Image        depth image, 640x480, meters (32-bit float)  
/uav/depth/camera_info   sensor_msgs/CameraInfo   depth intrinsics (fx = fy = 432.5, cx 320, cy 240)  
/uav/points              sensor_msgs/PointCloud2  3D points from the depth camera  
/uav/imu                 sensor_msgs/Imu          IMU
/uav/odom                nav_msgs/Odometry        GROUND TRUTH pose. For measuring accuracy only;
                                                    the SLAM does NOT use it.
/clock                   rosgraph_msgs/Clock      simulation time

**OUTPUT topics (from RTAB-Map; checked on the running system 10/20):**  
/rtabmap/odom              nav_msgs/Odometry      estimated pose from visual odometry  
/rtabmap/localization_pose geometry_msgs/PoseWithCovarianceStamped  pose in the map  
/rtabmap/mapPath           nav_msgs/Path          trajectory flown  
/rtabmap/map               nav_msgs/OccupancyGrid 2D occupancy map, 5 cm cells  
/rtabmap/cloud_map         sensor_msgs/PointCloud2 3D point-cloud map  
/rtabmap/octomap_full      octomap_msgs/Octomap   3D occupancy (OctoMap)  
/rtabmap/mapData, /rtabmap/info   rtabmap_msgs   RTAB-Map internals (graph, statistics)


**Coordinate frames (TF):** 
map -> odom -> base_link -> camera_optical_frame