# IO NODE
## Package Info
No additional info required in package.xml file.

## Build Info
> add_library(logger util/logger.cpp)

> add_library(resourcemonitor util/resourcemonitor.cpp)

> add_library(io_node_process src/Control/io_node_process.cpp)

> add_executable(io_nodesrc/Control/io_node.cpp)

> target_link_libraries(io_node${catkin_LIBRARIES} ${Boost_LIBRARIES} ${roscpp_LIBRARIES} io_node_process logger resourcemonitor)

## Sample Launch File
[Launch File](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/io_node.launch)

## Target
* Compute or Control Module, run 1 instance per Module

## Development Branch
ros_dev

## Purpose
1. Provides an interface to GPIO pins that are native to the different Modules.

## Theory of Operation
1. The Node listens to the /device topic that is published for the Module that it is being run on.
1. The Node attempts to configure each pin that published in the device topic.  
1. The Node creates a Publisher for DigitalInput pins and a Subscriber to any DigitalOutput pins.

The list of currently supported Modules is:

1. ControlModule (i.e. Raspberry Pi)
  * For the ControlModule, the maximum update of the on-board GPIO pins (using the Linux filesystem method for writing/reading pins) is approximately 3 kHz.

## Development History
15-Nov-2016 DPG
Created program and documentation.