# Map Management

## 1. General Overview

The map-management component is responsible for saving, loading, monitoring, and analyzing the occupancy maps produced by RTAB-Map. It connects the ROS 2 `nav_msgs/OccupancyGrid` map to files that other ROS tools can use.

The component supports two related map formats:

- **2D occupancy map:** A grid where each cell is free, occupied, or unknown.
- **RTAB-Map database:** The full mapping database stored at `~/.ros/rtabmap.db`. This database contains the complete RTAB-Map map and can be reopened to continue mapping.

The map-management files are located in the `tools/` directory:

| File | Purpose |
|---|---|
| `map_tools.py` | Provides reusable occupancy-grid, PGM, YAML, saving, and loading functions. |
| `save_map.py` | Receives the current ROS occupancy grid and saves it as a `.pgm` and `.yaml` pair. |
| `load_map.py` | Loads a saved `.pgm`/`.yaml` map and publishes it on a ROS topic. |
| `map_monitor.py` | Records map growth and map statistics in a CSV file during a run. |

The normal workflow is:

1. RTAB-Map publishes the current map on `/rtabmap/map`.
2. `save_map.py` receives one map message and writes the map to disk.
3. The saved YAML file can be loaded by `load_map.py` or another ROS map server.
4. `map_monitor.py` can record how the map changes over time.

The saved 2D map uses the standard ROS map-server format:

- `.pgm`: The map image.
- `.yaml`: The image filename, resolution, origin, and occupancy thresholds.

PGM pixel meanings are:

| Pixel value | Meaning |
|---:|---|
| `0` | Occupied |
| `254` | Free |
| `205` | Unknown |

Occupancy-grid cell meanings are:

| Occupancy value | Meaning |
|---:|---|
| `-1` | Unknown |
| `0` | Free |
| `100` | Occupied |

## 2. Functions

### 2.1 `grid_stats(data)`

**Location:** `tools/map_tools.py`

#### Function does what?

Counts the known, occupied, and free cells in an occupancy grid. Unknown cells have a value of `-1`. Occupied cells are values at or above the occupied threshold, and free cells are values below the free threshold.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `data` | list-like | Occupancy-grid cell values. Values normally range from `-1` to `100`. |

#### Function return

Returns a three-item tuple:

```text
(known_cells, occupied_cells, free_cells)
```

#### Additional comments

- `known_cells` includes both free and occupied cells.
- Unknown cells are not included in `known_cells`.
- The function is used by the save and monitoring tools to report map statistics.

### 2.2 `to_pgm(width, height, data)`

**Location:** `tools/map_tools.py`

#### Function does what?

Converts an occupancy-grid into binary PGM image bytes. Occupied, free, and unknown cells are converted into their corresponding grayscale values.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `width` | int | Number of cells in each row of the grid. |
| `height` | int | Number of rows in the grid. |
| `data` | list-like | Occupancy-grid cell values. Its length must equal `width * height`. |

#### Function return

Returns the complete PGM file as a `bytes` object.

#### Additional comments

- The function raises `ValueError` if the number of cells does not equal `width * height`.
- ROS occupancy grids start at the bottom-left, while image files start at the top-left. The function reverses the row order so the saved image has the correct orientation.
- The PGM header uses binary PGM format `P5` with a maximum pixel value of `255`.

### 2.3 `from_pgm(raw)`

**Location:** `tools/map_tools.py`

#### Function does what?

Reads binary PGM bytes and converts the image back into occupancy-grid data.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `raw` | bytes | Complete binary PGM file contents. |

#### Function return

Returns a three-item tuple:

```text
(width, height, data)
```

#### Additional comments

- Only binary PGM files with the `P5` format are accepted.
- PGM comments in the header are supported.
- The function raises `ValueError` when the file is not a binary PGM or when the pixel data is incomplete.
- The row order is reversed during conversion so the occupancy-grid uses the ROS bottom-left coordinate convention.
- Gray or uncertain pixels are loaded as unknown cells.

### 2.4 `map_yaml(image, resolution, origin)`

**Location:** `tools/map_tools.py`

#### Function does what?

Creates the YAML text used with a ROS map-server occupancy map.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `image` | str | Filename of the PGM image referenced by the YAML file. |
| `resolution` | float | Map cell size in meters per cell. |
| `origin` | tuple | Map origin as `(x, y, yaw)`. |

#### Function return

Returns the map-server YAML configuration as a string.

#### Additional comments

- The YAML uses `trinary` mode.
- The occupied threshold is `0.65`.
- The free threshold is `0.196`.
- The origin describes the position and rotation of the bottom-left cell in the map frame.

### 2.5 `parse_map_yaml(text)`

**Location:** `tools/map_tools.py`

