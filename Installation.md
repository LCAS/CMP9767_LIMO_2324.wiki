# Installation on own PC
 * [Ubuntu 22.043 LTS](https://releases.ubuntu.com/jammy/)
   * update all software and perform the following steps

```
sudo apt install software-properties-common
sudo add-apt-repository universe

sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt update && sudo apt upgrade
```

 * [LIMO ROS2 package](https://github.com/LCAS/limo_ros2) based on [docker](https://github.com/LCAS/limo_ros2/blob/humble/.devcontainer/Dockerfile) 
   * Set up user account \
     `useradd -ms /bin/bash ros && sudo echo "ros:ros" | chpasswd && sudo adduser ros` \
     `sudo adduser ros video`
   * install dependencies
```
sudo apt-get install -qq -y --no-install-recommends build-essential cmake git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev libglvnd0 libglx0 libegl1 libxext6 libx11-6 curl libusb-1.0* udev apt-transport-https ca-certificates swig python3-pip ros-humble-rmw-cyclonedds-cpp ros-humble-ros-base ros-humble-rviz2* ros-humble-cartographer* ros-humble-nav* ros-humble-teleop-twist-keyboard ros-humble-joint-state-publisher* ros-humble-robot-state-publisher* ros-humble-xacro ros-humble-imu-tools libgflags-dev nlohmann-json3-dev ros-humble-image-* python3-colcon-common-extensions
```

```
git clone https://github.com/YDLIDAR/YDLidar-SDK.git &&\
    mkdir -p YDLidar-SDK/build && \
    cd YDLidar-SDK/build &&\
    cmake ..&&\
    make &&\
    sudo make install &&\
    cd .. &&\
    pip install . &&\
    cd .. && rm -rf YDLidar-SDK 

wget -c https://github.com/google/glog/archive/refs/tags/v0.6.0.tar.gz  -O glog-0.6.0.tar.gz &&\
    tar -xzvf glog-0.6.0.tar.gz &&\
    cd glog-0.6.0 &&\
    mkdir build && cd build &&\
    cmake .. && make -j4 &&\
    sudo make install &&\
    sudo ldconfig &&\
    cd ../.. && rm -rf glog-*

wget -c https://github.com/Neargye/magic_enum/archive/refs/tags/v0.8.0.tar.gz -O  magic_enum-0.8.0.tar.gz &&\
    tar -xzvf magic_enum-0.8.0.tar.gz &&\
    cd magic_enum-0.8.0 &&\
    mkdir build && cd build &&\
    cmake .. && make -j4 &&\
    sudo make install &&\
    sudo ldconfig &&\
    cd ../.. && rm -rf magic_enum*

git clone https://github.com/libuvc/libuvc.git &&\
    cd libuvc &&\
    mkdir build && cd build &&\
    cmake .. && make -j4 &&\
    sudo make install &&\
    sudo ldconfig  &&\
    cd ../.. && rm -rf libuvc*
```
