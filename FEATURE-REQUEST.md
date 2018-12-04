# Overview

As GitHub Issues list does not support issue prioritization, the following process for Software Management will be used.
1. Any bugs will be submitted to the appropriate Repo Issues List.
2. Any actively worked User Stories will be submitted to the appropriate Repo Issues List.
3. Any User Stories not actively worked will be listed in this document, and prioritized here.  This list is repo-independent.

# Feature Request
## PRIORITIZED BACK LOG 
1. Meet Diagnostic Spec: Transmission/Logging Rates
1. Meet Diagnostic Spec: Colors
1. Pin Input/Output should be individually published
## BACK LOG 
### Implement
* Analog sensor driver
* Bucket motor actuator driver
* Bucket Kinematics

### Configuration


### Pose
* IMU Reset and Diagnostics
* Update IMU code to rotate acc data by mounting angle offsets
* Update Pose Node to combine multiple IMU Streams
* Update IMU code to use optional filtering.
* Develop Pose
* Support IMUs: (PN?)
  * Master Node arbitrates SPI/I2C connection, IMU should auto launch

### Safety and Diagnostics
* Remote EStop: [Sparkfun SAMD21 PRO RF](https://learn.sparkfun.com/tutorials/sparkfun-samd21-pro-rf-hookup-guide?_ga=2.42428770.652670281.1540806863-2080210690.1540806863&_gac=1.14353093.1540806863.CjwKCAjwvNXeBRAjEiwAjqYhFos3rHAWod5acpqdTc9DgcGEAWagfPK6QFF5ySHjwMOFbobQrCPIYBoCa-sQAvD_BwE) or _maybe_ [XBee Pro Series 1](https://www.sparkfun.com/products/8710)

* Diagnostic Improvements
  * Wait for LCD,Speaker
  * Define: LED's, LCD's,Speakers,buzzer,etc.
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
* Implement pps and NTP server architecture
* Have stopSystem and launchSystem in GUI
* Add process logging to get ram and cpu usage for each process on a device
* Sync in Parallel
* Support many capabilities of a Device
* Be able to input a formatted c string to log
* Report Active Scenario in UI
* Ping Devices from UI
* Add charts for RAM/CPU Usage
* Make CMakeLists file dependent only on architecture, not device (i.e. store in eROS repo)
* Resolve build warnings: arm-linux-gnueabihf/libconsole_bridge.so, may conflict with libboost_thread.so.1.55.0
* Cross compile Raspberry Pi: https://github.com/HesselM/rpicross_notes


### Simulation
* Scout Simulator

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