#### Function does what?

Reads the map image filename, resolution, and origin from a map-server YAML file.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `text` | str | Contents of the YAML file. |

#### Function return

Returns:

```text
(image, resolution, origin)
```

where `origin` is returned as `(x, y, yaw)`.

#### Additional comments

- This function parses the specific YAML keys written by `map_yaml()`.
- It does not require the PyYAML package.
- The YAML must contain `image`, `resolution`, and `origin` values.

### 2.6 `yaw_from_quaternion(x, y, z, w)`

**Location:** `tools/map_tools.py`

#### Function does what?

Extracts the yaw rotation around the vertical axis from a quaternion.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `x` | float | Quaternion x component. |
| `y` | float | Quaternion y component. |
| `z` | float | Quaternion z component. |
| `w` | float | Quaternion w component. |

#### Function return

Returns the yaw angle in radians.

#### Additional comments

- The function is used when converting the ROS map origin orientation into the `(x, y, yaw)` format used by map-server YAML files.
- It assumes the quaternion represents a valid orientation.

### 2.7 `save(path_base, width, height, data, resolution, origin)`

**Location:** `tools/map_tools.py`

#### Function does what?

Saves an occupancy-grid as two files: `<path_base>.pgm` and `<path_base>.yaml`.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `path_base` | str | Output path without the `.pgm` or `.yaml` extension. |
| `width` | int | Map width in cells. |
| `height` | int | Map height in cells. |
| `data` | list-like | Occupancy-grid cell values. |
| `resolution` | float | Cell size in meters. |
| `origin` | tuple | Map origin `(x, y, yaw)`. |

#### Function return

Returns the path to the generated YAML file.

#### Additional comments

- Missing parent directories are created automatically.
- The YAML references the PGM using its filename, so both files must be kept together.
- The function is used by `save_map.py`.

### 2.8 `load(yaml_path)`

**Location:** `tools/map_tools.py`

#### Function does what?

Loads a map from a YAML file and its referenced PGM image.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `yaml_path` | str | Path to the saved map YAML file. |

#### Function return

Returns:

```text
(width, height, data, resolution, origin)
```

#### Additional comments

- Relative image paths are resolved relative to the YAML file's directory.
- The function can load maps written by this project or by a compatible ROS map saver.
- The referenced PGM file must exist and contain valid pixel data.

### 2.9 `SaveMap.__init__()`

**Location:** `tools/save_map.py`

#### Function does what?

Initializes the ROS 2 save-map node. It declares the input topic, output path, and timeout parameters, then subscribes to the occupancy-grid topic.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `self` | `SaveMap` | The save-map node instance. |

#### Function return

Returns `None`.

#### Additional comments

Default parameters are:

| Parameter | Default | Description |
|---|---|---|
| `topic` | `/rtabmap/map` | Topic containing the current occupancy map. |
| `out` | `~/maps/map` | Output path base. |
| `timeout` | `10.0` | Maximum number of seconds to wait for a map. |

### 2.10 `SaveMap.on_map(msg)`

**Location:** `tools/save_map.py`

#### Function does what?

Stores the most recent `nav_msgs/OccupancyGrid` message received from the map topic.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `msg` | `nav_msgs/OccupancyGrid` | The incoming occupancy-grid message. |

#### Function return

Returns `None`.

#### Additional comments

- The map is held in the node until `main()` saves it.
- Only one map message is required because the tool saves the first available map.

### 2.11 `save_map.main()`

**Location:** `tools/save_map.py`

#### Function does what?

Starts ROS 2, waits for an occupancy-grid message, converts the map origin quaternion to yaw, saves the map, and logs map statistics.

#### Function parameters

None. Parameters are supplied through ROS 2 parameters.

#### Function return

Returns `0` when the map is saved successfully and `1` when no map is received or the process is interrupted.

#### Additional comments

- If no map arrives before the timeout, the program logs an error and exits.
- The output consists of a PGM/YAML pair.

### 2.12 `LoadMap.__init__()`

**Location:** `tools/load_map.py`

#### Function does what?

Initializes the ROS 2 load-map node, reads the requested map from disk, creates an `OccupancyGrid` message, and publishes it.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `self` | `LoadMap` | The load-map node instance. |

#### Function return

Returns `None` when initialization succeeds.

#### Additional comments

Default parameters are:

| Parameter | Default | Description |
|---|---|---|
| `map` | empty | Required path to the map YAML file. |
| `topic` | `/map` | Topic used to publish the loaded map. |
| `frame_id` | `map` | Coordinate frame assigned to the occupancy grid. |

The node exits with an error if the required `map` parameter is not provided.

### 2.13 `load_map.main()`

