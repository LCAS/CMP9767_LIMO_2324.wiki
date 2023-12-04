# Work in progress!

# Task 1 - Mapping
* Launch the simulator with the default environment: `ros2 launch limo_gazebosim limo_gazebo_diff.launch.py`.
* Launch the slam toolbox: `ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true`.
* Run RViz (`rviz2`) and add map visualisation (Add, By topic, /map/Map). Change the fixed frame from _base_link_ to _map_.
* Use the teloperation node to drive the robot around and cover the entire environment to complete the map: `ros2 run teleop_twist_keyboard teleop_twist_keyboard`.
* Save the created map using _map_saver_: `ros2 run nav2_map_server map_saver_cli -f my_map`.
* Inspect the created files including _my_map.yaml_ and _.pgm_. It is a good practice to store these files in the `maps` folder of your development package (e.g. in `uol_cmp9767_tutorial/maps/`). 
* You can now terminate slam_toolbox. To use the newly created map, launch the navigation stack with an additional parameter specifying the map file: `ros2 launch limo_navigation limo_navigation.launch.py map:=my_map.yaml`. Note the performance of the robot localisation component.
 
# Preparations

* You should start working on your assignment this week but the workshop tasks below should help you in developing additional functionality for your individual projects.

* Update the dependecies: `sudo apt-get update` and install today's packages: 
    ```
    sudo apt-get install \
        ros-noetic-gmapping
    ```
The tutorial code is included in the [`uol_cmp9767m_tutorial`](https://github.com/LCAS/CMP9767M/tree/master/uol_cmp9767m_tutorial) folder. If you are unsure about a typical workflow when working with the course material, have a look at this [tutorial](https://github.com/LCAS/CMP9767M/wiki/Working-with-GitHub-repositories).

# Task 2
* Modify the simulation environment by adding new static obstacles and remap the environment again. Note the changes in localisation/navigation quality after the modifications. To achieve this step, you will need to save the simulation environment in Gazebo in addition to your newly created map. To do so, save the world in Gazebo (File/Save World As) to the tutorial folder e.g. `uol_cmp9767m_tutorial/worlds/vineyard_new.world`. Then, you need to manually edit the world file and remove the robot model which was exported together with other parts of the environment. In a text editor, find the line `    <model name='thorvald_001'>` and remove all the lines until the `    </model>` closing tag. To launch the newly created world file, run our simulation with the following option `roslaunch bacchus_gazebo vineyard_demo.launch world:=$(rospack find uol_cmp9767m_tutorial)/worlds/vineyard_new.world`.