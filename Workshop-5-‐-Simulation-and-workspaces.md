# Task 1 - Get confidence with the simulator

Depending if you are working on a Lab's machine or on your own computer, you may rely on Docker or a native installation of the software. Please refer to [these instruction](https://github.com/LCAS/CMP9767_LIMO/wiki/Simulator-Setup) if you need to install the simulator on the system you are using.

1. __Start docker__: On the lab PC, start up the provided container using the [following instructions](https://github.com/LCAS/teaching/wiki/Using-the-Docker-Image#starting-up-your-container). Remember that all of the following steps should be undertaken in the dockerised environment accessible through the browser window (not in the local PC terminal!). 

2. __Start the simulator__: In the dockerised environment, open the terminal and execute the following commands:
   ```
   ros2 launch limo_gazebosim limo_gazebo_diff.launch.py
   ```
3. __Inspection and control__: In another terminal window open `rviz2` with the following config file `src/limo_gazebosim/rviz/urdf.rviz`. Things are slightly different for the Kasm simulator ONLY. The correct rviz2 can be launched using the correct description file (the following one works only if working in Docker, please modify it accordingly if working with a native installation) using the command:
   ```
   rviz2 -d /opt/ros/lcas_addons/src/limo_ros2/src/limo_gazebosim/rviz/urdf.rviz
   ```
4. Perform some of the tasks provided in the previous weeks inside the simulator (e.g., visualising sensor data in Rviz, tele-operating the robot, inspecting TF-tree).

5. __Shutdow and cleanup__: At the end of the session, shut down the docker image and, if you store any personal data, clean the home directory by following [these instructions](https://github.com/LCAS/teaching/wiki/Using-the-Docker-Image#after-your-work-shut-everything-down).

# Task 2 - Create a local workspace for developing your code

The following instructions do apply either if you are developing a solution on a PC and you are interfacing with the simulator, or if you are controlling the real LIMO robot.

1. Basically, follow https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html 
 * e.g. create a directory `cmp9767_ws` as the root of your workspace. Usually, this is located in the `home` directory of your system
    ```bash
    mkdir -p $HOME/cmp9767_ws/src
    ```
2. Optional (only if you feel confident enough in ROS, not essential):
  * Discuss the dependencies you may need and consider
  * Complete the `package.xml` with your own information,
3. decide on a name for your repository and create it to keep all your work in it (e.g, `cmp9767_code`) - you may want to follow the [official instructions](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html).
    ```bash
    cd $HOME/cmp9767_ws/src
    mkdir cmp9767_code
    cd cmp9767_code
    ```
4. add your own package(s) to the repository and keep track of *all* developments there. Only add your implementation to your source code repository (what is under `src/` in your workspace)
    ```bash
    ros2 pkg create --build-type ament_python <package_name>
    ```
  * you may want to include here the `tflistener` or the `mover` script, or even the script you wrote as part of Workshop 2

  **Always Please make sure you keep this implementation safe (i.e. commit it to GitHub) - to help you in that, look at [useful resources](https://github.com/LCAS/CMP9767_LIMO/wiki/Useful-Resources#software-engineering--version-control-system-git)  if you don't know git workflows**

5. At the end of the session, if you stored any personal data on the robot, clean the home directory by following [these instructions](https://github.com/LCAS/teaching/wiki/Using-the-Docker-Image#after-your-work-shut-everything-down) after stopping the docker container. Alternatively, you can manually remove the workspace folder:
    ```bash
    rm -r $HOME/cmp9767_ws
    ```

# Task 3 (option) - Start moving the robot autonomously

For this task, you are required to work in simulation for the time being.

1. Launch the simulation in the same way you did for Task #1.

2. Launche the navigation stack by invoking the following command
   ```bash
   ros2 launch limo_navigation limo_navigation.launch.py  
   ```
3. Notice how obstacles got inflated by a safety area which is not traversable by the robot. You can read more about it [here](http://wiki.ros.org/costmap_2d).

4. Try to send a robot goal by using the `2D Goal Pose` button in the top bar in Rviz. A green arrow will appear at the point where you click on your mouse, and releasing the click the new goal will be sent to the robot.

5. Appreciate how your robot will never traverse the inflated area.

6. Inspect the tf_tree to see how it changed since the previous workshops, and inspect any new topics you may see in console.