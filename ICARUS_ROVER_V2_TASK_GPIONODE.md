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

* Reads Sensors on GPIO Board
  There are several different types of Sensors currently supported by the GPIO Board.  These are listed below.

## Supported Sensors
### Digital Input
Any pin configured as a Digital Input in the DeviceFile.xml will be converted to a ROS topic of type: icarus_rover_v2::pin with name: <device>/DigitalInput, and the value in the pin message will be the value corresponding to the GPIO Board pin state, true or false.
### Analog Input
1. The appropriate Jumper on the GPIO Board must be set to Analog Input mode.
Any pin configured as an Analog Input in the DeviceFile.xml will be converted to a ROS topic of type: icarus_rover_v2::pin with name: <device>/AnalogInput, and the value in the pin message will be the value corresponding to the GPIO Board pin state, converted by an onboard ADC with a resolution of 12 bits.

### Force Sensor Input
The Force Sensor Input is somewhat more complex.  There are several configuration options that must be set before this mode can be used.

1. The appropriate Jumper on the GPIO Board must be set to Force Sensor mode.  This will place the output of the Force Sensor through a voltage divider that will then be converted to a voltage suitable for the onboard ADC.
1. In the DeviceFile.xml, the tag ConnectedDevice must be entered into each pin that is desired to be used as a Force Sensor.  The device in this tag must have a separate entry in the DeviceFile.xml with its name, type and parent.  Additionally the SensorCount for this module must be set as well.
1. A Specification File must be created for every unique sensor.  An example of this file can be located here: [ForceSensor example specification](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/sensors/ForceSensor/ForceSensor1.csv)
This file is further defined at: [Sensor Specification](https://github.com/dgitz/eROS/wiki/SENSOR_SPECIFICATION)
1. The launch file for this node must be told where the Sensor Specification Folder exists.  Below this folder the node will look for subfolders with the appropriate SensorType and the corresponding Sensor specification file.
1. The launch file for this node should also include whether or not to extrapolate sensor values.  If this is set to false, the node will limit the output pin value to within the constraints set by the minimum and max values of the Sensor Specification file.

Any pin configured as an Force Sensor Input in the DeviceFile.xml will be converted to a ROS topic of type: icarus_rover_v2::pin with name: <device>/ForceSensorInput, and the value in the pin message will be the value corresponding to the connected force sensor, in grams.

## Theory of Operation
1. When the Node starts, it waits for the master node on its device to publish the icarus_rover_v2::device topic.  
1. When the device topic is first received, it loads the information present and configures the following ports that the Device.xml file dictates:
  * DIO_PortA
  * DIO_PortB
  * ANA_PortA
  * ANA_PortB
1. The Node also waits for device messages for its connected Sensors and configures appropriately, as defined above.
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
13-Nov-2016 DPG
Added support for converting ForceSensorInput.

11-Nov-2016 DPG
Added support for publishing AnalogInput/ForceSensorInput Topcs from GPIO Board Analog Inputs.

28-July-2016 DPG
Created initial program.  Figured out build options.