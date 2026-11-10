Other groups can get the map in two ways.

Live over ROS 2, while the drone is flying

RTAB-Map publishes these topics. This is the interface issue #18 is about:

What    Topic / source    Notes
2D occupancy grid    /rtabmap/map (nav_msgs/OccupancyGrid)    5 cm cells, frame map. Each cell is -1 (unknown), 0 (free) or 100 (occupied)
3D maps    /rtabmap/cloud_map (point cloud), /rtabmap/octomap_full (OctoMap)    for 3D planning or perception
Drone pose    TF map → odom → base_link (sim) or → zed_camera_link (drone), plus /rtabmap/localization_pose
Trajectory    /rtabmap/mapPath

To subscribe, other groups need to be on the same network with the same ROS_DOMAIN_ID. In the simulation they also need use_sim_time:=true.

As files (tools/, added in PR #22)
make save-map OUT=~/maps/warehouse waits up to 10 s for one /rtabmap/map message. It then writes warehouse.pgm and warehouse.yaml in the standard ROS map format.
PGM (an image): black (0) = occupied, white (254) = free, gray (205) = unknown. The top row of the image is the top edge of the map.
YAML: cell size (resolution), the position of the image’s bottom-left corner (origin: [x, y, yaw]), and how pixel shades map to free/occupied (occupied_thresh: 0.65, free_thresh: 0.196).
Share both files together: the YAML refers to the PGM by file name.
Using it: another group can load it with nav2’s map_server, or publish it with our make load-map MAP=... (on /map, frame map, latched so late subscribers still get it). Any language can read the PGM as an ordinary image.
The full 3D map stays in RTAB-Map’s database, ~/.ros/rtabmap.db. RTAB-Map’s own rtabmap-export (point cloud or mesh as .ply) and rtabmap-databaseViewer are installed, but our Makefile doesn’t wrap them. make rtabmap NEW_MAP=false continues mapping from that database.