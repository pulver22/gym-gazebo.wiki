After installing successfully the repository, try the following commands to be sure everything works as expected.

* **Run example for qlearn:**

_terminal 1_
```
cd gym-gazebo/gym_gazebo/envs/installation/
bash turtlebot_setup.bash
```
_terminal 2_
```
cd
cd gym-gazebo/examples/turtlebot
python circuit_turtlebot_lidar_qlearn.py
```


* **Run example for dqn:**

_terminal 1_
```
cd gym-gazebo/gym_gazebo/envs/installation/
bash turtlebot_nn_setup.bash
```
_terminal 2_
```
cd
cd gym-gazebo/examples/turtlebot
python circuit_turtlebot_lidar_qlearn.py
```