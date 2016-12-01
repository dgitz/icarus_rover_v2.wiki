# CAMERA MANAGER NODE
## Package Info
* No extra packages required.

## Build Info
add_executable(cameramanager_node src/Vision/cameramanager_node.cpp)

target_link_libraries(cameramanager_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} logger resourcemonitor)
## Sample Launch File
[Launch File](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/cameramanager_node.launch)
## Target
Any Device, as many instances as are required.

## Development Branch
ros_dev

## Purpose
Monitors external camera tasks.  Reads process name by config param: "task_param<x>", where <x> starts at 1 and increments for each new process.
 * Reads process resource usage and publishes
 * While process is active reports nominal diagnostic, if process dies reports an error
 * Publishes a periodic heartbeat for each of these external processes.

## Development History
30-Nov-2016
Updated Software and documentation.

9-Nov-2016
Created program