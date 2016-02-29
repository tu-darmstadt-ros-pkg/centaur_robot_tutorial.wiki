There are multiple launch files in the [centaur_demo_gazebo_scenarios](https://github.com/tu-darmstadt-ros-pkg/hector_centaur_demo/tree/master/centaur_demo_gazebo_scenarios) package.

# Starting the robot sim

Any of the launch files there can be used. It is good practice to run a roscore in a separate terminal. Thus, open a terminal and run the core:
```
roscore
```
Afterwards, start any of the available launch files, for instance
```
roslaunch hector_nist_arena_worlds thailand_robot_championship_2012_default.launch
```

# Starting visualization

A default rviz config is provided in the  [centaur_demo_ui](https://github.com/tu-darmstadt-ros-pkg/hector_centaur_demo/tree/master/centaur_demo_ui) package. You can launch it using
```
roslaunch centaur_demo_ui rviz_default.launch
```