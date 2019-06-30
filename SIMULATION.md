# Summary
[ROS Gazebo](http://wiki.ros.org/gazebo_ros_pkgs) will be used for all Simulation.

In Gazebo a Model of the Scout is loaded based on real-world dynamics and kinematics.  The Scout Model is controlled from either the DriverStation Joystick or a Script and outputs various sensor data based on the Real Scout.

# Overview
A simulated Scout Robot will be deployed in Gazebo.  The Simulated Scout will include the following:
 * Equivelant kinematics and constraints as the real Scout.
 * Inertial properties for actuators and body
 * Act as an equivelant Scout: Reads PWM Output Signals (ROS-->UDP) and other Actuator Outputs
 * Sets Target Simulated Actuator Outputs based on these commands
 * Transmits Simulated Sensor Data of Simulated Scout, such as Encoder, IMU, and others based on modeled Real Sensor profiles.
 * Also transmit current pose of Simulated Scout for debugging

This allows the following:
 * Development of Pose Tasks based on Simulated Sensor Data
 * Development of Control Algorithms (PID Tuning)   

# Operation
## Launch
To start simulation do the following:
`cd ~/catkin_ws`
`roslaunch icarus_sim simworld.launch`

## Usage
Use the Keyboard to drive the robot.  Current supported Commands:
* UP Arrow: Increase Throttle
* DOWN Arrow: Decrease Throttle
* LEFT Arrow: Decrease Steer
* RIGHT Arrow: Increase Steer
* ENTER Key: Set User Values to 0

# Configuration

## Update Model
1. Open Model in Autodesk Inventor
1. Export Model as .stl
1. Open in MeshLab
1. For Base Assembly:
  1. Rotate Z-Axis by 270 degrees
1. Export object as .dae
1. Overwrite object in models/scout/ with this new .dae

# Simulated Sensors
## Imus

## Encoders

## Ultrasonic sensors

## Bucket Angle Sensors

## Camera


# References
http://gazebosim.org/tutorials?tut=guided_i2

http://gazebosim.org/tutorials

http://sdformat.org/spec?ver=1.6&elem=sdf