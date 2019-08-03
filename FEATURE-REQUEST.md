# Overview

As GitHub Issues list does not support issue prioritization, the following process for Software Management will be used.
1. Any bugs will be submitted to the icarus_rover_v2 BUG list (some bugs will be archived).
2. Any actively worked User Stories will be submitted to the appropriate Repo Issues List.
3. Any User Stories not actively worked will be listed in this document, and prioritized here.  This list is repo-independent.

# Feature Request
## PRIORITIZED BACK LOG 
### Implement
* Motor protection circuit?  Auto-shutdown (no SW) based on position sensor feedback.
### Documentation
* Update config strategy
* Update command strategy

## BACK LOG 
### Implement
* Analog sensor driver
* Bucket motor actuator driver
* Bucket Kinematics

### Calibration
* IMU Magnetometer Calibration
* IMU Mounting Angle Offset Calibration

### Configuration

### Fabrication
* Drive Base fabrication

### Pose
* IMU Calibration

### Safety and Diagnostics
* Remote EStop: [Sparkfun SAMD21 PRO RF](https://learn.sparkfun.com/tutorials/sparkfun-samd21-pro-rf-hookup-guide?_ga=2.42428770.652670281.1540806863-2080210690.1540806863&_gac=1.14353093.1540806863.CjwKCAjwvNXeBRAjEiwAjqYhFos3rHAWod5acpqdTc9DgcGEAWagfPK6QFF5ySHjwMOFbobQrCPIYBoCa-sQAvD_BwE) or _maybe_ [XBee Pro Series 1](https://www.sparkfun.com/products/8710)

* Support TestBench Mode
* Develop Power Monitoring/Reporting Functionality
* Meet Diagnostic Spec: Sounds
* Monitor free storage space

### Infrastructure
* Update template node to have examples of different implementation features from other nodes.
* Enable system watchdog
* Enable system monitor web server/client
* Task Logger writes to RAM instead of SD Card (and periodic flush).
* Generate analysis scripts to check system stability (CPU,RAM,diagnostics,disk space,etc).
* Add charts for RAM/CPU Usage
* Support live log level changing (see imu_node for example). (Change: ROVERCOMMAND_SETDEBUGLEVEL to ROVERCOMMAND_SETLOGLEVEL)
* Launch nodes from different packages
* 2-way Sync config files based on timestamp modified
* Fast Boot
* Update launch files from DeviceFile
* Unit Test Nodes
* Support Task Types: Hardware,Computation,etc.
* Have stopSystem and launchSystem in GUI
* Sync in Parallel
* Support many capabilities of a Device
* Be able to input a formatted c string to log
* Report Active Scenario in UI
* Ping Devices from UI
* Cross compile Raspberry Pi: 
    * https://github.com/HesselM/rpicross_notes
    * https://medium.com/@tahsincankose/cross-compiling-ros-project-for-arm-263642b405ac
* Support Analog Input
* Support Sonar Input
* Build Server does a clean build each day.  See: https://answers.ros.org/question/188982/message-headers-wont-build-first/
* Task Monitor should report device info (CPU usage, RAM, disk usage, etc) and should probably be renamed to System Monitor
* Launch auxilliary tasks from node config file (command line processes). Should also be capable of reporting process statisics (if it's running, usage info, etc) in ROS format to system monitor node.
* System monitor node can stop/restart other nodes
* Enable heartbeat led
* Enable vnc server/client
* Trigger snapshot from UI
* Add camera image and camera video capture to snapshot
* Poll interface instead of callback?
* Better database/PN support

### Simulation
* Connect Driver Station to Gazebo with physics model 
* Add Camera Assembly + Camera Sensor
* Implement Bucket Control

### Controls
* PID Tuning in GUI
* Support Control Groups

### AI
* Find center of target in image
* Target Locator
* Put image processing stuff into vision helper class
* Support Text To Speech

### Config Web UI
* Create WebServer
* Diagnostics UI in Web Page
* Read xml config files and show status of devices in diagnostics page
* Update/modify xml config files from config page and sync to all appropriate devices




