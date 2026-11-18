# Sensor Input

## 1. General overview

The Sensor Input component is everything that gets raw "eyes and balance" data (camera pictures, depth, lidar, odometry, IMU) *into* the mapping software (RTAB-Map) in a clean, trustworthy form. RTAB-Map doesn't care whether the data comes from a simulated drone or a real camera, as long as it shows up on the same ROS 2 topics. This component is what makes that true, and what keeps a broken sensor from crashing the system.

It covers three setups that all feed the same RTAB-Map pipeline:

| Setup | Where the data comes from | Code |
|---|---|---|
| **Simulation** (laptop) | PX4 + Gazebo Harmonic, forwarded into ROS 2 by a bridge | `sim/bridge.sh`, `sim/odom_relay.py`, `sim/sensor_checks.py` |
| **Real drone** (Jetson + ZED) | The Stereolabs ZED ROS 2 wrapper and the ZED SDK | `jetson/zed_params.yaml`, `jetson/zed_rtabmap.launch.py` |
| **Real ZED on a laptop** (no NVIDIA GPU) | Our own publisher reads the ZED as a USB camera and computes depth on the CPU | `zed_usb/zed_usb_publisher.py`, `zed_usb/zed_usb_rtabmap.launch.py` |

**What the component promises to the rest of the system**

