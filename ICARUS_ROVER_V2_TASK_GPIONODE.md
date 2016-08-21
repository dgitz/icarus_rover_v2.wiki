# GPIO NODE
## Package Info
* wiringPi (build/run)

## Build Info
> add_executable(gpio_node src/Board/gpio_node.cpp)

> target_link_libraries(gpio_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} wiringPi logger)

## Sample Launch File

## Target
* Control Module

## Development Branch
gpio_board

## Purpose
* Communicates with GPIO Board

## Theory of Operation
1. When the Node starts, it waits for the master node on its device to publish the icarus_rover_v2::device topic.  
1. When the device topic is first received, it loads the information present and configures the following ports that the Device.xml file dictates:
  * DIO_PortA
  * DIO_PortB
  * ANA_PortA
  * ANA_PortB
1. The Node then sends this port configuration to the GPIO Board.
1. When the GPIO Board is finished 


## Development History
28-July-2016 DPG
Created initial program.  Figured out build options.