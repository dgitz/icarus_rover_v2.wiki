# TF HELPER NODE
Node currently in active development.

## Package Info
Add Build/Run dependencies for package: tf

## Build Info
> add_executable(tfhelper_node src/Dynamics/tfhelper_node.cpp)
> target_link_libraries(tfhelper_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} logger resourcemonitor)

## Sample Launch File
[Launch File](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/tfhelper_node.launch)

## Target
* Any Module, Only 1 instance of this should be run on a Robot.

## Development Branch
ros_dev

## Purpose
1. Subscribe to all Joint topics and publish JointStates (Used by [robot_state_publisher node](http://wiki.ros.org/robot_state_publisher))

## Theory of Operation



## Development History
9-Nov-2016 DPG
Created Initial program.