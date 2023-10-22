Work in progress!

# Environment
The basic assignment setup includes our LIMO robot with a [driving arena](https://github.com/agilexrobotics/limo-doc/blob/master/Limo%20Simulation%20Table%20Manual.pdf). Due to space restrictions in our teaching labs, we will use half of the arena (parts 1-8) only. This setup is also implemented in simulation (see these [instructions](https://github.com/LCAS/CMP9767_LIMO/wiki/Workshop-5-%E2%80%90-Simulation-and-workspaces) for details) and can be launched by providing an alternative Gazebo world file as follows:
```
ros2 launch limo_gazebosim limo_gazebo_diff.launch.py world:=src/limo_gazebosim/worlds/simulation_table_small.world
```
If you run the simulation from the docker image you will need to provide the full path to the world which is located at `/opt/ros/lcas_addons/src/limo_ros2/src/limo_gazebosim/worlds/simulation_table_small.world`.

