**Decision 1:** Gazebo Harmonic + the ros-humble-ros-gzharmonic bridge, NOT the default ros-humble-ros-gz-bridge.  

      Why: the default one is built for Gazebo Fortress; topics appear but no data flows.  

      Source: README, PR #15.  

**Decision 2:**  PX4 pinned to commit 2c47a16 (v1.18.0-beta1-603), the version the team validated.  

    **Source: Makefile (PX4_REF). See known issue K1.**  

**Decision 3:**  Custom drone model with an OdometryPublisher plugin.  

      Why: stock PX4 has no odometry publisher on this drone, so /uav/odom was empty. Its output is
      ground truth, kept for evaluating accuracy (issue #11), not as a SLAM input.  
  
      **Source: PR #15, README.** 

**Decision 4:**  All sensor topics renamed to /uav/* by the bridge. Source: sim/bridge.sh, PR #15.
    (The reason isn't written down anywhere; ask William.)  

**Decision 5:**  SLAM = RTAB-Map in RGB-D mode (one color + depth camera), with its own visual odometry.  
  
    Reference project Arnav shared: https://github.com/monemati/RTABMap-ROS2-PX4 (same single
    RGB-D camera setup).

**Decision 6:**  RGB camera field of view changed 1.204 -> 1.274 rad to match the depth camera (10/19).  

    Why: RTAB-Map's RGB-D mode needs color and depth pixels to line up; before, the color camera
    was narrower (fx 465.7 vs 432.5) and the map would be distorted. 
    **Source: sim/models/OakD-Lite/model.sdf.** 

**Decision 7:**  Test world. The scripts expect the professor-supplied "default_warehouse" world (warehouse with
    people and barrels, Scrum #2). It is NOT in the repo; teammates installed it by hand. Stand-in
    for now: the warehouse world from Arnav's reference repo (no license, so local use only; it
    needed PX4's compass plugin added). The WORLD= option picks the world.  

**Decision 8:**  QGroundControl 5.0.8 instead of "latest".  

    Why: the latest build needs Ubuntu 24.04; we standardize on 22.04 (the course handout warns
    about this too). Now pinned in the Makefile.  

**Decision 9:**  Real drone = Jetson with JetPack 6 + Stereolabs ZED camera. JetPack 6 because ROS 2 Humble
    is only built for Ubuntu 22.04. ZED SDK 5.5 + ZED ROS 2 wrapper v5.5.0 on JetPack 6.1/6.2;
    SDK 5.2 + wrapper v5.2.2 on JetPack 6.0 (newest SDK Stereolabs publishes for it).  

**Decision 10:** Only the ZED parts we use: RGB, depth, IMU, positional tracking. The SDK's AI module stays
    installed because in SDK 5 every depth mode is AI-based (NEURAL_LIGHT is the Jetson-sized one);
    object detection, body tracking, spatial mapping and streaming are switched off.  

**Decision 11:** On the drone, odometry comes from the ZED (camera + IMU), which is lighter on the Jetson; in the
    sim, RTAB-Map computes its own. Either can be chosen with use_zed_odometry.  

**Decision 12:** Anything within 0.3 m of the camera is ignored (sim and drone), so the drone's own propellers
    and legs can't end up in the map or confuse tracking. In the sim nothing of the drone is in
    the camera's view (measured), so this matters for the real ZED mount.