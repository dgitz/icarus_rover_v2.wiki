# MASTER NODE
## Package Info
Add Build/Run dependencies for package: tinyxml

## Build Info
> add_library(logger util/logger.cpp)

> add_library(resourcemonitor util/resourcemonitor.cpp)

> add_executable(master_node src/Control/master_node.cpp)

> target_link_libraries(master_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} ${TinyXML_LIBRARIES} ${roscpp_LIBRARIES} logger resourcemonitor)

## Sample Launch File
[Launch File](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/master_node.launch)

## Target
* Any Device, 1 instance per device.

## Development Branch
ros_dev

## Purpose
 * Publishes device info for all devices connected to Node.
 * Publishes amount of free RAM and idle CPU% to device/resource_available topic
## Development History