# COMMAND NODE
## Package Info
No additional info required in package.xml file.

## Build Info
> add_library(logger util/logger.cpp)

> add_library(resourcemonitor util/resourcemonitor.cpp)

> add_executable(command_node src/Control/command_node.cpp)

> target_link_libraries(command_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} ${roscpp_LIBRARIES} logger resourcemonitor)

## Sample Launch File
[Launch File](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/command_node.launch)

## Target
* Compute Module, run 1 instance per Robot

## Development Branch
ros_dev

## Purpose
1. Publishes Robot Commands.  

## Theory of Operation
### Command
The Command Node publishes to the /command topic, which every other node listens to.  The following Commands are defined:

#### Arm/Disarm
The Command to Arm/Disarm originates from the command_node.  The node listens to other topics with the name ready_to_arm.  

#### Diagnostic
The Command to run Diagnostics consists of 4 Levels:
 * Level 1:  Each Node will check to make sure it is still alive and publish with a Diagnostic with an appropriate Level (A pass would be INFO).
 * Level 2:  Each Node will check different variables of interest.  When the check is complete, the Node will publish a diagnostic with an appropriate Level (lowest would be NOTICE for a pass).
 * Level 3:  Each Node that has any kind of state machine logic will run the state machine's unit tests and publish a diagnostic, with an appropriate Level (lowest would be NOTICE for a pass).
 * Level 4:  Not Currently supported.

When the Node publishes a diagnostic message, if the diagnostic passes the Diagnostic Message should be DIAGNOSTIC_PASSED and if it failed should be DIAGNOSTIC_FAILED.

## Development History
11-Nov-2016 DPG
Updated documentation.