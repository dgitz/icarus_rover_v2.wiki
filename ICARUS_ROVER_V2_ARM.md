# Rover Arm

The ICARUS Rover Arm will be at least a 4 (5?)-axis Arm capable of grabbing and manipulating a variety of objects.  The Arm will have a gripper that has a force sensor, as well as an Universal Tool Attachment point.  Different Tools will be placed next to the Rover's Payload Box.

# Arm Camera

Each Rover Arm will have a small Camera on its end-effector.  This camera can be used for manual control and automatic control.  It is currently unknown if the image recognition tasks for these cameras will be placed on the local Arm Controller or on the Sensor Computer.

# Universal Tool Attachment

Requirements:
* Self-aligning and accurate/precise position
* Strong grip
* Self-alignment an start w/ coarse position 

# Payload Box

* Has a motorized door on top for storage, and motorized dump box.

# Inspiration

# Comments
* Put force sensors on gripper
* Camera in Arm for obstacle detection

# Design Concept (v2)
![](https://dl.dropboxusercontent.com/u/23040168/ICARUS_Rover_v2/RobotArm/MEDIA/Arm_hires.png)
[Mechanical Drawings](https://dl.dropboxusercontent.com/u/23040168/ICARUS_Rover_v2/RobotArm/MECHANICAL/RobotArmConcept_v2.pdf)

# Simulation
V-Rep and the ROS Interface API are used to compute the current Joint states of the Arm, along with sensor data from the environment.
![](https://dl.dropboxusercontent.com/u/23040168/ICARUS_Rover_v2/RobotArm/MEDIA/Simulated_Arm.png)
This picture shows the simulation environment.  It also includes a simulated sonar sensor at the tip of the tool end, a simulated camera, a simulated spot light for the camera and a few objects in the environment.  This picture also shows the Remote Control GUI developed in Qt (works w/ Ubuntu and Android) and a ROS image_view of the simulated camera.

# Planning
The ROS package MoveIt is used for planning the path the Arm should take, given a start and end configuration.  A simple model of the Arm was constructed using the MoveIt Setup Assistant.
![](https://dl.dropboxusercontent.com/u/23040168/ICARUS_Rover_v2/RobotArm/MEDIA/Arm_Planning.png)

# Suggested Components
1. Camera: https://www.sparkfun.com/products/13873
1. Robot Arm: LynxMotion AL5DCU-KT
1. Sparkfun uArm
1. http://www.lynxmotion.com/p-1032-ssc-32u-usb-servo-controller.aspx