- Same kind of data in every setup: a color image, a depth image registered to it, camera intrinsics, and (where available) odometry, IMU and lidar.
- Bad input is dropped or waited out, never passed on and never fatal (issue #12).
- Anything closer than **0.3 m** to the camera is ignored, so the drone's own props and legs never end up in the map.
- Simulated odometry and the 3D lidar can be switched on and off with launch options (issue #14: `odometry:=visual|sim`, `lidar:=true|false`).

**Topics this component provides**

| Setup | Topic | Type | Notes |
|---|---|---|---|
| Sim | `/uav/rgb/image`, `/uav/rgb/camera_info` | `Image`, `CameraInfo` | 640x480 color |
| Sim | `/uav/depth/image`, `/uav/depth/camera_info` | `Image`, `CameraInfo` | Depth in meters (32-bit float), lines up pixel for pixel with the color image |
| Sim | `/uav/points` | `PointCloud2` | 3D point cloud, frame `camera_optical_frame` |
| Sim | `/uav/lidar/points` | `PointCloud2` | 3D lidar, 16 beams, 0.9-100 m, only used with `lidar:=true` |
| Sim | `/uav/odom` | `nav_msgs/Odometry` | Gazebo **ground truth** (raw) |
| Sim | `/uav/odom_checked` | `nav_msgs/Odometry` | Same, after validation (used by `odometry:=sim`) |
| Sim | `/uav/imu`, `/clock` | `Imu`, `Clock` | IMU and simulation time |
| Laptop ZED | `/zed/zed_node/rgb/color/rect/image` (+ `camera_info`) | `Image` (`bgr8`), `CameraInfo` | Rectified left image |
| Laptop ZED | `/zed/zed_node/depth/depth_registered` (+ `depth/camera_info`) | `Image` (`32FC1`), `CameraInfo` | Depth in meters, NaN where unknown |
| Jetson ZED | `/zed/zed_node/rgb/color/rect/image`, `depth/depth_registered`, `imu/data` | as above | Plus ZED visual-inertial odometry when `use_zed_odometry:=true` |

---

## 2. Functions

Only the most important functions are listed. They are grouped by file: the real camera on a laptop (`zed_usb/zed_usb_publisher.py`), and the simulated-odometry checks (`sim/sensor_checks.py` and `sim/odom_relay.py`).

### `find_zed(sys_root='/sys')` (`zed_usb_publisher.py`)

**What it does:** Finds the ZED camera among the USB devices: which `/dev/videoN` file to read video from, and the camera's serial number (needed to download its calibration).

**Parameters:** `sys_root` (str, default `/sys`), where to look. Tests point this at a fake folder tree.

**Returns:** A tuple `(device, serial)`, e.g. `('/dev/video0', '12345678')`. Either entry is `None` if not found.

**Additional comments:** Video nodes are sorted by their *number*, not alphabetically, otherwise `video10` would sort before `video9`. The serial number is read from the camera's HID (IMU) interface because the video interface only reports a placeholder.

### `load_calibration(path, res, w, h)` (`zed_usb_publisher.py`)

**What it does:** Reads the camera's factory calibration file (downloaded once from Stereolabs by serial number) and turns it into the numbers OpenCV needs for stereo: each eye's camera matrix and distortion, plus the rotation and translation between the eyes.

**Parameters:** `path` (str), calibration file; `res` (str), resolution section name (`'VGA'`, `'HD'`, `'FHD'`, `'2K'`); `w`, `h` (int), image size per eye (currently not used inside the function).

**Returns:** `(Kl, Dl, Kr, Dr, R, T)`: left/right camera matrices, left/right distortion coefficients, rotation matrix, translation vector in **meters**.

**Additional comments:** ZED 2/2i cameras use an 8-coefficient "rational" distortion model, older models use 5; both are handled. The file stores the baseline in millimeters, so it is converted to meters. A missing section raises `KeyError`, which the caller treats as a bad calibration file and retries.

### `disparity_to_depth(disp, fx_baseline, min_depth, max_depth)` (`zed_usb_publisher.py`)

**What it does:** Converts the stereo-matching result ("how many pixels did this point shift between the left and right image") into distance in meters. Closer objects shift more.

**Parameters:** `disp` (array, disparity in pixels); `fx_baseline` (float, focal length x baseline); `min_depth`, `max_depth` (float, meters).

**Returns:** A `float32` array of depths in meters, with `NaN` where nothing matched or the value is outside `[min_depth, max_depth]`.

**Additional comments:** Formula is `depth = fx * baseline / disparity`. `NaN` (rather than 0) means "unknown", which RTAB-Map ignores. This is also where the 0.3 m near-range filter is applied for the laptop camera.

### `ZedUsb.step(self)` (`zed_usb_publisher.py`)

**What it does:** Handles exactly one camera frame: read it, check it, straighten the left and right images, compute depth, and publish four messages (color image, color camera info, depth image, depth camera info).

**Parameters:** None. Behavior is set by the node's ROS parameters (`device`, `resolution`, `fps`, `flip`, `min_depth`, `max_depth`, `calib_dir`).

**Returns:** `True` if a frame was published, `False` if the camera gave nothing usable.

**Additional comments:** This is the "never crash" function (issue #12). A failed read triggers a reconnect (the camera often comes back under a different `/dev/video` number after a USB reset). A frame of the wrong size is skipped with a throttled warning. An OpenCV error while processing skips that frame. Nothing here raises because of the camera. Depth is computed with OpenCV's SGBM stereo matcher (about 60 ms per VGA frame on a CPU), so expect holes on plain walls and ceilings.

### `odometry_problem(position, orientation, stamp, last=None, max_speed=20.0)` (`sensor_checks.py`)

**What it does:** Decides whether one simulated odometry sample (a position/orientation reading) is believable, and if not, says why.

**Parameters:** `position` (x, y, z in m); `orientation` (quaternion x, y, z, w); `stamp` (float, seconds); `last` (previous *accepted* `(position, stamp)` or `None`); `max_speed` (float, m/s, default 20).

**Returns:** A text reason (string) if the sample must be dropped, or `None` if it's fine.

**Additional comments:** Checks run in this order: (1) any NaN or infinite value; (2) quaternion length not within 0.01 of 1; (3) time going backwards; (4) position jump larger than `max_speed * dt + 0.05 m` (the 5 cm of slack covers samples sharing a timestamp). Because `last` only updates on *accepted* samples, the allowed jump grows during a long run of dropped samples. This is plain Python with no ROS, which is why it is easy to unit test.

### `with_covariance(covariance, linear=1e-4, angular=1e-4)` (`sensor_checks.py`)

**What it does:** Fills in an uncertainty value where a sensor reports none. Gazebo's ground-truth odometry reports all zeros, which tells RTAB-Map to trust it perfectly and makes it warn on every message.

**Parameters:** `covariance` (36 numbers, a 6x6 matrix in row order); `linear` (variance for x, y, z; default 1e-4, about 1 cm); `angular` (variance for rotation; default 1e-4, about 0.6 degrees).

**Returns:** A 36-number list where any zero, negative or non-finite diagonal entry is replaced by the default.

**Additional comments:** If the input isn't exactly 36 numbers, it is replaced by zeros first, then filled. Only the diagonal is touched; off-diagonal values are kept.

### `OdomRelay.relay(self, msg)` (`odom_relay.py`)

**What it does:** The core of the simulated odometry input. It validates one sample from `/uav/odom`; if good, it republishes it on `/uav/odom_checked` with the frames renamed to `odom` -> `base_link` and a usable covariance; if bad, it drops it with a warning.

**Parameters:** `msg` (`nav_msgs/Odometry`). The node's ROS parameters are `input` (`/uav/odom`), `output` (`/uav/odom_checked`), `odom_frame`, `base_frame`, `publish_tf` (default `False`), `max_speed` (20 m/s) and `timeout` (1 s).

**Returns:** Nothing. Publishes on `output`, and broadcasts the `odom -> base_link` transform when `publish_tf` is on.

**Additional comments:** Called through `on_odom`, which catches any exception so a malformed message can never take the node down. Drop warnings are throttled to once per 2 s and include a running count. A separate 0.5 s timer logs "Odometry missing" when nothing arrives within `timeout`, and "Odometry resumed" is logged when it returns (tracked by the `Staleness` helper in `sensor_checks.py`). Note that the "data is arriving" clock updates *before* validation, so a stream of invalid samples does not trigger the "missing" warning. `sim/rtabmap.launch.py` starts this node with `publish_tf:=true` only when `odometry:=sim`, and restarts it if it exits.
