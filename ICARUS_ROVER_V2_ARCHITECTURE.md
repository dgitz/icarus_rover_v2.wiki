# Manager
Each Module will run a task <HOSTNAME>_manager that is responsible for;
* Reading the DeviceFile.xml
* Publishing Diagnostics messages concerning the CPU/RAM usage of the Module.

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
   