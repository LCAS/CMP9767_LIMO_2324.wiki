## Preps
 - Create/clone repository with cv_bridge functionality.
 - Have the simulation and the real robot ready for comparison.

## Tasks
 ### Tools
Viewing and saving images: [`image_view`](https://wiki.ros.org/image_view)
```
ros2 run image_view image_view --ros-args -r image:=/limo/depth_camera_link/image_raw
```
 - rqt, rviz

 - recording and playback from to rosbags 

 ### Colour detection
 - publish centre of the largest object
 - RGB vs HSV
 - use the cone in simulation

 ### Object detection
 - Local feature-based object detection with find_object_2d
 - interactive and non-interactive mode
 - use the cone in the simulation

 ### Vision-based control
 - bang-bang controller to keep the object in the centre of the screen
 - hysteresis and P controller
