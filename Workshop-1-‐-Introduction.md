The goal of this workshop is to make you familiar with the LIMO robot platform which will be used throughout all remaining workshop sessions. This includes the robot's components and functionality, tools for remote operation, software development and simulation. We are going to use Visual Studio Code environment which will serve as a development platform but also enable remote interaction with the robot. It is a fairly intuitive environment but you might want to refer to some [Getting Started](https://code.visualstudio.com/docs) notes before you start.

# 1 Get to know your LIMO
 * Check the [manufacturer's webpage](https://global.agilex.ai/products/limo) and read Sections 1.1-1.6 of the [manual](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md) whilst inspecting the real robot and its components.
 * If you have a mobile phone, try out the remote controller phone app by following the instructions in [Section 1.8](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20user%20manual(EN).md#18-instructions-on-operation) of the manual. Try it out and joystick the robot around in different configurations (differential and Ackerman drives). Switch back to the differential drive at the end (orange lights).

# 2 Remote connection
  ## IP address
  The robot is connected wirelessly to the lab network (if it is not please ask a member of staff for details). To establish a connection with your LIMO, we need to find out its IP address. Check if the touchpad keyboard is enabled and if not, select `Show Onboard` from a small four-square icon on the Desktop's top bar. Open the terminal and type `ip a`. Note the `inet` address associated with the `eth0` device. Note this IP address down. You will need to repeat that procedure at the start of each session.

  ## VNC server setup (needed once)
  Find out from a member of staff if your robot is not yet configured for the remote connection. If it is not then perform the following steps:
  * Search for the Startup Applications tool and add the vino VNC server to the start-up programmes: `Name: vino`, `Command: /usr/lib/vino/vino-server`, `Comment: start VNC server`. Save and close.
  * Set the following options in a terminal window:
  ```
  gsettings set org.gnome.Vino prompt-enabled false
  gsettings set org.gnome.Vino authentication-methods '[]'
  gsettings set org.gnome.Vino require-encryption false
  ``` 
  * Reboot the robot by issuing the `reboot` command in the terminal.

  ## Visual Studio Code 
  * Remote VNC connection: Open the VSC on the lab PC and head to the VNC tab (install the `vnc-extension` in the Extensions tab if required). Add the robot's IP as a sever address and connect. You should now see the robot's desktop and be able to interact with the robot remotely by typing and using the mouse on your PC!

# 3 Build the container.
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
