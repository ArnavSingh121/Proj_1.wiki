Below are common errors our team encountered while implementing our project and are working on remediating.
Known Issues (Shortened to K for brevity):

**K1:**

    (Paul's review, Scrum #3) The Makefile pins PX4 only for a fresh clone. An existing
    ~/PX4-Autopilot is left on whatever version it is on, so team members can end up on different
    PX4 versions.  


**K2**  

    (Paul's review) The README has repeated text and an install command that doesn't match what
    the Makefile does.  


**K3:**  

    The Makefile downloaded the "latest" QGroundControl, which does not start on Ubuntu 22.04
    (error: GLIBC_2.38 not found). FIXED in 0.3: pinned to v5.0.8. Still open: `make check`
    reports QGroundControl "ok" whenever the file exists, even if it can't run.

**K4:**
    
    A Gazebo world that lists its own <plugin> entries skips PX4's default plugins. It must include
    the magnetometer plugin, or PX4 refuses to arm ("Found 0 compass").

**K5:**  
    
   "Waiting for Gazebo world..." forever means the world file is missing, or its internal name
    doesn't match its file name (why "warehouse" alone hangs; see launch_sim.sh).  

**K6:**    
    
    If the laptop's network changes (e.g. Wi-Fi reconnects) while the sim is running, new terminals
    stop seeing the ROS 2 topics. Restart the stack.

**K7:**  
    
    In RTAB-Map's viewer, the cyan "skeleton" around the drone is RTAB-Map's pose graph (one dot
    per saved camera position), not sensor points hitting the drone. It looks dense when the
    drone hovers or turns in place.

**K8:**     
    
    The Jetson setup is written and checked against Stereolabs' sources but has not been run on
    a real Jetson yet.
