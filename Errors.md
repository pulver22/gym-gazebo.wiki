### Turtlebot environment

* **Compilation**:

If you experience any errors while compiling the repository, please CATKIN_IGNORE few packages using the following commands:
```
cd ~
touch gym-gazebo/gym_gazebo/envs/installation/catkin_ws/src/joystick_drivers/spacenav_node/CATKIN_IGNORE
touch gym-gazebo/gym_gazebo/envs/installation/catkin_ws/src/joystick_drivers/wiimote/CATKIN_IGNORE
touch gym-gazebo/gym_gazebo/envs/installation/catkin_ws/src/kobuki_desktop/kobuki_qtestsuite/CATKIN_IGNORE
```

* **Run-time**:

If you get the following error:
```while processing /home/harish/gym-gazebo/gym_gazebo/envs/installation/catkin_ws/src/turtlebot_simulator/turtlebot_gazebo/launch/includes/kobuki.launch.xml:
Invalid tag: Cannot load command parameter [robot_description]: command [/opt/ros/kinetic/lib/xacro/xacro --inorder '/home/harish/gym-gazebo/gym_gazebo/envs/installation/catkin_ws/src/turtlebot/turtlebot_description/robots/kobuki_hexagons_asus_xtion_pro.urdf.xacro'] returned with code [2].
```
It can easily be resolved by replacing 

```$(find xacro)/xacro --inorder '$(find turtlebot_description)/robots/$(arg base)$(arg stacks)$(arg 3d_sensor).urdf.xacro```

with

```$(find xacro)/xacro.py '$(find turtlebot_description)/robots/$(arg base)$(arg stacks)$(arg 3d_sensor).urdf.xacro```