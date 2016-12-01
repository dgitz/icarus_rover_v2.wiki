# DIAGNOSTIC NODE
## Package Info

## Build Info
> add_executable(diagnostic_node src/Diagnostics/diagnostic_node.cpp)
> target_link_libraries(diagnostic_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} logger)

## Sample Launch File
[Launch File](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/diagnostic_node.launch)

## Target
Any device, 1 instance per robot.

## Development Branch
ros_dev

## Purpose
* Reads icarus_rover_v2::resource for all tasks.
* Reads icarus_rover_v2::heartbeat for all tasks.  If a heartbeat times out, publishes an icarus_rover_v2::command to topic /command to stop movement.
* Reads free resources available on device.

## Development History