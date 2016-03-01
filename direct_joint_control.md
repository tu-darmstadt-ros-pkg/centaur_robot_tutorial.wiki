[ros_control](http://wiki.ros.org/ros_control) is used for controlling most joints of the robot system. As we run simulation, the [gazebo_ros_control](https://github.com/ros-simulation/gazebo_ros_pkgs) plugin makes the necessary interfaces available in simulation. Joint trajectory controllers are used for the different joint groups on the robot. Commands can be sent as described on the [JointTrajectoryControllers](http://wiki.ros.org/joint_trajectory_controller) wiki page.

# Using the rqt JointTrajectoryController GUI

Run
```
rosrun rqt_joint_trajectory_controller rqt_joint_trajectory_controller 
```
You can now select a controller from the list. By pressing the red button, command mode is entered and commands can be sent to the controller. Note that this approach uses the command interface as described on the wiki and not the Action interface.

If you selected the head controller, you can watch the command being sent to the controller by running
```
rostopic echo /thor_mang/head_traj_controller/command
```
in another terminal. The same works analogously for the other appendage controllers. Running
```
rostopic list | grep command
```
will show available command topics.
