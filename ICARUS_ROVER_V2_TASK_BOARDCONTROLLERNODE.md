# BOARDCONTROLLER NODE
## Package Info
No additional info required in package.xml file.

## Build Info

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

add_library(logger util/logger.cpp)
add_library(serialmessage util/serialmessage.cpp)
add_library(resourcemonitor util/resourcemonitor.cpp)
add_library(boardcontroller_node_process src/Board/boardcontroller_node_process.cpp)

add_executable(boardcontroller_node src/Board/boardcontroller_node.cpp)
target_link_libraries(boardcontroller_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} boardcontroller_node_process logger serialmessage resourcemonitor)
catkin_add_gtest(test_boardcontroller_node_process src/Board/unit_tests/test_boardcontroller_node_process.cpp)
```

## Sample Launch File
[Launch File](https://github.com/dgitz/icarus_rover_v2/blob/ros_dev/src/Control/sample_launch/command_node.launch)

### Common Launch Parameters
 *  'loop_rate': Cycle rate of Medium Rate Code, in Hz.  Fast and VeryFast Rate Codes are multiplied by 10 and 100 respectively, while Slow and VerySlow Rate Codes are divided by 10 and 100 respectively. Default is 50.  
 * 'verbosity_level': Mininum logger level to report.  Possible Options are:
  'DEBUG,INFO,NOTICE,WARN,ERROR,FATAL'.  Default Value is: DEBUG
 * 'require_pps_to_start': Not currently supported.

### Unique Launch Parameters
 * 'ready_to_arm_topicx': Topics of type std_msgs::Bool.  As many of these as desired can be entered here, with x starting at 1 and incrementing for each additional topic.
 * 'user_armcommand_topic': Topic of type: std_msgs::UInt8.  Topic to listen to to control Arm/Disarm state. 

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