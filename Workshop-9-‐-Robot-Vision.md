## Preps
 - Create/clone repository with cv_bridge functionality.
 - Have the simulation and the real robot ready for comparison.

## Tasks
 ### Tools
Viewing and saving images: [`image_view`](https://wiki.ros.org/image_view)
```
ros2 run image_view image_view --ros-args -r image:=/limo/depth_camera_link/image_raw
```
Also from RQt: `sudo apt-get install ros-humble-rqt-image-view` and then `ros2 run rqt_image_view rqt_image_view --ros-args -r image:=/limo/depth_camera_link/image_raw` or select image topic from the list.

 - recording and playback from to rosbags
`ros2 bag record <topics>` and then `ros2 bag play <filename>`. Check QoS and rosbags with the real robot. 

Check tools for streaming from the camera.

 ### Colour detection
 - publish centre of the largest object
 - RGB vs HSV
 - use the cone in simulation

 ### Object detection
 - Local feature-based object detection with find_object_2d
 - interactive and non-interactive mode
 - use the cone in the simulation

```
ros2 run find_object_2d find_object_2d --ros-args -r image:=/limo/depth_camera_link/image_raw -p objects_path:=[path_to_your_objects] -p gui:=false
```

```
darknet_ros:
  ros__parameters:
    subscribers:
      camera_reading:
        topic: /limo/depth_camera_link/image_raw
```
 ### Vision-based control
 - bang-bang controller to keep the object in the centre of the screen
 - hysteresis and P controller
