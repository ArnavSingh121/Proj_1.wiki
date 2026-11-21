One of the precautionary measures we took when mapping out our environment was ensuring that the drone itself wasn't being included as parts of the environment. To account for this, the camera ignores anything closer than 0.3 meters away from the sensor.


PLACEHOLDER

Preprocessing is handled differently on the real drone and SIM the following sections will go into detail about how preprocessing works for both. 

####### Jetson: ZED Camera Preprocessing
The real drones sensor preprocessing is distributed across the ZED camera driver configuration and the RTAB-MAP launch settings rather tahn implemented in a dedicated preproccessing node.

The ZED driver configuration in [jetson/zed_params.yaml](https://github.com/ArnavSingh121/Proj_1/blob/main/jetson/zed_params.yaml) controls image capture and publication rates, image downscaling, depth generation, sensor outputs, and camera based odometery. It is configured to provide the inputs intended for RTAB-Map while disabling unsued outputs and processing modules.

##### Image capture and publication