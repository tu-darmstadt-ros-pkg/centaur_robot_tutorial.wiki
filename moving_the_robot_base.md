# Teleop

The robot can be moved directly by publishing to the following topics:
* ```cmd_vel``` This goes into the vehicle controller, preempts other motion and is the recommended way for teleoperation of the robot
* ```cmd_vel_raw``` This directly gets applied without any further checks.

# Motion to goal poses

Goal poses can be published to the ```/move_base/simple_goal``` topic. This can be easily done by providing a NavGoal from within rviz, provided rviz has been started as described in [Starting Simulation](starting_simulation).
It should be noted the a (heavily) modified version of move_base (renamed to hector_move_base) in [hector_move_base_navigation](https://github.com/tu-darmstadt-ros-pkg/hector_move_base_navigation) is used. The ROS API differs from standard move_base.

# Triggering autonomous exploration

Autonomous exploration can be triggered by publishing to the appropriate topic. The below command can be published to do so:
```
rostopic pub /move_base/explore hector_move_base_msgs/MoveBaseActionExplore "header:
  seq: 0
  stamp:
    secs: 0
    nsecs: 0
  frame_id: ''
goal_id:
  stamp:
    secs: 0
    nsecs: 1
  id: 'test'
goal:
  speed: 0.2" 
```