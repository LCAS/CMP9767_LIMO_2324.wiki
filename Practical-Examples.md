# Create a new package and node for OpenCV applications

* Create a new workspace (or use the existing one): 
```
mkdir ros2_ws
```
* Create a new package with dependencies:
```
cd ros2_ws/
mkdir src
cd src
ros2 pkg create opencv_test --build-type ament_python --dependencies cv_bridge rclpy
```
* Add new node from the existing example file.
```
cd opencv_test/opencv_test
wget https://raw.githubusercontent.com/LCAS/CMP9767_LIMO/main/uol_cmp9767_tutorial/uol_cmp9767_tutorial/opencv_test.py
```
* Build the package
```
cd ~/ros2_ws
colcon build --symlink-install
```

* Source the workspace and run the node (assuming your simulation is running too!)
```
. install/setup.bash 
ros2 run opencv_test opencv_test 
```
