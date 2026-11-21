One of the precautionary measures we took when mapping out our environment was ensuring that the drone itself wasn't being included as parts of the environment. To account for this, the camera ignores anything closer than 0.3 meters away from the sensor.


PLACEHOLDER

Preprocessing is handled differently on the real drone and SIM the following sections will go into detail about how preprocessing works for both. 

# Jetson: ZED Camera Preprocessing
The real drones sensor preprocessing is distributed across the ZED camera driver configuration and the RTAB-MAP launch settings rather tahn implemented in a dedicated preproccessing node.

The ZED driver configuration in ``[jetson/zed_params.yaml](https://github.com/ArnavSingh121/Proj_1/blob/main/jetson/zed_params.yaml)`` controls image capture and publication rates, image downscaling, depth generation, sensor outputs, and camera based odometery. It is configured to provide the inputs intended for RTAB-Map while disabling unsued outputs and processing modules.

### Image capture and publication
The camera is configured to capture at **30 fps** and publish images at **15 fps**. This separates the camera’s acquisition rate from the image rate supplied to downstream processing.

Published images use a custom resolution with a downscale factor of **2.0**, reducing both image width and height by half relative to the selected capture resolution.  

| **Parameter** | **Value** | **Purpose** |
| --- | --- | --- |
| **``general.grab_frame_rate``** | ``30``| Sets the camera capture rate. |
| ``general.pub_frame_rate`` | ``15.0`` | Sets the image publication rate. |
| ``general.pub_resolution`` |``'CUSTOM'`` | Enables custom publication scaling. |
| ``general.pub_downscale_factor`` | ``2.0`` | Halves the published image width and height.|


The resulting image dimensions therefore depend on the camera model and capture resolution; this file does not explicitly select a capture resolution.
