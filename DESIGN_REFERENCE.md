# Code Standards
[Code Standards](https://www.dropbox.com/s/v8lcq53e2ob6ej5/CodingStandards.docx?dl=0)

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

# Variables/Enums
"0" values (including false) should rarely be used as a "good" condition, due to their being initialized by default to 0 in most applications.  If this implementation is required, it should be very clear.  For enums: 0 should be used as an UNDEFINED state.  For boolean values, where possible false values as a return should be an error state.  For integer values, where possible 0 values as a return should be an error state.

# Timing
All Compute Modules and Controller Modules should be time synchronized in ROS via chrony and a GPS Receiver.

# Pose
Reference: http://www.ros.org/reps/rep-0103.html

X: Easting

Y: Northing

Z: Elevation

x: Forwards

y: Left

z: Up

<a href="https://www.codecogs.com/eqnedit.php?latex=\varphi" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\varphi" title="\varphi" /></a>: Roll

<a href="https://www.codecogs.com/eqnedit.php?latex=\phi" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\phi" title="\phi" /></a>: Pitch

<a href="https://www.codecogs.com/eqnedit.php?latex=\theta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\theta" title="\theta" /></a>: Yaw

## Orientation
## Roll
Following the Right Hand Rule, positive Roll movements are to the Left.

## Pitch
Following the Right Hand Rule, positive Pitch movements are Down.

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


