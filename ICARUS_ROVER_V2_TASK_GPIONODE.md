# GPIO NODE
## Package Info

## Build Info
> add_executable(gpio_node src/Board/gpio_node.cpp)

> target_link_libraries(gpio_node ${catkin_LIBRARIES} ${Boost_LIBRARIES} wiringPi logger serial)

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
1. When the Node is finished configuring the GPIO Board it sends a Start command to begin streaming data back.
1. When the Node receives data on the following channels it will publish ROS Topics (with type icarus_rover_v2::pin):
  * DigitalInput
  * AnalogInput
  * ForceSensorInput
  * UltrasonicSensorInput (NOT CURRENTLY SUPPORTED)
  * EncoderInput (NOT CURRENTLY SUPPORTED)
1. The Node will also subscribe to the following channels:
  * DigitalOutput
  * PWMOutput

## Development History
28-July-2016 DPG
Created initial program.  Figured out build options.