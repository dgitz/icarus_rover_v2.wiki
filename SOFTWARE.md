# Summary
[Software Overview](https://www.dropbox.com/home/FASTRobotics/ProjectBinder/GeneralBinder/Tab6_SoftwareDesign)

The different embedded devices that are part of the Rover use different pieces of software:
 * ComputeModules: High performance device that runs ROS Codes.
 * ControlModules: Raspberry Pi's that run ROS Codes.
 * Boards: Arduino Boards that run software for the ICARUS Rover.  Software for the ArduinoBoards can be found here:
    * [arduino_board](https://github.com/dgitz/arduino_board)
    * [icarus_gpio_board](https://github.com/dgitz/icarus_gpio_board)

# Development
This page provides instructions for using various aspects of the software environment.

## Timing
### Sync
If the parameter "require_pps_to_start" is set to "true", the node will not run user code until it receives at least 1 pps input.
### PPS
Pulse Per Second.  The topic "/pps" is a 1 Hz signal that any node can listen to.  

### Timed Loops
 * Very Fast Loop: 1000 Hz
 * Fast Loop: 100 Hz
 * Medium Loop: 10 Hz
 * Slow Loop: 1 Hz
 * Very Slow Loop: 0.1 Hz

## Resources Used
Each node will report its PID, CPU Usage (in %) and RAM Usage (in MegaBytes).

## Logging

Instructions

1. Ensure the library definition for the logger is present in CMakeLists.txt

  `add_library(logger util/logger.cpp)`

1. Ensure the folder /tmp/output exists (this is where the log output files will go).
1. Add logger to the available library for a node:

  `target_link_libraries(<node_name> $(catkin_LIBRARIES} logger)`

1. Include "logger.h" in the node application.
1. Instantiate the logger in the node application:

  `Logger *logger = new Logger(ros::this_node::getName());`

1. Use one of the log_* functions for logging:

  `logger->log_debug("");`

  `logger->log_info("");`

  `logger->log_notice("");`

  `logger->log_warn("");`

  `logger->log_error("");`

  `logger->log_fatal("");`
# References