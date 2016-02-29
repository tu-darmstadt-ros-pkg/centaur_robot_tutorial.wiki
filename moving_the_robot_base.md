# Teleop

The robot can be moved directly by publishing to the following topics:
* ```cmd_vel``` This goes into the vehicle controller, preempts other motion and is the recommended way for teleoperation of the robot
* ```cmd_vel_raw``` This directly gets applied without any further checks.

# Motion to goal poses

* Goal poses can be published to the ```/move_base/simple_goal``` topic. This can be easily done by providing a NavGoal, provided rviz has been started as described in [Starting Simulation](starting_simulation).