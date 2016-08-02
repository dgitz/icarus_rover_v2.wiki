# NETWORK TRANSCEIVER NODE
## Package Info
* No extra packages required.

## Build Info
> add_executable(network_transceiver_node src/Communication/network_transceiver_node.cpp)

> target_link_libraries(network_transceiver_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} logger udpmessage)

## Sample Launch File
[Launch File](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/network_transceiver_node.launch)

## Target
Master 

## Development Branch
gui_comm

## Purpose
Converts various ROS Topics to UDP Messages:
* icarus_rover_v2::diagnostic --> UDP (DIAGNOSTIC_ID: 0xAB12)
* icarus_rover_v2::device --> UDP (DEVICE_ID: 0xAB13)

## Development History
1-Aug-2016
Started working on encoding/decoding messages automatically based off message specification (xml).

22-July-2016
Created program.