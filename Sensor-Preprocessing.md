Preprocessing is handled differently on the real drone and SIM the following sections will go into detail about how preprocessing works for both. 

# Jetson: ZED Camera Preprocessing
The real drones sensor preprocessing is distributed across the ZED camera driver configuration and the RTAB-MAP launch settings rather tahn implemented in a dedicated preproccessing node.

The ZED driver configuration in [jetson/zed_params.yaml](https://github.com/ArnavSingh121/Proj_1/blob/main/jetson/zed_params.yaml) controls image capture and publication rates, image downscaling, depth generation, sensor outputs, and camera based odometery. It is configured to provide the inputs intended for RTAB-Map while disabling unsued outputs and processing modules.

### Image capture and publication
The camera is configured to capture at **30 fps** and publish images at **15 fps**. This separates the camera’s acquisition rate from the image rate supplied to downstream processing.

Published images use a custom resolution with a downscale factor of **2.0**, reducing both image width and height by half relative to the selected capture resolution.  

| **Parameter** | **Value** | **Purpose** |
| --- | --- | --- |
| **``general.grab_frame_rate``** | **``30``**| Sets the camera capture rate. |
| **``general.pub_frame_rate``** | **``15.0``** | Sets the image publication rate. |
| **``general.pub_resolution``** |**``'CUSTOM'``** | Enables custom publication scaling. |
| **``general.pub_downscale_factor``** | **``2.0``** | Halves the published image width and height.|


The resulting image dimensions therefore depend on the camera model and capture resolution; this file does not explicitly select a capture resolution.


### Image outputs
Our configuration enables the rectified RGB image output and disables additional image variants that are not needed by the intended pipeline.


| **Parameter** | **Value** |
| --- | --- | 
| **``video.publish_rgb``** | **``true``**| 
| **``video.publish_left_right``** | **``false``** | 
| **``video.publish_raw``** |**``false``** | 
| **``video.publish_gray``** | **``false``** |
| **``video.publish_stereo``** | **``false``** |

This  keeps the image outputs focused on the RGB stream  used with depth data rather than publishing raw, grayscale, separate left/right, and setero image variants.
 
### Depth processing
Depth generation uses **``NEURAL_LIGHT``**. The driver is also configured with a minimum dept of 0.3m, excluding nearer depth measurements from the usuable depth output. This is to ensure that the drone itself wasn't being included as part of the environment.

```
yaml  

depth:  

    **depth_mode**: 'NEURAL_LIGHT'  
    **min_depth**: 0.3  
    **publish_depth_map**: true  
    **publish_point_cloud**: false  
    **publish_depth_confidence**: false  
    **publish_disparity**: false  
```

It is a distance cutoff, not an object-specific mask: drone components beyond the cutoff may still appear, and nearby external objects are also excluded.  


The driver publishes a depth map but does not publish a point cloud, depth-confidence image, or disparity image. The intended pipeline supplies RGB and registered depth to RTAB-Map, which handles point-cloud generation instead of using a driver-published cloud.

### IMU and odometry
Our configuration enables IMU output and ZED positional tracking with IMU fusion:
```
yaml
sensors:
    publish_imu: true
    publish_imu_raw: false

pos_tracking:
    pos_tracking_enabled: true
    imu_fusion: true
```
This makes the ZED’s visual-inertial odometry available for the pipeline. Whether RTAB-Map uses that odometry or its own odometry is controlled separately by the launch configuration through **``use_zed_odometry``**.

Raw IMU, magnetometer, barometer, and temperature outputs are disabled:
| **Sensor output** | **Enabled** |
| --- | --- |
| **``IMU``** | **``Yes``**| 
| **``RAW IMU``** | **``No``** | 
| **``Magnetometer``** |**``No``** | 
| **``Barometer``** | **``No``** |
| **``Temperature``** | **``No``** |

### Disabled processing modules
The following ZED modules are explicitiy disabled:

| **Module** | *Configuration** |
| --- | --- |
| **``Mapping``** | **``mapping.mapping_enabled: false``**| 
| **``Object Detection``** | **``object_detection.od_enabled: false``** | 
| **``Body tracking``** |**``body_tracking.bt_enabled: false``** | 
| **``Streaming Server``** | **``stream_server.stream_enabled: false``** |

Our configuration leaves mapping to RTAB-Map and avoids enabling unrleated ZED processing features.

### Configuration scope and verification

The **YAML** uses the ROS 2 wildcard parameter scope.
```
yaml
/**:
    ros__parameters:
```
We target the ZED ROS 2 wrapper version **5.5.0**. Unknown parameter keys are silently ignored. Consequently, the values in this file follow this  intended configuration; checking the running driver’s parameters and published topics is necessary to confirm that the overrides have taken effect.

# Jetson: RTAB-Map Input Configuration
The launch file [jetson/zed_rtabmap.launch.py](https://github.com/ArnavSingh121/Proj_1/blob/main/jetson/zed_rtabmap.launch.py) connects the ZED camera outputs to RTAB-Map. It loads the camera-driver overrides from [jetson/zed_params.yaml](https://github.com/ArnavSingh121/Proj_1/blob/main/jetson/zed_params.yaml) and configures how RTAB-Map receives and uses the resulting sensor data.

This file does not implement a separate preprocessing node. Instead, it configures downstream depth filtering, input synchronization, message-delivery settings, and odometry selection.

### Sensor inputs
The launch file uses **``/zed/zed_node/``** as the ZED topic prefix and passes the following inputs to RTAB-Map:
| **Input** | **Topic** | 
| --- | --- | 
| Rectified RGB image | **``/zed/zed_node/rgb/color/rect/image``**| 
| Registered depth image| **``/zed/zed_node/depth/depth_registered``** |
| RGB camera calibration |**``/zed/zed_node/rgb/color/rect/camera_info``** | 
| IMU measurements | **``/zed/zed_node/imu/data``** |
| ZED odometry, when selected | **``/zed/zed_node/odom``** |

The depth image as registered to the rectified RGB image by the ZED SDK. RTAB-Map is therefore configured to consume that RGB–depth pair and the corresponding RGB camera information.

The processing frame is set to **``zed_camera_link``**, and **``use_sim_time``** is set to **``false``** for operation on the real drone.

### Minimum-depth filtering
The launch file defines a shared **0.3 m** cutoff:
```
python
ODOM_SELF_FILTER = '--Vis/MinDepth 0.3'
SELF_FILTER = '--Grid/RangeMin 0.3 ' + ODOM_SELF_FILTER
```

These arguments configure two downstream filtering settings:

| **Parameter** | **Value** | **Intended role** |
| --- | --- | --- |
| **``Grid/RangeMin``** | **``0.3``** m| Sets the minimum range for occupancy-grid observations. |
| **``Vis/MinDepth``** | **``0.3``** m | Sets the minimum depth for visual-estimation features. |


Both settings are passed through **``rtabmap_args``**. The visual minimum-depth setting is also passed through **``odom_args``** for RTAB-Map’s own visual odometry when that mode is enabled.

These thresholds **``match depth.min_depth: 0.3``** in **``zed_params.yaml``**. The driver and RTAB-Map therefore have consistent near-field cutoffs at their respective processing stages.

The intent is to reduce observations of nearby drone components, such as propellers and landing gear. This is distance-based filtering rather than a mask of the drone’s geometry, so it does not guarantee removal of components beyond **0.3 m**.


### Synchronization and delivery settings
The launch file configures:
```
python
'approx_sync': 'false',
'qos': '1',
'wait_imu_to_init': 'true',
```
* **``approx_sync: false``** selects exact rather than approximate synchronization. The configuration assumes that the RGB and registered depth images originate from the same ZED capture and have matching timestamps.
* **``qos: 1``** selects the reliable-delivery setting used by this launch configuration.
* **``wait_imu_to_init: true``** configures initialization to wait for IMU data.

These settings control how RTAB-Map receives and initializes from sensor data but, they do not modify image resolution or pixel values.

### Odometry selection
The **``use_zed_odometry``** launch argument selects the odometry source. Its default is **``true``**.

| **Setting** | **ZED odometry mode** | **RTAB-Map visual odometry mode** |
| --- | --- | --- |
| **``general.grab_frame_rate``** | **``true``**| **``false``**  |
| **``general.pub_frame_rate``** | **``false``** | **``true``**  |
| **``general.pub_resolution``** |**``/zed/zed_node/odom``** | **``odom``** |
| **``general.pub_downscale_factor``** | **``false``** | **``false``** |

When use_zed_odometry is false, RTAB-Map’s visual odometry is enabled and receives the Vis/MinDepth 0.3 argument. The launch file also disables the ZED’s odometry transform publication in this mode.

In both modes, ZED map-transform publication is disabled:

```
python
'publish_map_tf': 'false',
```

The configuration assigns publication of the **``map → odom``** transform to RTAB-Map.

# Simulation: Gazebo to ROS Sensor Bridge
The script [sim/bridge.sh](https://github.com/ArnavSingh121/Proj_1/blob/main/sim/bridge.sh) makes Gazebo sensor data available to the ROS 2 pipeline. It generates a bridge configuration file and starts **``ros_gz_bridge parameter_bridge``** using that configuration.

All configured bridges run in the GZ_TO_ROS direction. Sensor topics are exposed under **``/uav/``**, while the simulation clock is exposed as **``/clock``**.

### Topic mapping

The script bridges the following streams:
| **Stream** | **Gazebo topic** | **ROS 2 topic** | **ROS 2 message type** |
| --- | --- | --- | --- |
| Depth image | **``/depth_camera``**| **``/uav/depth/image``**  | **''sensor_msgs/msg/Image''** |
| Depth point cloud | **``/depth_camera/points``** | **``/uav/points``**  | **''sensor_msgs/msg/PointCloud2''** |
| Depth camera calibration |**``/camera_info``** | **``/uav/depth/camera_info``** | **''sensor_msgs/msg/CameraInfo''** |
| RGB image | **``${CAM}/image``** | **``/uav/rgb/image``** |  **''sensor_msgs/msg/Image''** |
| RGB camera calibration | **``${CAM}/camera_info``** | **``/uav/rgb/camera_info``** |  **''sensor_msgs/msg/CameraInfo''** |
|Lidar point cloud | **``/lidar_points/points``** | **``/uav/lidar/points``** |  **''sensor_msgs/msg/PointCloud2''** |
| Ground-truth odometry | **``/ground_truth/odometry_with_covariance``** | **``/uav/odom``** |  **''nav_msgs/msg/Odometry''** |
| IMU | **``${IMU}``** | **``/uav/imu``** |  **''sensor_msgs/msg/Imu''** |
| Simulation clock | **``/world/${WORLD}/clock``** | **``/clock``** |  **''rosgraph_msgs/msg/Clock'** |

The camera and IMU paths are constructed using the selected world and the fixed model name **x500_depth_0**:

```
CAM=/world/${WORLD}/model/x500_depth_0/link/camera_link/sensor/IMX214

IMU=/world/${WORLD}/model/x500_depth_0/link/base_link/sensor/imu_sensor/imu
```

The odometry input is explicitly the model’s ground-truth odometry topic, rather than a PX4 odometry topic.

### On-demand topic conversion

Every topic entry includes

```
yaml

direction: GZ_TO_ROS
lazy: true
```

This configures on-demand bridging so that topic conversion occurs only while a ROS subscriber needs the stream. In particular, the depth point cloud at **``/uav/points``** can remain available without being continuously converted when unused.

We identified unused point-cloud conversion as a significant source of processing overhead in this setup. This bridge build requires **``lazy: true``** in each topic’s configuration entry rather than a command-line **``lazy:=true``** setting.

Lazy bridging avoides unnecessary bridge-side conversion. It does **not** make the entire sensor stream cost-free. The script does not disable Gazebo’s sensor generation.



### Environment and transport configuration
The script sources ROS 2 Humble and can optionally source an additional workspace
```
bash
source /opt/ros/humble/setup.bash
if [ -n "${ROS_OVERLAY:-}" ]; then source "$ROS_OVERLAY"; fi
```

The configurable environment variables are:
The script bridges the following streams:
| **Variable** | **Default** | **Purpose** | 
| --- | --- | --- | 
|  **``WORLD``** | **``default_warehouse``**| Selects the world name used in world-specific topic paths. It must match the running simulation. |
| **``ROS_OVERLAY``**  | Unset | Optionally sources an additional ROS workspace.  | 
| **``FASTRTPS_DEFAULT_PROFILES_FILE``**  |**``fastdds.xml`** beside the script |Selects the Fast DDS profile file while preserving an existing user setting.|
| **``GZ_IP``**  | **``127.0.0.1``**  |  Uses the loopback address for Gazebo communication unless overridden. |
| **``XDG_RUNTIME_DIR``**  | **``/tmp``** when unset or empty | Determines where the generated bridge configuration is stored.  |  


The Fast DDS profile as supports shared-memory transport for camera images. The profile’s actual settings are defined in **``sim/fastdds.xml``** , not in this script.

The default loopback setting is intended to match the Gazebo instance started by PX4 and avoid dependence on changes to the Wi-Fi interface.

### Generated configuration and startup
The bridge configuration is written to:

```
${XDG_RUNTIME_DIR:-/tmp}/proj1_bridge_${WORLD}.yaml
```

The script then starts the bridge with:
```
bash
ros2 run ros_gz_bridge parameter_bridge \
  --ros-args -p config_file:="$CONFIG"
```

Run it using the default world:
```
bash
./sim/bridge.sh
```

Or select the world used by the simulator:
```
bash
WORLD=walls ./sim/bridge.sh
```

The script identifies a Gazebo Harmonic-compatible bridge installation as a prerequisite. 

Its header specifies **``ros-humble-ros-gzharmonic``** , or a compatible source-built bridge supplied through **``ROS_OVERLAY``**, and warns against using the default Fortress-targeted bridge for this setup.

### Boundary with preprocessing
Our script converts message types and maps topic names. It does not implement checks for invalid sensor values, repair odometry covariance, reject motion discontinuities, or apply the **0.3 m** depth cutoff.

Those responsibilities are documented separately in the odometry-validation and RTAB-Map configuration sections.

# Simulation: Odometry Validation and Relay
The simulation odometry pipeline uses two files:
* [sim/odom_relay.py](https://github.com/ArnavSingh121/Proj_1/blob/main/sim/odom_relay.py) implements the ROS 2 node, including subscriptions, publication, logging, and optional transform broadcasting.
* [sim/sensor_checks.py](https://github.com/ArnavSingh121/Proj_1/blob/main/sim/sensor_checks.py) implements validation, covariance repair, and stream-staleness tracking without depending on ROS.

The default data flow is: 


<img width="473" height="682" alt="image" src="https://github.com/user-attachments/assets/9a25d23e-4c4f-4262-956a-5dfce00c8288" />



### Input and output

The relay subscribes to **``/uav/odom``** and publishes accepted samples as **``nav_msgs/msg/Odometry``** on **``/uav/odom_checked``**.

For each accepted sample, it:

1. Preserves the original message timestamp.
2. Sets the parent frame to **``odom``** and the child frame to **``base_link``**.
3. Copies the pose and twist values.
4. Repairs the pose and twist covariance matrices.
5. Publishes the resulting odometry message.
6. Optionally broadcasts the corresponding odom → **``base_link``** transform.

Changing the frame identifiers does not numerically transform the pose or twist. Our implementation assumes the incoming values are already appropriate for the configured output frames.

### Sample validation
The helper function **``odometry_problem()``** checks each sample before publication. If a check fails, the relay drops the sample rather than modifying its pose or timestamp.

| **Check** | **Acceptance rules** | 
| --- | --- | 
| Finite values | All position components, quaternion components, and the timestamp must be finite. NaN and infinite values are rejected. |
| Quaternion norm  | Optionally sources an additional ROS workspace.  | 
| Timestamp order |The quaternion norm must differ from **``1.0``** by no more than **``0.01``** .|
| **``GZ_IP``**  | The timestamp must not be earlier than the previous accepted sample. Equal timestamps are allowed. |
| Position continuity  | Displacement from the previous accepted position must not exceed **``max_speed × elapsed_time + 0.05 m``** .  |  

The default **``max_speed``** is **20 m/s** . The additional **0.05 m** provides displacement tolerance, including for samples with identical timestamps.

The position-continuity rule is:

<img width="352" height="48" alt="image" src="https://github.com/user-attachments/assets/0987f2a6-1805-496c-b885-183469756661" />

Here, 𝑝<sub>last</sub> and 𝑡<sub>last</sub> refer to the previous accepted sample, not simply the previous received message. Rejected samples do not update this reference.

The first accepted sample is checked for finite values and quaternion norm, but has no previous sample against which to check timestamp order or displacement.

The relay does not normalize quaternions or smooth position data.

### Covariance Repair

The relay applies **``with_covariance()``** separately to the pose and twist covariance arrays.

The helper expects a flattened 6 × 6 matrix containing 36 values. If the array length is incorrect, it starts with a zero-filled 36-element array. It then examines the six diagonal entries.

Each diagonal entry is retained only if it is finite and strictly positive. Otherwise, it is replaced with the configured default:

| **Diagonal entries** | **Default replacement** | 
| --- | --- | 
| First three, representing linear components | **``1e-4``** |
| Last three, representing angular components | **``1e-4``**  | 

For pose covariance, these defaults correspond to standard deviations of **0.01 m** for position and **0.01 rad**, approximately **0.57°**, for orientation. The same numerical defaults are also applied to twist covariance.

This handles all-zero covariance as well as individual zero, negative, NaN, or infinite diagonal entries. These replacement values are fixed assumptions; they are not uncertainty estimates calculated from the simulated motion.

Off-diagonal entries are left unchanged when the input has the expected length. The helper therefore repairs diagonal entries rather than validating the entire covariance matrix.

### Frame identifiers and optional transforms
The output frames default to:
```
header.frame_id: odom
child_frame_id:  base_link
```
Transform broadcasting is disabled by default. When **``publish_tf``** is enabled, each accepted sample also produces an **``odom → base_link``** transform using the accepted position, orientation, and original timestamp.

Rejected samples produce neither an output odometry message nor a transform.

### Missing-data monitoring
The relay checks stream staleness every 0.5 seconds. The default timeout is **1.0 second**.

When the elapsed time since the last incoming message exceeds the timeout, the relay logs a warning. It reports this transition once rather than repeating the warning on every timer callback. When messages arrive again, it logs:

```
Odometry resumed
```

The arrival tracker is updated before sample validation. Consequently, a stream of invalid messages still counts as an active input stream, even if every sample is rejected and **``/uav/odom_checked``** receives no new output.

Before any message has arrived, the timeout is measured from the first staleness check. Warning timing also depends on the **0.5 second** checking interval.

### Parameters
| **Parameter* | **Default** | **Purpose** | 
| --- | --- | --- | 
|  **``input``** | **``/uav/odom``**| Incoming odometry topic. |
| **``output``**  | **``/uav/odom_checked``** | Validated odometry topic. | 
| **``odom_frame``**  |**``odom`** |Output parent-frame identifier.|
| **``base_frame``**  | **``base_link``** | Output child-frame identifier.. |
| **``publish_tf``**  | **``false``** | Enables transform broadcasting for accepted samples. |  
| **``max_speed``**  | **``20.0``** | Displacement-check speed limit in m/s. | 
| **``timeout``**  | **``1.0``** | Incoming-message silence threshold in seconds | 

### Error handling and limitations

Samples rejected by the validation checks increment a cumulative dropped-sample counter. Warning messages include the rejection reason and the counter, with logging throttled to once every two seconds.

The subscription callback also catches exceptions raised during processing and logs an error, allowing the node to continue handling subsequent messages. These exception-path failures do not increment the validation-rejection counter.

The current implementation has several boundaries:
* Twist values are copied without finite-value or plausibility checks.
* Orientation validation checks quaternion norm, but not sudden rotational changes.
* Covariance repair does not sanitize off-diagonal entries.
* Frame identifiers are replaced without applying a coordinate transformation.
* The accepted-sample history is not automatically reset after a backward simulation-time jump or a large position reset. Subsequent messages continue to be compared against the last accepted sample.


# Simulation: RTAB-Map Input Configuration

The file [sim/rtabmap.launch.py](https://github.com/ArnavSingh121/Proj_1/blob/main/sim/rtabmap.launch.py) connects the bridged simulation sensors to RTAB-Map. It configures sensor inputs, odometry selection, minimum-depth filtering, synchronization, and sensor-frame transforms.

The simulator and [sim/bridge.sh](https://github.com/ArnavSingh121/Proj_1/blob/main/sim/bridge.sh) must be started separately before this launch file.

### Sensor inputs
RGB and depth are always configured as RTAB-Map inputs. The simulated 3D lidar is optional.

| **Input* | **ROS 2 Topic** | **Usage** | 
| --- | --- | --- | 
|  RGB image | **``/uav/rgb/image``**| Always configured. |
| Depth image  | **``/uav/depth/image``** |Always configured | 
| RGB camera calibration |**``/uav/rgb/camera_info`** |Always configured|
| Checked simulated odometry | **``/uav/odom_checked``** | Used with **``odometry:=sim``** |
| Lidar point cloud | **``/uav/lidar/points``** | Used wtih **``lidar:=true``** |  

The launch file assumes that simulated RGB and depth are already registered. Its comments identify matching camera pose, resolution, and field of view in **``sim/models/OakD-Lite``** as the basis for this assumption. No additional depth-registration step is launched here.

Although the bridge exposes **``/uav/imu``** and **``/uav/depth/camera_info``** , this file does not explicitly pass either topic to RTAB-Map. The IMU topic is included in the flight-recording topic list.

### Odometry modes
The **``odometry``** argument accepts **``visual``** or **``sim``**. Other values cause the launch setup to raise an error.

| *Setting* | **``odometry:=visual``** | **``odometry:=sim``** | 
| --- | --- | --- | 
|  Default mode | Yes | No |
| Odometry source used by RTAB-Map  | RTAB-Map visual odometry | Validated Gazebo ground-truth odometry | 
| **``visual_odometry``** argument |**``true``** | **``false``** |
| Checked simulated odometry | **``odom``**| **``/uav/odom_checked``** |
| Relay broadcasts **``odom → base_link``** | No | Yes |  

The odometry relay runs in both modes and continues checking **``/uav/odom``** . In visual mode, however, its checked output is not selected as RTAB-Map’s odometry input.

This distinction separates evaluation of the visual estimate from mapping with simulated ground-truth odometry.


### Minimum-depth filtering
The simulation uses the same minimum-depth settings as the Jetson configuration:

```
python
ODOM_SELF_FILTER = '--Vis/MinDepth 0.3'
SELF_FILTER = '--Grid/RangeMin 0.3 ' + ODOM_SELF_FILTER
```
| **Parameter** | **Value** | **Intended role** | 
| --- | --- | --- |
| **``Grid/RangeMin``** argument |**``0.3``** m | Minimum range for occupancy-grid observations |
| **``Vis/MinDepth``** | **``0.3``** m | Minimum depth for visual-estimation features |

Both settings are passed to RTAB-Map through **``rtabmap_args``** . The visual minimum-depth setting is also passed to the visual odometry configuration through **``odom_args``**.

These settings are intended to reduce near-field observations of the drone’s own structure. They are distance thresholds, not a geometric mask of the drone, and do not guarantee removal of components beyond the cutoff.

Unlike the Jetson configuration, the supplied simulation launch file does not configure a camera-driver minimum-depth setting. It applies these limits downstream through RTAB-Map.

### Visual-odometry recovery
The visual odometry arguments include:

```
--Odom/ResetCountdown 1
```

This configures the reset countdown to **``1``** , with the stated intent of recovering promptly after visual tracking is lost.

This setting applies to RTAB-Map’s visual odometry, not to the checked Gazebo odometry used in **``sim``** mode. It should not be described as guaranteeing successful recovery or reconnection of map segments.


### Synchronization and simulation time
The input configuration uses approximate synchronization:

```
python
'approx_sync': 'true',
'approx_sync_max_interval': '0.02',
'use_sim_time': 'true',
```

The maximum synchronization interval is **0.02 seconds** , or **20 ms** . Unlike the Jetson configuration’s exact synchronization, the simulation configuration permits a limited timestamp difference between synchronized inputs.

Simulation time is explicitly enabled for:
* RTAB-Map through the included launch file.
* The odometry relay.
* The static-transform publishers.
* The flight recorder, when enabled.
* The bridge supplies the simulation clock on /clock.


### Mapping processing rate

The **``detection_rate``** argument defaults to **``2``** and is passed as:

```
--Rtabmap/DetectionRate 2
```

This configures a target RTAB-Map detection-processing rate of **2 Hz** . It is separate from sensor publication and visual-odometry processing; the launch file does not reduce camera publication to **2 Hz** .

The configured rate should not be treated as a guarantee that the map changes exactly twice per second.

### Optional lidar input

With **``lidar:=true``** , the launch file adds:

```
python
'subscribe_scan_cloud': 'true',
'scan_cloud_topic': '/uav/lidar/points',
```

It also appends:
```
--Grid/Sensor 2
```

The configuration identifies this as occupancy-grid generation using both lidar and depth-camera data.
Enabling lidar also starts the **``base_link → lidar_link``** static-transform publisher and adds the lidar topic to the flight recording list. It does not change the selected odometry mode.

### Optional ray tracing
Our file declares **``ray_tracing``** as disabled by default. When enabled, it appends:

```
--Grid/RayTracing true
```
The option is intended to mark free space along sensor rays rather than representing only observed occupied endpoints. It affects occupancy-grid generation, not the input images or odometry validation rules.

### Sensor-frame transforms
RTAB-Map uses **``base_link``** as its processing frame. Static transforms describe the camera and optional lidar placement relative to that frame.

| **Transform** | **Translation 𝑥,𝑦,𝑧, metres** | **Rotation** | 
| --- | --- | --- |
| **``base_link → camera_optical_frame``** |**``(0.13233, 0.0, 0.26078)``**  | Roll **``-1.5708``** , pitch **``0``** , yaw **``-1.5708``** radians |
| **``base_link → lidar_link``** | **``(0.0, 0.0, 0.346)``**  | No rotation explicitly supplied |

The camera transform is always published. Its optical-frame convention is identified in the code as 
𝑧 forward,  𝑥 right, and 𝑦 down.

The lidar transform is published only when lidar is enabled. Its translation includes the sensor offset because the code identifies the point measurements as originating at the sensor.

### Relevant launch arguments

| **Argument** | **Default** | **Purpose** | 
| --- | --- | --- |
| **``odometry``** |**``visual``**  | Selects visual or checked simulated odometry |
| **``lidar``** | **``false``**  | Enables the lidar point-cloud input |
| **``detection_rate``** | **``2``**  | Sets **``Rtabmap/DetectionRate``** |
| **``ray_tracing``** | **``false``**  | Enables occupancy-grid ray tracing |
| **``new_map``** | **``true``**  | Adds **``--delete_db_on_start``** to start a fresh database |
| **``database_path``** | **``~/.ros/rtabmap.db``**  | Selects the map database |
| **``rtabmap_viz``** | **``true``**  | Enables the RTAB-Map viewer |
| **``flight_recorder``** | **``true``**  | Starts automatic flight recording |


With the default **``new_map:=true``** , the launch arguments request deletion of the existing database at the configured path on startup. Use **``new_map:=false``**  when intending to continue an existing map.

### Boundary with other simulation components
The simulation pipeline divides responsibilities across three stages:

<img width="881" height="590" alt="image" src="https://github.com/user-attachments/assets/2c26fca2-55a3-4dd9-8ac8-ecf6628a98b3" />


The bridge handles transport and message conversion. The relay validates simulated odometry and repairs covariance entries. The RTAB-Map launch configuration selects inputs and configures synchronization, downstream filtering, mapping options, and frame relationships.

# Laptop: CPU-Based ZED Preprocessing (No NVIDIA GPU)
The script [zed_usb/zed_usb_publisher.py](https://github.com/ArnavSingh121/Proj_1/blob/main/zed_usb/zed_usb_publisher.py) provides a CPU-based RGB-D input path for a ZED camera connected over USB. It reads side-by-side stereo video through OpenCV, loads the camera’s factory calibration, rectifies the stereo images, and computes depth using OpenCV’s StereoSGBM matcher.

Unlike the Jetson configuration, this path does not use the ZED SDK’s neural depth processing. It publishes rectified color, computed depth, and camera information under the topic names used by the ZED ROS 2 wrapper.


### Processing pipeline

<img width="611" height="600" alt="image" src="https://github.com/user-attachments/assets/d63f643e-c5ad-4236-a8de-6bc91bf676f7" />

### Camera discovery and capture
By default, the node searches Linux video devices for the first device whose name begins with **``ZED``**. It scans device names in numeric order to avoid selecting a later metadata device before the capture device.

The camera serial number is obtained separately from the USB HID interface. A specific video device can be selected through the **``device``** parameter, but the startup process still requires a detected serial number for calibration lookup.

The node requests side-by-side video at the selected resolution:
| **Resolution setting** | **Requested stereo frame** | **Per-eye image** | 
| --- | --- | --- |
| **``VGA``** | 1344 × 376  | 672 × 376 |
| **``HD720``** | 2560 × 720 | 1280 × 720 |
| **``HD1080``** | 3840 × 1080 | 1920 × 1080 |
| **``HD2K``** | 4416 × 1242 | 2208 x 1242 |


The default is **``VGA``** with a requested capture rate of **30 fps**. The node uses the actual dimensions returned by the camera to select calibration and warns when they differ from the requested dimensions.

The requested capture rate is not a guaranteed publication rate. Each output requires image rectification and CPU stereo matching, and the script publishes frames as they finish processing.

### Factory calibration


Calibration is loaded from:
```
<calib_dir>/SN<serial>.conf
```

The default calibration directory is:
```
~/.local/share/zed/settings
```

If the file is missing, the node attempts to download factory calibration using the detected serial number.

Downloads are first written to a temporary **``.part file``** . The downloader checks for a **``STEREO``** section before replacing the final calibration file, preventing an incomplete download from being accepted as the cached file.

The calibration loader reads:
* Left and right camera intrinsic matrices.
* Lens-distortion coefficients.
* Stereo rotation.
* Stereo translation, converted from millimetres to metres.

It supports separate eight-coefficient distortion sections when available, or the five-coefficient values stored in the resolution-specific camera sections.

If calibration cannot be loaded, the node logs the error and retries. For the handled non-I/O calibration errors, an existing unusable file is renamed with a **``.bad``** suffix so that a replacement can be downloaded on the next attempt.


### Rectification and upside-down mounting
The node uses **``cv2.stereoRectify()``** and **``cv2.initUndistortRectifyMap()``** to build rectification maps once during initialization. Each frame is then rectified with **``cv2.remap()``** .

When **``flip:=true``** , the implementation:
1. Rotates both images by 180°.
2. Swaps the left and right images.
3. Adjusts the calibration to match the changed image orientation and stereo ordering.

This option changes both image handling and calibration; it is not simply a display rotation.

### CPU stereo matching
Depth is computed from the rectified stereo pair using OpenCV StereoSGBM. The matcher receives grayscale versions of both images, while the rectified left color image is retained for publication.

The configured matcher settings are:
| **Setting** | **Value** | 
| --- | --- | 
| **``mindisparity``** | **``0``**  |
| **``numDisparities``** |Calculated from focal length, baseline, and  **``min_depth``** ; rounded up to a multiple of 16  |
| **``blockSize``** | **``5``**  | 
| **``P1``** | **``200``**  |
| **``P2``** | **``800``**  |
| **``disp12MaxDiff``** | **``1``**  |
| **``uniquenessRatio``** | **``10``**  |
| **``speckleWindowSize``** | **``100``**  |
| **``speckleRange``** | **``2``**  |
| Mode | **`STEREO_SGBM_MODE_SGBM_3WAY``**  |

The matcher output is converted to floating-point disparity in pixels by dividing by **``16.0``** .

### Depth conversion and range filtering

The helper **``disparity_to_depth()``** computes depth using:

<img width="122" height="63" alt="image" src="https://github.com/user-attachments/assets/513f5536-724d-4b03-a527-211889ba4d82" />

where 𝑓<sub>𝑥</sub> is the rectified horizontal focal length, 
𝐵  is the baseline derived from the rectified projection matrices, and 𝑑 is disparity.

Depth is published in metres as a floating-point image. A pixel is marked NaN when:
* Its disparity is not positive.
* Its computed depth is below **``min_depth``** .
* Its computed depth is above **``max_depth``** .

The default accepted range is **0.3–10.0 m** , including both endpoints. Out of range depths are invalidated rather than clamped to the nearest limit.

The lower bound is also used to calculate the disparity search range. Changing **``min_depth``**  affects both depth filtering and matcher configuration at startup.

### Published topics and metadata
The node is named **``zed_usb``** , but its output topics use the **``/zed/zed_node/``** prefix:

| **Output** | **Topic** | **Encoding or message type** |
| --- | --- | --- |
| Rectified left color image | **``/zed/zed_node/rgb/color/rect/image``**  | **``bgr8``** |
| Color camera information | **``/zed/zed_node/rgb/color/rect/camera_info``** | **``sensor_msgs/msg/CameraInfo``** |
| Registered depth | **``/zed/zed_node/depth/depth_registered``**  | **``32FC1``** , metres |
| Depth camera information | **``/zed/zed_node/depth/camera_info``**  |  **``sensor_msgs/msg/CameraInfo``** |

All four messages produced from a frame share:
* A timestamp obtained from the node clock after capture and before processing.
* The frame identifier **``zed_left_camera_frame_optical``** .

This is a host-side timestamp, not a camera-provided hardware capture timestamp.

Both camera-information topics describe the rectified left-camera geometry. The messages contain zero distortion coefficients, an identity rectification matrix, and intrinsic and projection values derived from the rectified left projection matrix.

### Startup Alignment Check
After initialization, the node performs a feature-based check on the first stereo frame:
1. Detects ORB features in both rectified images.
2. Matches descriptors and applies a ratio test.
3. Checks vertical alignment and disparity direction.

When **at least 20 matches** remain, it warns if:
* Median absolute vertical displacement exceeds 1.5 pixels; or
* **Fewer than 80%** of matches with vertical displacement below 3 pixels have positive left-minus-right horizontal displacement.

This check reports possible calibration or mounting problems. It does not correct them or prevent publication. If there are too few features or matches, it returns without an alignment assessment.

### Failure handling and monitoring
Our implementation includes the following recovery and diagnostic behavior:

| **Condition** | **Response** | 
| --- | --- |
| Camera unavailable at startup | Waits and retries  | 
| Camera does not deliver a usable startup frame | Releases the capture and retries | 
| Calibration missing or unusable | Logs the problem and retries  |
| Failed camera read during operation | Attempts to rediscover and reopen the camera | 
| Unexpected frame dimensions | Skips the frame and logs a throttled warning | 
| OpenCV error during rectification or depth computation | Attempts to rediscover and reopen the camera | 


Reconnection requires frames with the same dimensions used at initialization. The node does not rebuild calibration and rectification maps for a different camera resolution during reconnection.

Approximately every 10 seconds, it reports:
* The successful frame-publication rate over the reporting interval.
* The fraction of finite pixels in the latest computed depth image.

The depth-filled percentage measures valid-pixel coverage, not depth accuracy.

### Preventing competing depth publishers
Before entering its processing loop, the node waits two seconds for discovery and checks for other publishers on:
```
/zed/zed_node/depth/depth_registered
```

If another node is already publishing that topic, it logs an error and exits rather than publishing a second depth stream.

This is a one-time startup check. It does not continuously monitor for publishers that appear later.

### Parameters
| **Parameter** | **Default** | **Purpose** |
| --- | --- | --- |
| **``device``** | Empty string  | Automatically discovers a ZED video device unless explicitly set |
| **``resolution``** | **``VGA``** | Requested capture resolution |
| **``fps``** | **``30``**  | Requested camera capture rate |
| **``flip``** | **``false``**  |  Enables upside-down image and calibration correction |
| **``min_depth``** | **``0.3``**  |  Minimum accepted depth in metres; also affects disparity search range |
| **``max_depth``** | **``10.0``**  |  Maximum accepted depth in metres |
| **``calib_dir``** | **``~/.local/share/zed/settings``**  |  Calibration cache directory |

These parameters are read during initialization. The script does not implement callbacks to reconfigure processing when parameter values change at runtime.

### Integration Boundaries
This publisher provides compatible RGB-D topic names, but it is not a complete replacement for the ZED ROS 2 wrapper.

It does not publish:

* IMU measurements.
* Camera odometry.
* Frame transforms.
* A point cloud.

A laptop launch configuration must therefore provide suitable frame transforms and select an odometry and initialization configuration that does not assume this node supplies IMU or ZED odometry.

In particular, the supplied Jetson launch configuration **cannot** be treated as a drop in laptop configuration: it starts the ZED wrapper, defaults to ZED odometry, and configures IMU based initialization.

### Keeping minimum-depth settings consistent
The shared **0.3 m** near-field threshold appears in several parts of our project:
| **Location** | **Setting** | 
| --- | --- | 
| **``jetson/zed_params.yaml``** | **``depth.min_depth``**  |
| **``jetson/zed_rtabmap.launch.py``** | **``Grid/RangeMin``** and **``Vis/MinDepth``**  |
| **``sim/rtabmap.launch.py``** | **``Grid/RangeMin``** and **``Vis/MinDepth``**  |  
| **``zed_usb/zed_usb_publisher.py``** | Default **``min_depth parameter``**  |  


