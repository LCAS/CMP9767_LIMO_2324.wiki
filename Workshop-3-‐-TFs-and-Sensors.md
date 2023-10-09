# Task 0: Update system

* no update should be necessary, but check back on [last week's instructions](https://github.com/LCAS/CMP9767_LIMO/wiki/Workshop-1-%E2%80%90-Introduction) to ensure you have the working system: 
* __ALSO, THIS WEEK IS A GOOD TIME TO CATCH UP WITH PREVIOUS WEEKS IF YOU STILL HAVE TO!__

# Task 1: Sensors (fairly quick, no more than 15 minutes on this!)

* Try the simulation environment (You will know how to start it, right?) or the real robot
* find Rviz
  * explore the different sensors (e.g., camera, LiDAR, IMU) in greater details. Find out what type of data they are and on which topics they publish.
  * find a way to visualise the `tf` tree (discuss with your student peers)
* make the robot move again and watch the output of the different sensors. 

# Task 2: TF tree and sensing

1. Display the *tf tree* of the LIMO robot (`ros2 run rqt_tf_tree rqt_tf_tree`), explain what a *frame* is (http://wiki.ros.org/tf might help, as might this [scientific paper](http://wiki.ros.org/Papers/TePRA2013_Foote?action=AttachFile&do=view&target=TePRA2013_Foote.pdf))
1. find a way to display the position of the robot's camera (which frame does it have?) in global (`/odom`) coordinates
    * you may either implement Python code, following the [TranformListener example](https://docs.ros.org/en/humble/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Listener-Py.html) or the given [`tf_listener.py`](https://github.com/LCAS/CMP9767_LIMO/blob/main/uol_cmp9767_tutorial/uol_cmp9767_tutorial/tf_listener.py), or
    * figure out how to use a command-line tool: `ros2 run tf2_tools tf_echo`
1. Based on the given [`tf_listener.py`](https://github.com/LCAS/CMP9767_LIMO/blob/main/uol_cmp9767_tutorial/uol_cmp9767_tutorial/tf_listener.py) and on last week's [`mover.py`](https://github.com/LCAS/CMP9767_LIMO/blob/main/uol_cmp9767_tutorial/uol_cmp9767_tutorial/mover.py), devise your own Python code. Create a publisher that publishes `geometry_msgs/PoseStamped` messages at the position of the *closest* laser scan reading and displays this pose in Rviz. Some useful pointers:
    * First, answer which frame the laser scans are in!
    * If you wonder how to get from `ranges` to coordinates, the community is never far away: https://answers.ros.org/question/304562/x-y-and-z-coordinates-in-laserscan/
    * (*optional*) For the fun of it, transform the `PoseStamped` from the robot that perceived it, into the `base_link` of the other robot and print on the screen.