# ARM CONTROLLER NODE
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
* Publishes tf tree for cameras
* Gather resource usage data on camera nodes not controlled by icarus_rover_v2 package
* Monitors these camera nodes for normal operation.

## Theory of Operation
1. Looks up mounting locations from robot_description and existing tf tree.


## Development History
9-Nov-2016 DPG
Created Initial program.