**Location:** `tools/load_map.py`

#### Function does what?

Starts ROS 2 and keeps the loaded map publisher running so other nodes can subscribe to it.

#### Function parameters

None. Parameters are supplied through ROS 2 parameters.

#### Function return

Returns after the node is shut down, normally because of `Ctrl+C`.

#### Additional comments

- The publisher uses transient-local durability, similar to a latched publisher.
- Late subscribers can receive the map even if they subscribe after the map was initially published.
- The loaded map is published on `/map` by default, not `/rtabmap/map`.

### 2.14 `MapMonitor.__init__()`

**Location:** `tools/map_monitor.py`

#### Function does what?

Initializes the map-monitor node, creates the CSV output file, writes the CSV header, and subscribes to the map and trajectory topics.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `self` | `MapMonitor` | The map-monitor node instance. |

#### Function return

Returns `None`.

#### Additional comments

Default parameters are:

| Parameter | Default | Description |
|---|---|---|
| `map_topic` | `/rtabmap/map` | Occupancy-grid topic to monitor. |
| `path_topic` | `/rtabmap/mapPath` | Trajectory topic used to count poses. |
| `csv` | `~/.ros/map_growth.csv` | CSV output path. |

The CSV columns are `time`, `width`, `height`, `known_cells`, `occupied_cells`, `free_cells`, `known_area_m2`, and `poses`.

### 2.15 `MapMonitor.on_path(msg)`

**Location:** `tools/map_monitor.py`

#### Function does what?

Updates the number of recorded trajectory poses using the latest `nav_msgs/Path` message.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `msg` | `nav_msgs/Path` | The current RTAB-Map trajectory message. |

#### Function return

Returns `None`.

#### Additional comments

The pose count is included in the next CSV row written after a map update.

### 2.16 `MapMonitor.on_map(msg)`

**Location:** `tools/map_monitor.py`

#### Function does what?

Calculates statistics for each new occupancy-grid update and writes one row to the CSV file.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `msg` | `nav_msgs/OccupancyGrid` | The latest occupancy-grid message. |

#### Function return

Returns `None`.

#### Additional comments

- Known area is calculated as `known_cells * resolution²`.
- The timestamp is converted into seconds using the message's seconds and nanoseconds.
- Each row is flushed immediately so progress is not lost if the process stops.
- The node logs the change in known cells compared with the previous update.

### 2.17 `MapMonitor.destroy_node()`

**Location:** `tools/map_monitor.py`

#### Function does what?

Closes the CSV file before completing normal ROS 2 node destruction.

#### Function parameters

| Parameter | Type | Description |
|---|---|---|
| `self` | `MapMonitor` | The map-monitor node instance. |

#### Function return

Returns the result of the parent node's `destroy_node()` method.

#### Additional comments

This prevents the output CSV file from being left open when the node shuts down.

## 3. Additional Comments on the Component

### Running the tools

Save the current 2D map:

```bash
make save-map OUT=~/maps/warehouse
```

This creates:

```text
~/maps/warehouse.pgm
~/maps/warehouse.yaml
```

Load and publish a saved map:

```bash
make load-map MAP=~/maps/warehouse.yaml
```

Monitor map growth while RTAB-Map is running:

```bash
make map-monitor
```

The monitor writes map-growth data to:

```text
~/.ros/map_growth.csv
```

### Important design decisions

- The 2D occupancy map is saved in a standard ROS map-server format so it can be used by Nav2 or other compatible tools.
- The PGM and YAML files are a pair and should always be stored or transferred together.
- Saving the PGM/YAML pair does not save the full RTAB-Map database or full 3D map. To continue mapping with the complete RTAB-Map state, use the RTAB-Map database and start with `NEW_MAP=false`.
- The loaded map is published with transient-local durability, allowing nodes that subscribe later to receive the saved map.
- The map monitor supports repeatable testing by recording map size, known cells, occupied cells, free cells, known area, and trajectory poses for every update.

### Error handling

- `save_map.py` reports an error when no map is received before its timeout.
- `map_tools.py` rejects invalid grid sizes and malformed or truncated PGM files.
- `load_map.py` requires a map YAML path and fails if the referenced files cannot be read.
- The tests in `tests/test_map_tools.py` verify map statistics, image orientation, save/reload behavior, threshold conversion, malformed-file rejection, and quaternion yaw conversion.

### Component limitations

- The YAML parser supports the map-server keys generated by this project; it is not a complete YAML parser.
- The map-management scripts handle the 2D occupancy grid, while RTAB-Map remains responsible for the full 3D map and SLAM database.
- The save tool waits for one map message and does not continuously save versions of the map.
- The map monitor overwrites its CSV output file when it starts a new run.
