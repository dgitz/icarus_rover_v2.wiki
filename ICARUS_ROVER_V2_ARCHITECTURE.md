# Manager
Each Module will run a task <HOSTNAME>_manager that is responsible for;
* Reading the DeviceFile.xml
* Publishing Diagnostics messages concerning the CPU/RAM usage of the Module.

# Device File
The DeviceFile.xml is a document describing all the devices on the Robot.  A device is defined as a piece of hardware.

The DeviceFile.xml has the following required tags:
* DeviceName: The name of the Device.  If the Device has a host name defined, the DeviceName should be the host name.  The DeviceName should be unique for all devices.
* DeviceType: What kind of Device this is.  The following types are defined:
   * ControlModule: A Raspberry PI that is capable of running ROS Indigo and communicating over IP.
   * GPIOBoard: A FAST Robotics GPIO Board.  This Device requires a ControlModule as a parent. 
   * ComputeModule:
   * Joystick: 
* ParentDevice: What device this device is connected to.  
* Architecture: The Processor's architecture.
* BoardCount: How many boards are attached to this device.

The following tags are optional:
* PrimaryIP: The device's primary IP address.  This should not be a dns name, but an actual IP address.
* PrimaryPort: The device's primary IP port.  If this doesn't matter set to -1.

# Firmware
Each Node will publish a /firmware topic with Major Release, Minor Release, Build Number and date of build.


# Comments
1. Use "core" set of topics that would be accessed by other nodes
   * Gripper1/pose
   * Gripper1/health
   * Gripper1/joint1/pose
   * ...
   * Gripper1/core/command: Used to command gripper to do something and/or perform an action.
1. Have a personality, i.e. moods:
   * Perform actions based on highest mood (or combination)
   * Could be like: 
     * Happiness = 0.9, Confusion = 0.05, Sadness = 0.3, etc.
   