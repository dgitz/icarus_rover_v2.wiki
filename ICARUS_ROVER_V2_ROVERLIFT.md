# Lift System

The Lift System is comprised of the following components:

* An IMU that computes the Rover's Orientation.
* A Height Sensor (Ultrasonic) that measures the Rover's height above ground.
* 4 Lift Assemblies that each include a Lift Motor, a Lift Servo, a Lift Sensor Pad, Lift Position Sensor and 2 Lift Position Switches.

To determine how to move each of the Lift Motor's and Lift Servo's, the following is preformed:

1. A ros::tf for the current Rover Orientation is computed.
1. A ros::tf for the target Rover Orientation is computed.
1. A ros::tf for each Lift Motor Reference is computed.
1. A ros::tf for each Lift Pad is computed.

Lift LED State:
* Green: Lift going up.
* Blue: Lift going down.
* Red: Error state.

# Ideas
1. Measure deflection of suspension, calibrate on power-up, or when Gripper is holding something.
1. Measure if deflection amount != calibration on all wheels
1. Lift system should keep Rover level while going up/down stairs
1. Lift system should be anti-backdrive.
1. Use Gear & Rack system
1. Use a Servo w/ Wedge to rotate Lift Leg
1. Have rubber pad on foot w/ force sensor
1. Use 1 motor for Front and Back.  
1. Design for stall at low-voltage for 1/2 Robot Weight.  Have thermal sensor on motor that monitors temperature and turns cooling fan on/off.

# Suggested Components
1. Robot Shop 50kg Micro Load Cell
1. Robot Shop Pololu 12V Geared Motor w/ Encoder RB-Pol-124
