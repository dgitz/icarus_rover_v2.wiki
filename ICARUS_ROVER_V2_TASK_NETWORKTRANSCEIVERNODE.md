# NETWORK TRANSCEIVER NODE
## Package Info
* No extra packages required.

## Build Info
> add_executable(network_transceiver_node src/Communication/network_transceiver_node.cpp)

> target_link_libraries(network_transceiver_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} logger)

## Sample Launch File
>  <node name="$(env ROS_HOSTNAME)_network_transceiver_node" pkg="icarus_rover_v2" type="network_transceiver_node"  output="screen">
        <param name="loop_rate"             value="500"/>
        <param name="verbosity_level"       value="DEBUG"/>
        <param name="require_pps_to_start"  value="false"/> 
        <param name="Multicast_Group"       value="239.255.43.21"/>
        <param name="Multicast_Port"        value="45454"/>
        <param name="Mode"                  value="Diagnostics_GUI"/>

## Target

## Development Branch

## Purpose

## Development History