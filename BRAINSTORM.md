# Features
* 360 Degree LIDAR
* Forward facing (on tilt/pan mount) Xtion 3D Camera
* Automatic Recharging
* Rear-facing Camera
* Ground hole sensors (3D Camera?)
* 2 Robot Arms on front w/ space for 3rd 
* 

# Website
http://hackaday.com/2016/04/15/weight-tracking-wise-cracking-iot-bathroom-scale/
http://hackaday.com/2015/12/27/iot-power-strip-lets-you-control-all-your-holiday-lights/
http://hackaday.com/2015/09/15/hackaday-prize-semifinalist-a-full-stack-iot-platform/
http://hackaday.com/2015/09/03/why-iot-will-fail-and-how-to-save-it/
http://hackaday.com/2015/06/02/iot-enabled-thomas-the-tank-engine/
http://hackaday.com/2016/04/29/connect-all-your-iot-through-your-pi-3/


# Positioning
## Comments
* Investigate "rtklib": [rtklib](http://www.rtklib.com/)

## Suggested Components
  1. Sparkfun Venus GPS w/ SMA Connector (WAAS Compatible)

# Drive Base
## Comments
  * 6 Wheeled
  * Articulated Steering
  * Front Wheel Ackermann Steering
  * Rear Wheel Ackermann Steering
  * Stair-climbing Wheels
  * Suspension
  * Use Gazebo Sim to design
  * Use EA to develop control algorithms

## Inspiration
  * Sparkfun Wild Thumper 6WD
  * Sparkfun T'Rex Tank Chassis
  * Actobotics Nomad 4WD Off-Road
  * Sparkfun Multi-Chassis
  * Sparkfun Shredder Chassis
  * RobotMarketplace Minds-i Super Rover Kit

## Suggested Components
  * RobotShop Slip Ring 22mm Flange
  * 

# Robot Arm
## Inspiration
## Suggested Components
  * Sparkfun uArm
  * Robot Arm: LynxMotion AL5DCU-KT

# Test-Stand
* Safety pins, grounded to Chassis
* Power-On Self-Test (POST)




# Comments
1. Use "core" set of topics that would be accessed by other nodes
   * Gripper1/pose
   * Gripper1/health
   * Gripper1/joint1/pose
   * ...
   * Gripper1/core/command: Used to command gripper to do something and/or perform an action.
1. Have a personality, i.e. moods:
   * Perform actions based on highest mood (or combination)
   * Could be like: 
     * Happiness = 0.9, Confusion = 0.05, Sadness = 0.3, etc.

# Other Suggested Components
1. Scanning LIDAR: Robotshop RPILIDAR RB-Rpk-01
1. Sparkfun Cable Carrier ROB-13207
1. Sparkfun Spider Controller
1. Sparkfun GoPro Hero3 Camera Mount ROB-12475
1. Sparkfun Microview
1. AndyMark Panel Mount Digital Volt Meter
1. Andymark 12Vdc-5Vdc Converter am-3068
1. Robotshop 8-Channel 5V Relay RB-lte-70
1. 

