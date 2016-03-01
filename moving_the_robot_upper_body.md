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

M