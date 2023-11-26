# Create a package with a node for OpenCV applications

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
* Add a new node file from the existing example file to the package folder.
```
cd opencv_test/opencv_test
wget https://raw.githubusercontent.com/LCAS/CMP9767_LIMO/main/uol_cmp9767_tutorial/uol_cmp9767_tutorial/opencv_test.py
```
Then add the node to the `setup.py` file which will make it visible within the package.
```
    entry_points={
        'console_scripts': [
            'opencv_test = opencv_test.opencv_test:main'
        ],
    },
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

# Working with a new GitHub repository
* Create a new, empty repository on GitHub webpage. Add README, LICENCE and .gitignore files.
* On the LIMO docker, create your own ros2 workspace
```
cd /workspaces/
sudo mkdir my_ros2_ws
sudo chown ros:ros my_ros2_ws
cd my_ros2_ws
mkdir src
cd src
git clone link_to_your_repository.git
```
* Make an example change in your local repository. First, re-open the local repository in VSCode, add some text to the README file and then click on the Source Control tab in VSC (Ctrl+Shift+G). Stage all changes and then make a new commit. If this is your first time with git, you will also need to setup your user name details. In the terminal type:
```
git config --global user.name "your_name"
git config --global user.email "your_email"
```
* After the local commit, sync changes with the remote repository. If you check your repository through GitHub pages, you should see it there.
* You can now add packages and files to the repository after each session and keep that code up to date. 
* If you return back to coding in this local repository, first pull any changes from the remote repository by issuing `git pull` or sync button in VSC.



