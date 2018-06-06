# Summary
The Sensor Array consists of the following:
 * Sonar distance sensors x4 (2 Front, 2 Rear)
 * Raspberry Pi Camera on a Pan/Tilt platform
 * Adafruit Microphone (3421) x2
 * Sparkfun 9DOF IMU (SEN-1400) x2
 * Asus Xtion Camera (Proposed)
 * LIDAR (Proposed)

## Image Recognition

Use Cascade Neural Network:
1. Lines (position)
1. Shapes
1. Description (colors)
1. Objects and Position

Train NN's in Matlab, generate XML files.  Generate checksum by summing weights, for file integrity checking.

# Inspiration

# Suggested Components
1. Scanning LIDAR: Robotshop RPILIDAR RB-Rpk-01
1. https://www.pololu.com/product/2741/resources

# Sensor Systems

## LIDAR
* Pitch/Roll mount
* LIDAR Array will probably end up being near top of Vehicle.  Need to design super-structure to prevent damage if a roll-over occurs, but impact LIDAR scanning as little as possible.
* Put LIDAR on pitch/roll mount (is this necessary?)
* 360 Degree LIDAR
* Sense obstructions/holes in Ground
* 

## Positioning & Orientation

## Front Camera/Depth Sensor
 * Pitch/Pan mount

# References
http://robertcastle.com/2014/02/installing-opencv-on-a-raspberry-pi/
http://docs.opencv.org/2.4/doc/tutorials/features2d/feature_flann_matcher/feature_flann_matcher.html
http://wiki.ros.org/gspeech
https://cloud.google.com/speech/
http://cmusphinx.sourceforge.net/wiki/tutorialconcepts
