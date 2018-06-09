# Summary

# Overview
Every Device on the robot is defined in the DeviceFile.xml file.  For information on this configuration, see: [Device Configuration](https://github.com/dgitz/eROS/wiki/DEVICE_CONFIGURATION)

This document only covers that are specifically used for computing/control  These devices are connected to each other on a robot.  A Sample Architecture is depicted below:
![](https://github.com/dgitz/icarus_rover_v2/blob/ros_dev/media/Configuration/ComputingArchitecture.png)

The Rover's Architecture is designed to be as scalable as possible, to support a wide array of I/O and computing profiles.  The following Devices are used on the Rover to provide computation and control:

## Compute Modules
For more information on the Compute Modules, see: [link](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_COMPUTEMODULE)
In short, a Compute Module is a high-performance Linux-based SBC that uses ROS.  A ComputeModule can be used for resource-intensive tasks, such as image processing and deep learning, and/or used as a primary brain on the Rover.  All Nodes that run on a Compute Module will be in the same namespace as the Device's hostname.

Max Number: Limited to availability of network connection/space/power.

## Control Modules (Raspberry Pi)
For more information on the Control Modules, see: [link](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_CONTROLMODULE)
A ControlModule is a lower-level computer than a Compute Module.  It is used to control the Hats/Capes directly connected to it, communicate with the Arduino Boards that are connected to it and provide some low amount of computing power to perform lighter-weight image processing tasks.  All Nodes that run on a Control Module will be in the same namespace as the Device's hostname.

Max Number: Limited to availability of network connection/space/power.

## Raspberry Pi Hats/Capes
Officially there is a distinction between Hats and Capes, however these terms will be used interchangeably in this project and refer to any expansion board installed on top of a ControlModule.  These boards servo to provide convenient access to different GPIO options for the Rover.  At least 1 Terminal Block Hat/Cape should be used on each ControlModule.  It is assumed that they have no intelligence on their own, as these are COTS components with minimal modification available.

Max Number: 4 per ControlModule This is purely a physical requirement, nothing in software requires this limit.

## Arduino Boards
Arduino Boards are used solely to communicate and direct their corresponding Shields.  It is assumed that their inherent functionality is minimal.  Indeed, the goal of the ArduinoBoard is to act as transparently as possible, to allow a ROS device to control Outputs and read Inputs from their connected Shields. 

Max Number: 4 per ControlModule.  This is determined fro the USB availability on a ControlModule.  

## Arduino Shields
Arduino Shields are the lowest level of computation power.  At least 1 Terminal Block Shield should be used on each ArduinoBoard. It is assumed that they have no intelligence on their own, as these are COTS components with minimal modification available.

Max Number: 8 Shields per ArduinoBoard.  This is a physical and a software requirement, as the current software only supports 8 Shields.

# Device Requirements
* DeviceName: Every Device is required to have an unique DeviceName.  This Name must be unique across the entire Robot.  Assuming that the network traffic is segragated between different Rovers, if 2 identical Rovers are built then the same DeviceNames can be used on both.
* ID: Some Devices are required to have an ID, it is best to go ahead and define an ID for each Device.  ID 0 should not be used.  The uniqueness of the Device ID is a bit more complicated.  As such, here are the requirements for each Device Type ID:

## ComputeModule
The ComputeModule only requires an ID if it will directly connect to an Arduino Board.  If not, no ID will be assigned.

## ControlModule (Raspberry Pi)
Each ControlModule will require an ID.  This ID has the same uniqueness requirement as the DeviceName, i.e. every ControlModule must have a unique ID.

## Raspberry Pi Hats/Capes
Each Hat/Cape will have a pre-determined ID, primarily due to the common bus communication techniques used (I2C, SPI, etc).  Every Hat/Cape that is connected to a ControlModule must have a unique ID, however multiple Hats/Capes may have the same ID if they are connected to different ControlModules.  For the most part, these ID's originate via some form of physical configuration on the Shield, either by setting jumpers or other appropriate methods.  When a ControlModule boots up, it will attempt to scan for all Hats/Capes it is connected to and report these ID's.  These ID's must then be manually entered into the DeviceFile.xml for proper configuration, unless already entered.  

## Arduino Board
Each ArduinoBoard will require an ID.  This ID has the same uniqueness requirement as the DeviceName, i.e. every ArduinoBoard must have a unique ID.  As the ControlModule uses a scanning process to determine what USB device it should connect to for every Arduino Board, the ArduinoBoard ID must be pre-programmed, either via software or by grounding pins.

## Arduino Shields
Each Shield will have a pre-determined ID, primarily due to the common bus communication techniques used (I2C, SPI, etc).  Every Shield that is connected to an ArduinoBoard must have a unique ID, however multiple Shields may have the same ID if they are connected to different ArduinoBoards.  For the most part, these ID's originate via some form of physical configuration on the Shield, either by setting jumpers or other appropriate methods.  When an ArduinoBoard boots up, it will attempt to scan for all Shield's it is connected to and report these ID's.  These ID's must then be manually entered into the DeviceFile.xml for proper configuration, unless already entered.  

If a shield does not use a bus communication technique (i.e. directly uses the GPIO ports) a convenient ID should still be assigned.

Due to the nature of the Serial communication messages between the ControlModule and ArduinoBoards, a Shield ID 0 will be used to specify any I/O that are directly used on the ArduinoBoard (without connecting to an actual Arduino Shield).

   