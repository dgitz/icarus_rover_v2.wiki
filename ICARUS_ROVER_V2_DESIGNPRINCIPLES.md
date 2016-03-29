# Design Principles

This document details all design best-practices and standards for the ICARUS Rover V2.
# Software Testing
* Unit Testing: All Software programs (nodes) shall have associated extensive unit-testing, including:
  * Unit-Test node will publish sample messages for every topic that an Under-Test node subscribes to.
  * Unit-Test node will subscribe to all topics than an Under-Test node publishes.
  * Unit-Test node will examine all messages received from Under-Test node and determine validity of test.

# Units
* SI Units will be used wherever possible, including:
  * Distance: meter
  * Speed: meter/second
  * Acceleration: meter/second^2
  * Angle: Degrees

# Timing
All Compute Modules and Controller Modules should be time synchronized in ROS via chrony and a GPS Receiver.

# Pose
## Orientation
### Heading
The orientation of the Rover relative to True North. Whenever the term "Heading" is used, this equates to the standard Compass Heading Definition:
* North: 0/360 Degrees
* East: 90 Degrees
* South: 180 Degrees
* West: 270 Degrees

### Bearing
The orientation of the Rover relative to another reference direction.  This angle ranges from 0 to 359.9 Degrees.  For example, if the other reference direction is True North, the Bearing is equivalent to Heading.


## Position
### Global Frame ("/map")
* The x-axis and Easting are synonymous.
* The y-axis and Northing are synonomous.

# Non-Standardization

When conformance to these design principles is not feasible, their usage should be listed here.
## Task 1
### Topic 1
Reason:
