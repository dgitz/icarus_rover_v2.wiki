# TOPICREMAPPER NODE
## Package Info
No additional info required in package.xml file.

## Build Info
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
[Launch File](https://github.com/dgitz/icarus_rover_v2/blob/ros_dev/src/Communication/sample_launch/topicremapper_node.launch)

### Common Launch Parameters
 *  'loop_rate': Cycle rate of Medium Rate Code, in Hz.  Fast and VeryFast Rate Codes are multiplied by 10 and 100 respectively, while Slow and VerySlow Rate Codes are divided by 10 and 100 respectively. Default is 50.  
 * 'verbosity_level': Mininum logger level to report.  Possible Options are:
  'DEBUG,INFO,NOTICE,WARN,ERROR,FATAL'.  Default Value is: DEBUG
 * 'require_pps_to_start': Not currently supported.

### Unique Launch Parameters
None

## Topic Map Configuration
[Sample TopicMap.xml file](https://github.com/dgitz/icarus_rover_v2/blob/ros_dev/sample_config/TopicMap.xml)
The TopicMap.xml file lists all the different Topic maps that are desired.  
A TopicMap consists of an InputChannel and an OutputChannel.  Each Channel requires a Topic and a Topic Type.  Additionally each Channel requires unique configuration items.  For the InputChannel these are:
* Common Parameters:
  * Index: Array Index of value, starting at 0
* sensor_msgs/Joy
  * Name: axis
    * MinValue: The Minimum Value this can take.  For "axis", the default is -1.0
    * MaxValue: The Maximum Value this can take.  For "axis", the default is 1.0
  * button

And for the OutputChannel:
* Common Parameters:
  * BoardID: The ID of the ArduinoBoard that is connected to the module specified in the OutputChannel Topic.
  * ShieldID: The ID of the Shield connected to this ArduinoBoard
  * PinNumber: The Pin Number on this Shield.  
  * Function: The Pin Function.
* icarus_rover_v2/pin
  * PWMOutput
    * MaxValue: The Maximum value the output will be scaled to.
    * MinValue: The Minimum value the output will be scaled to.
    * NeutralValue: The Neutral Value the output will be scaled to, and what the output will be when it is within the deadband.
    * Deadband: A percentage of the output value, centered on the NeutralValue.
  * PWMOutput-NonActuator
    * Configuration for this is identical to PWMOutput, but the output will be used even when the Robot is in the DISARMED state.
  * DigitalOutput
  * DigitalOutput-NonActuator

## Target
* ComputeModule or ControlModule, run 1 instance per robot.

## Development Branch
ros_dev

## Purpose
1. Maps topics from sensor_msgs/Joy to icarus_rover_v2/pin

## Theory of Operation
1. Reads all TopicMaps from /home/robot/config/TopicMap.xml
1. Creates all ros Publishers, Subscribers and initializes all Callbacks for each relevant Topic.
1. While Running, listens to the different InputChannels.  When an InputChannel is received, scales the input value to match the requested Output scaling and publishes to the OutputChannel Topic.

## Development History
2-Jan-2017 DPG
Updated documentation.