The goal of this workshop is to become familiar with the LIMO robot platform which will be used throughout all remaining workshop sessions. This includes the robot's components and functionality, tools for remote operation and simulation. 

# 1 Get to know your LIMO
 * Check the [manufacturer's webpage](https://global.agilex.ai/products/limo) and read Sections 1.1-1.6 of the [manual](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md) whilst inspecting the real robot and its components.
 * If you have a mobile phone, try out the remote controller phone app by following the instructions in [Section 1.8](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md#18-instructions-on-operation) of the manual. Try it out and joystick the robot around.

# 2 Remote connection
 * The robot can be programmed directly either by typing on the touch screen (very tedious) or through a remote connection. The robot needs to be connected to the `Robot` wireless network so that it becomes visible in the local network.
 * Remote connection basics.
 * Start the ROS2 container.
 * In the container, launch ROS2 robot drivers by following instructions presented in the [limo_ros2](https://github.com/LCAS/limo_ros2#use-limo_ros2-packages) repository. Build the workspace and bring the robot and camera up only at this time.

# 3 Basic operations
 * Inspection of the robot state by `ros2 topic` and in rviz.
 * Teleoperation.
 * Sending basic commands.
 * Simple control tasks.

# 4 Working with the simulator
 * __Start docker__: On the lab PC, start up the provided container using the [following instructions](https://github.com/LCAS/teaching/wiki/Using-the-Docker-Image#starting-up-your-container). Remember that all of the following steps should be undertaken in the dockerised environment accessible through the browser window (not in the local PC terminal!). 
 * __Start the simulator__: In the dockerised environment, open the terminal and execute the following commands:
```
ros2 launch limo_gazebosim limo_gazebo_diff.launch.py
```
 * __Inspection and control__: In another terminal window open `rviz2` and load the following config file.

 * __Shutdow and cleanup__: At the end of the session, shut down the docker image and, if you store any personal data, clean the home directory by following [these instructions](https://github.com/LCAS/teaching/wiki/Using-the-Docker-Image#after-your-work-shut-everything-down).

# Additional tasks
 * Try out different wheel configurations as described in [Section 1.7](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md#17-mode-switching-method) of the manual.
 * Learn more about the [ROS topics](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html). Whilst the ROS topics will be covered later in the course, this will give you the first glimpse into various types of LIMO messages.
 * Learn how to create a simple ROS2 [publisher node](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) and modify the example such that it sends a single /cmd_vel command to control LIMO. 
 * Explore other built-in functionalities on the real robot by following the manual (e.g. mapping or vision).

# Tasks for pros

If you are proficient with ROS2, have gone through all the above workshop tasks and would like to contribute to the improved quality of our LIMO software, check out the [software improvement tasks](https://github.com/LCAS/CMP9767_LIMO/wiki/Software-Improvements).