For motion planning, the [MoveIt!](http://moveit.ros.org/) motion planning framework is used. Basics functionality can be accessed in multiple ways. Some of those are briefly introduced here.

# Rviz Motion Planning plugin

After starting rviz as described in you can add the ```MotionPlanning``` plugin. After it loaded, this can be used to plan collision free robot motions. Some important pointers:
* On the rviz Display pane to the left multiple options can be selected for the Motion Planning display.
* Select the appendage group of your choice in the ```Planning Request``` sub-option before trying to plan. The most important ones are
 * ```l_arm_group```
 * ```r_arm_group```
 * ```both_arms_with_torso_group```
 * ```torso_group```
* You can move the arm around based on the interactive marker in the 3D view. Note you should probably switch off ```Query Start State``` in the pane on the left as you otherwise might accidentally move the planning start state (visualized in green) instead of the goal state (visualized in orange).
* After you moved the robot into a new configuration you can press the ```Plan and Execute``` button to compute a plan and execute it.
* Instead of using the interactive marker, you can also select pre-defined configurations for some appendage groups by using the drop-down box in the lower left.

# MoveIt! Commander

MoveIt! commander is a Python based interface to MoveIt! that provides a direct command line interpreter. It can be run using
```
rosrun moveit_commander moveit_commander_cmdline.py
```
The interpreter should show up. Type ```help``` to see a basic overview of what commands are available. It should be pretty straightforward to figure out how to use the system. For instance, for moving the right arm to a random configuration, these commands are sufficient:
```
use r_arm_group
go rand
```
To move to a predefined pose:
```
use both_arms_with_torso_group
go torso_and_arms_right
```
An example of how to use the Python API from within a rospy ROS node is described here: [Move Group Interface/Python API](http://docs.ros.org/hydro/api/pr2_moveit_tutorials/html/planning/scripts/doc/move_group_python_interface_tutorial.html). The code from this tutorial has been modified and copied to the [centaur_demo_python_moveit](https://github.com/tu-darmstadt-ros-pkg/hector_centaur_demo/blob/master/centaur_demo_python_moveit/) package (see [move_group_interface_tutorial.py](https://github.com/tu-darmstadt-ros-pkg/hector_centaur_demo/blob/master/centaur_demo_python_moveit/scripts/move_group_interface_tutorial.py)), making it available for modification and experimentation. After spawning the robot, run it via
```
rosrun centaur_demo_python_moveit move_group_interface_tutorial.py
```

# MoveIt! Setup Assistant

The setup assistant can be used to review the MoveIt! config and for instance add additional pre-defined arm configurations. See [MoveIt! Setup Assistant Tutorial](http://docs.ros.org/hydro/api/moveit_setup_assistant/html/doc/tutorial.html)

# Team ViGIR Move Group Additions

Within the scope of the DRC, at [Team ViGIR](http://www.teamvigir.org/) a extended move_group interface was developed that allows for a wider range of motion planning commands. This move_group plugin named ```move_group/MoveGroupManipulationAction``` (from https://github.com/team-vigir/vigir_manipulation_planning) is loaded in parallel to the standard ```move_group/MoveGroupMoveAction``` plugin in the [centaur move_group config](https://github.com/tu-darmstadt-ros-pkg/hector_centaur/blob/master/hector_centaur_moveit_config/launch/move_group.launch#L60).

The Action-based interface provided by [vigir_planning_msgs/Move.action](https://github.com/team-vigir/vigir_planning_msgs/blob/master/action/Move.action) mirrors the standard one, but allows for more comprehensive specification of planning goals through the [vigir_planning_msgs/ExtendedPlanningOptions](https://github.com/team-vigir/vigir_planning_msgs/blob/master/msg/ExtendedPlanningOptions.msg) that are part of the Action Request.