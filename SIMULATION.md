# Summary
[ROS Gazebo](http://wiki.ros.org/gazebo_ros_pkgs) will be used for all Simulation.

In Gazebo a Model of the Scout is loaded based on real-world dynamics and kinematics.  The Scout Model is controlled from either the DriverStation Joystick or a Script and outputs various sensor data based on the Real Scout.

# Operation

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