# Overview

The Lift System is comprised of the following components:

* An IMU that computes the Rover's Orientation.
* A Height Sensor (Ultrasonic) that measures the Rover's height above ground.
* 4 Lift Assemblies that each include a Lift Motor, a Lift Servo, a Lift Sensor Pad, Lift Position Sensor and 2 Lift Position Switches.

To determine how to move each of the Lift Motor's and Lift Servo's, the following is preformed:
1. A ros::tf for the current Rover Orientation is computed.
1. A ros::tf for the target Rover Orientation is computed.
1. A ros::tf for each Lift Motor Reference is computed.
1. A ros::tf for each Lift Pad is computed.