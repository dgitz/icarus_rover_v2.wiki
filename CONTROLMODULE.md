# Summary

The ICARUS System is controlled by multiple _ControlModules_.
The ControlModule is based on a [Raspberry Pi 2 Model B](http://www.makershed.com/products/raspberry-pi-2).  The ControlModule communicates over Ethernet to other ControlModules and ComputeModules.  

![](https://www.dropbox.com/s/ofhj908ab59l7vs/100003.jpg?raw=1)

The purpose of the ControlModule is to communicate and direct lowr level functions on the ICARUS System.  This includes, but is not limited to, the following:
 * Run ROS Nodes
 * Data Acquisition for Pi Camera
 * Direct ArduinoBoards
 * Interface with any Sensors that support the following: I2C, SPI, Serial
 * Control Actuators

A ControlModule will likely be equipped with various Raspberry Pi Hats, to allow this functionality.

The purpose of the ControlModule is NOT to do the following:
 * Perform resource intensive computation, such as image processing, LIDAR processing, AI learning, etc.

# Boot 
Control Modules run ~/scripts/rover_boot after the network interfaces come up.

## Boot Sequence
1. Normal Linux boot
2. After Network Interfaces come up run ~/scripts/rover_boot
  1. Turn Power LED (RED) Off
  2. Create Boot Log File @ /home/robot/logs/
  3. Ping ROS_MASTER.  
  4. If Ping is successful turn Power LED (RED) On
  5. If Ping is not successful exit.

# ToDo
 * Figure out Cross-Compilation for desktop Environment
 
# References
http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id

