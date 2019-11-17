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


