# Task 1 - Adaptive Monte Carlo Localization (AMCL)

1. Install the visualization marker for the localization particles:
   
   `sudo apt install ros-humble-nav2-rviz-plugins`

1. Run our simulation environment:
   
   `ros2 launch limo_navigation limo_navigation.launch.py`. 

1. After that, run the navigation capabilities for our LIMO robot:
   
   `ros2 launch limo_navigation limo_navigation.launch.py` 

1. In `rviz` add the following visualisation: `ParticeCloud`. Don't forget to change the `Topic` to `\particle_cloud`, the `Min Arrow Length` to `0.1`so to be able to see the particles.

1. Now, teleoperate the robot (e.g. by using 2D Nav Goal in rviz as described in [Workshop 7](https://github.com/LCAS/CMP9767_LIMO/wiki/Workshop-6-%E2%80%90-Navigation#task-1---start-moving-the-robot-autonomously) or by using keyboard `ros2 run teleop_twist_keyboard teleop_twist_keyboard`) and note the behaviour of the amcl particles together with localisation quality. If your robot gets lost, you can call `ros2 service call /reinitialize_global_localization std_srvs/srv/Empty` to re-initialise all particles uniformly over the map. 

The quality of AMCL estimation heavily depends on the initial pose estimate - try out different "guesses" which should be close, medium and far from the actual location and see how these affect the quality of estimation and its convergence. 
  * This can be done by modifying the parameters set in `limo_navigation/params/nav2_params.yaml`

Try out other critical parameters of the amcl node (number of particles (min, max), resample interval) and observe the difference in the results. 

