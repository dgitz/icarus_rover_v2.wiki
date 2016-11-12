# GPIO NODE
## Package Info
No additional info required in package.xml file.

## Build Info
> add_library(gpio_node_process src/Board/gpio_node_process.cpp)

> add_library(logger util/logger.cpp)

> add_library(resourcemonitor util/resourcemonitor.cpp)

> add_executable(gpio_node src/Board/gpio_node.cpp)

> target_link_libraries(gpio_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} gpio_node_process logger serialmessage resourcemonitor)

## Sample Launch File
[Launch File](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/gpio_node.launch)

## Target
* Control Module

## Development Branch
gpio_board

## Purpose
* Communicates with GPIO Board

  The Communication between the ControlModule and the GPIO Board is handled by a Serial Protocol.  The Serial Protocol uses a simple XOR checksum at the end of each message to determine if a packet was transmitted/received incorrectly.  The vast majority of packets are received correctly, one test that ran for 9 hours had 6.19 million messages transmitted/received, with a 99.9996% received correct rate.

## Theory of Operation
1. When the Node starts, it waits for the master node on its device to publish the icarus_rover_v2::device topic.  
1. When the device topic is first received, it loads the information present and configures the following ports that the Device.xml file dictates:
  * DIO_PortA
  * DIO_PortB
  * ANA_PortA
  * ANA_PortB
1. The Node then sends this port configuration to the GPIO Board.
1. When the Node is finished configuring the GPIO Board it sends a Start command to begin streaming data back.
1. When the Node receives data on the following channels it will publish ROS Topics (with type icarus_rover_v2::pin):
  * DigitalInput (IN DEVELOPMENT)
  * AnalogInput
  * ForceSensorInput
  * UltrasonicSensorInput (NOT CURRENTLY SUPPORTED)
  * EncoderInput (NOT CURRENTLY SUPPORTED)
1. The Node will also subscribe to the following channels:
  * DigitalOutput
  * PWMOutput

## Development History
11-Nov-2016 DPG
Added support for publishing AnalogInput/ForceInput Topcs from GPIO Board Analog Inputs.

28-July-2016 DPG
Created initial program.  Figured out build options.