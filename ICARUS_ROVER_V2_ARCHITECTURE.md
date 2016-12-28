# Architecture
Every Device on the robot is defined in the DeviceFile.xml file.  For information on this configuration, see: [Device Configuration](https://github.com/dgitz/eROS/wiki/DEVICE_CONFIGURATION)

Devices are connected to each other on a robot.  A Sample Architecture is depicted below:
![](https://github.com/dgitz/icarus_rover_v2/blob/ros_dev/media/Configuration/ComputingArchitecture.png)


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
   