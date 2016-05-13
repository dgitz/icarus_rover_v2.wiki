This page provides instructions for using various aspects of the software environment.

# Timing
## Sync
## PPS


## Timed Loops

# Resources Used

# Logging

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