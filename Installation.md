## IMPORTANT: The code contained in this repository works only FOR PYTHON 2.

* Install ROS Kinetic Dependencies:
```
sudo pip install rospkg catkin_pkg

sudo apt-get install python-pyqt4

sudo apt-get install \
cmake gcc g++ qt4-qmake libqt4-dev \
libusb-dev libftdi-dev \
python-defusedxml python-vcstool \
ros-kinetic-octomap-msgs        \
ros-kinetic-joy                 \
ros-kinetic-geodesy             \
ros-kinetic-octomap-ros         \
ros-kinetic-control-toolbox     \
ros-kinetic-pluginlib	       \
ros-kinetic-trajectory-msgs     \
ros-kinetic-control-msgs	       \
ros-kinetic-std-srvs 	       \
ros-kinetic-nodelet	       \
ros-kinetic-urdf		       \
ros-kinetic-rviz		       \
ros-kinetic-kdl-conversions     \
ros-kinetic-eigen-conversions   \
ros-kinetic-tf2-sensor-msgs     \
ros-kinetic-pcl-ros \
ros-kinetic-navigation
```


*  Install Python Packages:
```
sudo pip install gym
sudo apt-get install python-skimage
sudo pip install h5py
pip install tensorflow-gpu (if you have a gpu if not then just pip install tensorflow) 
sudo pip install keras
```




* Install Sophus:
```cd
git clone https://github.com/stonier/sophus -b release/0.9.1-kinetic
cd sophus
mkdir build
cd build
cmake ..
make
sudo make install  
echo "## Sophus installed ##\n"
```



* Install gym-gazebo
```
cd
git clone https://github.com/erlerobot/gym-gazebo
cd gym-gazebo
sudo pip install -e .
```

* Before running bash files:]

Open gym-gazebo/gym_gazebo/envs/installation/gazebo.repos and change/add the following (if not like in the current wikipage) :
```
  ar_track_alvar:
    type: git
    url: https://github.com/sniekum/ar_track_alvar
    version: kinetic-devel
  ecl_core:
    type: git
    url: https://github.com/stonier/ecl_core
    version: release/0.61-indigo-kinetic
  ecl_lite:
    type: git
    url: https://github.com/stonier/ecl_lite
    version: release/0.61-indigo-kinetic
  ecl_navigation:
    type: git
    url: https://github.com/stonier/ecl_navigation
    version: devel
  ecl_tools:
    type: git
    url: https://github.com/stonier/ecl_tools
    version: release/0.61-indigo-kinetic
  vision_opencv:
    type: git
    url: https://github.com/ros-perception/vision_opencv
    version: kinetic
  mav_comm:
   type: git
   url: https://github.com/ethz-asl/mav_comm.git
   version: master
```

* In a terminal:
```
sudo apt-get install libbluetooth-dev 
```


* Run bash files:
```
cd gym-gazebo/gym_gazebo/envs/installation
bash setup_kinetic.bash
```
