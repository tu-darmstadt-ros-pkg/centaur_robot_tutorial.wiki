There are multiple launch files in the [centaur_demo_gazebo_scenarios](https://github.com/tu-darmstadt-ros-pkg/hector_centaur_demo/tree/master/centaur_demo_gazebo_scenarios) package.

# Starting the robot sim

Any of the launch files there can be used. It is good practice to run a roscore in a separate terminal. Thus, open a terminal and run the core:
```
roscore
```
Afterwards, start any of the available launch files, for instance
```
roslaunch centaur_demo_gazebo_scenarios spawn_complete_thailand_rescue_championship_2012.launch 
```
There is a generic launch file that allows specifying the world to load on the command-line. All world files within the workspace can be used here. This includes those provided of the JVRC competition in the [world folder of the jvrc_task_models package](https://github.com/tu-darmstadt-ros-pkg/JVRC_task_models/tree/catkin). To start the jvcr_r5 world, the following can be used for instance:
```
roslaunch centaur_demo_gazebo_scenarios spawn_complete_with_world.launch world:=worlds/jvrc_r4.world
```
# Starting visualization

A default rviz config is provided in the  [centaur_demo_ui](https://github.com/tu-darmstadt-ros-pkg/hector_centaur_demo/tree/master/centaur_demo_ui) package. You can launch it using
```
roslaunch centaur_demo_ui rviz_default.launch
```