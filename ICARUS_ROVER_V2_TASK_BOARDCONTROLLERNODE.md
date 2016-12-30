# BOARDCONTROLLER NODE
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
[Launch File](https://github.com/dgitz/icarus_rover_v2/blob/ros_dev/src/Board/sample_launch/boardcontroller_node.launch)

### Common Launch Parameters
 *  'loop_rate': Cycle rate of Medium Rate Code, in Hz.  Fast and VeryFast Rate Codes are multiplied by 10 and 100 respectively, while Slow and VerySlow Rate Codes are divided by 10 and 100 respectively. Default is 50.  
 * 'verbosity_level': Mininum logger level to report.  Possible Options are:
  'DEBUG,INFO,NOTICE,WARN,ERROR,FATAL'.  Default Value is: DEBUG
 * 'require_pps_to_start': Not currently supported.

### Unique Launch Parameters
None

## Target
* ComputeModule or ControlModule, run 1 instance per Module with at least 1 connected [ArduinoBoard](https://github.com/dgitz/arduino_board/wiki).

## Development Branch
ros_dev

## Purpose
1. Communicates with connected ArduinoBoards.  

## Theory of Operation
### Initialization
1. The node will read all currently available /dev/tty* and /dev/ttyUSB ports and start a thread for each port.  If the port sends a Serial message encoded appropriately (link?) (implying that a valid ArduinBoard is connected to this port), a new boardprocess will be started.  If the port doesn't send this message after 5 seconds, the port will be closed and the thread stopped.  As such, multiple ArduinoBoards can be connected to this Module and a new boardprocess will be created for each one.
1. The node and each boardprocess/ArduinoBoard will run their state machine logic to configure the ArduinoBoard.  When the initialization process is complete for all connected ArduinoBoards, the Node will change its state to RUNNING and ready_to_arm to true.

## Development History
31-Dec-2016 DPG
Updated documentation.