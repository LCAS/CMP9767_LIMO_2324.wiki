# Environment
The basic assignment setup includes our LIMO robot with a [driving arena](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20Simulation%20Table%20Manual.pdf). Due to space restrictions in our teaching labs, we will use half of the arena (parts 1-8) only. There are additional 6 rectangular obstacles placed in the environment. This setup is also implemented in simulation (see these [instructions](https://github.com/LCAS/CMP9767_LIMO/wiki/Workshop-5-%E2%80%90-Simulation-and-workspaces) for more details). There are two variants of the environment: one with simple and visually distinct potholes (left image) and the other with a more realistic pothole appearance (right image).

<img src="https://github.com/LCAS/CMP9767_LIMO/blob/main/wiki/images/potholes/potholes_simple_screenshot.png" width="300"/>
<img src="https://github.com/LCAS/CMP9767_LIMO/blob/main/wiki/images/potholes/potholes_screenshot.png" width="300"/>

These new environments can be used with our simulation setup as follows:
```
ros2 launch limo_gazebosim limo_gazebo_diff.launch.py world:=src/limo_gazebosim/worlds/potholes_simple.world
```
The realistic map is called `potholes.world`. If you run the simulation from the docker image you will need to provide the full path to the world which is located at `/opt/ros/lcas_addons/src/limo_ros2/src/limo_gazebosim/worlds/potholes_simple.world`.

