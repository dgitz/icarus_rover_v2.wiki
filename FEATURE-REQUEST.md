# Overview

As GitHub Issues list does not support issue prioritization, the following process for Software Management will be used.
1. Any bugs will be submitted to the icarus_rover_v2 BUG list (some bugs will be archived).
2. Any actively worked User Stories will be submitted to the appropriate Repo Issues List.
3. Any User Stories not actively worked will be listed in this document, and prioritized here.  This list is repo-independent.

# Feature Request
## PRIORITIZED BACK LOG 
### Safety and Diagnostics

### Sensor
* Log IMU Temperature (PN: 110015)

## BACK LOG 
### Implement
* Analog sensor driver
* Bucket motor actuator driver
* Bucket Kinematics

### Calibration


### Configuration

### Fabrication
* Drive Base fabrication

### Pose
* IMU Calibration

### Safety and Diagnostics
* Remote EStop: [Sparkfun SAMD21 PRO RF](https://learn.sparkfun.com/tutorials/sparkfun-samd21-pro-rf-hookup-guide?_ga=2.42428770.652670281.1540806863-2080210690.1540806863&_gac=1.14353093.1540806863.CjwKCAjwvNXeBRAjEiwAjqYhFos3rHAWod5acpqdTc9DgcGEAWagfPK6QFF5ySHjwMOFbobQrCPIYBoCa-sQAvD_BwE) or _maybe_ [XBee Pro Series 1](https://www.sparkfun.com/products/8710)

* Support TestBench Mode
* Develop Power Monitoring/Reporting Functionality
* Task Monitoring/control
* Meet Diagnostic Spec: Sounds
* Monitor free storage space

### Architecture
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
* Add charts for RAM/CPU Usage
* Cross compile Raspberry Pi: https://github.com/HesselM/rpicross_notes
* Support Analog Input
* Support Sonar Input
* Build Server does a clean build each day.  See: https://answers.ros.org/question/188982/message-headers-wont-build-first/

### Infrastructure
* Data log snapshots, including:
  * RAM/CPU usage for each device
  * Collects output logs
  * Index files to strip data logs
  * Collects other log files as appropriate
* Task Logger writes to RAM instead of SD Card (and periodic flush).
* Data Logger generates zip of config files.
* Generate analysis scripts to check system stability (CPU,RAM,diagnostics,disk space,etc).
* Support live log level changing (see imu_node for example).

### Simulation
* Model real sensors, locations, etc in simulated model
* Publish simulated pose
* Implement Simulated Encoders
* Connect Driver Station to Gazebo with physics model 
* Model power/battery system
* Add Command Simulator: Drive Commands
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

### Sensors
* Stats on IMU Driver from log data
* Import IMU Calibration data into Simulated IMU's in Gazebo
* IMU Pitch,Roll,Yaw Mounting Angle Offset Computation



