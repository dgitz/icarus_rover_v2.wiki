# Summary

The Command System is responsible for telling the Rover what to do.  This includes:
* Launching the tasks on the Rover
* Power-On Calibration (POC)
* Power-On Self-Test (POST)
* Setting Target/Goal Points
* Running Diagnostics to make sure all Tasks are performing well.
* Establishing its Personality/Mood
* All higher-level AI functions
* Performing Remote Control as required
* Logging all relavant information
* Initializing its Webserver for Remote Access

# Scripting
The Robot is capable of reading script files and executing supported commands. The following supported commands are:
* STOP MOVEMENT
* ARM ROBOT
* DRIVE COMMAND

Each Script Command must be specified in the following format:
<COMMAND>,<START TIME>,<DURATION/COUNT>,OPTION 1, OPTION 2
* The <START TIME> field is when, in seconds, the robot should begin executing this command.
* The <DURATION/COUNT> field is used to determine how long to execute this command.  If this value is higher than 0, this command will be executed for this period of time.  If this value is less than 0, the command will be executed the rounded number of times specified.  And if this value is very close to 0 ( < abs(0.01) ) the command will be executed until the next command is started.
* <OPTION 1-N>:
  * DRIVE COMMAND: Option 1 = The Forward Velocity Throttle in Percentage, ranging from -100.0 to 100.0
                   Option 2 = The Rotate Z Axis Rate in Percentage, ranging from -100.0 to 100.0
  * Others: Not Supported

# ToDo
 * Power-On Calibration (POC)
 * Power-On Self-Test (POST)
 * Profiler
# Power-On Calibration (POC)

1. Drive-forwards: Calibrate Encoder w/ IMU X-Acceleration
1. Turn Left/right: Calibrate Encoder w/ Gyro Axis Yaw Rate
1. Laser: Calibrate w/ flip-up paddle
1. Camera Tracking/Video: Have on--board projector display bouncing ball.  3D Camera calibrates and tracks via Pan/Tilt mechanism.
 
# Power-On Self-Test (POST)

1. Perform 360 degree turn in place.

# Device Specification
The device.xml file (LINK?) describes all the devices on the Rover and how they are connected to each other. It also describes all GPIO pins on every device.

This device file also defines what POST functions a device/pin should perform.
# Comments
 * Health monitoring
   1. CPU Temperature
   1. CPU Usage
   1. RAM usage
   1. Running processes
   1. Linux/Kernel errors

# Logging

* Use Solid-State Drive for Logging

# Rover State Machine

* Easily expandable
* Automatic scenario testing

# Web Access

* Data gets pushed from ROS.
* Select Robots from Web Page, basic diagnostics.
* Map of environment (photo-realistic) w/ location of Robot.


# Personality/Mood
* Personality is relatively fixed, slow changing.
* Mood can be very dynamic.

|         Moods                |        Personalities         |
|:----------------------------:|:----------------------------:|
| Happy                        | Exploration                  |                      
| Confused                     | Helpful                      |
| Interested                   | Disposition (Happy/Sad)      |
| Understanding                | Focus                        |
| Sad                          | Cautious                     |


# Profiler

Each Task can be run in a "Profiler" mode that will fully load the Task with Publishers and Subscribers and will report CPU usage, RAM usage and network throughput.

# Launch

One launch file will launch all Tasks on all Devices.  To assign tasks to devices there are 5 assignment choices, and these assignment options are launched in the following order:

1. Safety: Any Tasks that are deemed Safety related are launched first.  These Tasks will only be launched to the Robot Controller Board.
1. Diagnostic: These Tasks are launched next.  These Tasks can be specified for a given Device.
1. All: These Tasks are launched next.  These Tasks are launched on every Device.
1. Device: These Tasks are launched next.  These Tasks are assigned a specific Device to run on.  This is normally required for Hardware constraints.
1. Balanced: These Tasks are launched last.  For these Tasks it does not matter what Device they are assigned and will be assigned based on CPU, RAM and network usage.

## References
* [Launch XML](http://wiki.ros.org/roslaunch/XML)
* [Launch Large Projects](http://wiki.ros.org/roslaunch/Tutorials/Roslaunch%20tips%20for%20larger%20projects)

# Diagnostics
There are 4 Levels of Diagnostic Scans:

1. Level 1
  * Cycle Time: 1 Second
  * Purpose: Serves as a general Heartbeat.  This is normally performed by each Task but can be initiated remotely.

1. Level 2 (Implemented on 1-Aug-2016)
  * Cycle Time: 10 Seconds
  * Purpose: Checks all variable states.  This is normally performed by each Task but can be initiated remotely.

1. Level 3
  * Cycle Time: 100 Seconds or at the request of the Central Diagnostics Task.
  * Purpose: 

1. Level 4
  * Cycle Time: N/A.  Runs only at the request of the Central Diagnostics Task
  * Purpose: Runs complete state machine testing.  

Each Task running on the Rover will publish Diagnostic Messages.  Additionally a Controller Diagnostics Task will run on each Controller Board that monitors CPU usage, RAM usage and network throughput.  A Central Diagnostics Task will run on the Robot Controller that monitors all Diagnostic messages.

# Manual Commands
``rostopic pub --once /command eros/command '{Command: <COMMANDCODE>,Option1: <OPTION1CODE>,Option2: <OPTION2CODE>,CommandText: <COMMANDTEXT>,Description: <DESCRIPTION>}'
``
## RUN DIAGNOSTIC
* COMMANDCODE: ROVERCOMMAND_RUNDIAGNOSTIC
* OPTION1: Diagnostic Level to run
* OPTION2: 
* COMMANDTEXT: 

## SNAPSHOT
* COMMANDCODE: ROVERCOMMAND_GENERATESNAPSHOT
* OPTION1: CLEAR SNAPSHOT,CREATE NEW SPAPSHOT
* OPTION2: MANUAL CREATION,AUTO CREATION
* COMMANDTEXT: JSON String that encodes the event that caused the snapshot creation

## LOG LEVEL
* COMMANDCODE: ROVERCOMMAND_SETLOGLEVEL
* OPTION1: See: Diagnoastic Component definition.  Any node name/base node name that matches this component will change log levels.
* OPTION2: Numeric level
* COMMANDTEXT: Node name to change (Optional).  Any node name/base node name that contains this data will change log levels.
