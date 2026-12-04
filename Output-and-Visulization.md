# OUTPUT

## .BT MAP FILES
### Make a .bt:
1. make save-octomap OUT=~/maps/warehouse
### To look at a .bt:
1. make view-octomap OUT=~/maps/warehouse (or OUT= the .bt file itself) ([tools/view_octomap.sh](https://github.com/ArnavSingh121/Proj_1/blob/main/tools/view_octomap.sh) or ./tools/view_octomap.sh file.bt) 
- opens in RViz: the occupied cells colored by height (purple at the floor to red at the top), a 1 m grid and the start pose. Tick Free cells to see the free space too. Closing RViz stops it. 
For the full map in color, with the camera images and the drone's path, open the database instead: rtabmap-databaseViewer ~/.ros/rtabmap.db, then Edit → View 3D map. The export ray-traces free space (Grid/RayTracing): without it, only the floor would be free and everything else unknown.

When visual odometry loses track, RTAB-Map starts a new map in the same database; the export covers only the last one. For a complete map, fly slowly and turn gently, or map with ODOMETRY=sim.

The .pgm + .yaml pair is the standard ROS map_server format, so nav2's map server can load it too. coverage ([tools/coverage_monitor.py](https://github.com/ArnavSingh121/Proj_1/blob/main/tools/coverage_monitor.py)) is for flying a complete map: on each map update it redraws a top-down picture of the warehouse in 1 m blocks, shaded by how much of each block's floor RTAB-Map's 2D map has seen (blank: not yet), with the drone as @@ and the share of the floor seen. Fly to the blank blocks. Inside crates and shelves stays unknown, so it never reaches 100%. It turns red if RTAB-Map starts a new map (odometry lost track): fly over mapped ground so RTAB-Map recognizes it and links the maps back up, as make save-octomap exports only what is linked to the newest map. On a long flight, run make rtabmap VIZ=false: the viewer alone can fill 16 GB of memory. It knows the warehouse's walls, so it fits the sim's default_warehouse only. map-monitor adds a row per map update, which shows the map growing during a flight and lets runs be compared. On the Jetson or with zed-usb, run the same scripts with python3 tools/<script>.py (drop use_sim_time).

## 1. Live over ROS 2, while the drone is flying

RTAB-Map publishes these topics:

|What  |  Topic / source  |  Notes|
|------|------|------|
|2D occupancy grid|    /rtabmap/map (nav_msgs/OccupancyGrid)    5 cm cells, frame map. | Each cell is -1 (unknown), 0 (free) or 100 (occupied)
|3D maps|    /rtabmap/cloud_map (point cloud), /rtabmap/octomap_full (OctoMap)    |for 3D planning or perception
|Drone pose|    TF map → odom → base_link (sim) or → zed_camera_link (drone), plus /rtabmap/localization_pose
|Trajectory|    /rtabmap/mapPath

To subscribe, other groups need to be on the same network with the same ROS_DOMAIN_ID. In the simulation they also need use_sim_time:=true.

## 2. As files (tools/, added in PR #22)
1. make save-map OUT=~/maps/warehouse waits up to 10 s for one /rtabmap/map message.
2. It then writes warehouse.pgm and warehouse.yaml in the standard ROS map format.
* PGM (an image): black (0) = occupied, white (254) = free, gray (205) = unknown. The top row of the image is the top edge of the map.
* YAML: cell size (resolution), the position of the image’s bottom-left corner (origin: [x, y, yaw]), and how pixel shades map to free/occupied (occupied_thresh: 0.65, free_thresh: 0.196).

Share both files together: the YAML refers to the PGM by file name.

### How to use it?: 
Another group can load it with nav2’s map_server, or publish it with our make load-map MAP=... (on /map, frame map, latched so late subscribers still get it). Any language can read the PGM as an ordinary image.
The full 3D map stays in RTAB-Map’s database, ~/.ros/rtabmap.db. 
RTAB-Map’s own rtabmap-export (point cloud or mesh as .ply) and rtabmap-databaseViewer are installed, but our Makefile doesn’t wrap them. make rtabmap NEW_MAP=false continues mapping from that database.