# Summary
The Rover uses the following off-board communication protocols:
 * WiFi

The Rover uses the following on-board communication protocols:
 * SPI
 * I2C
 * Serial
 * Ethernet

## Off-board
### WiFi
WiFi is used to communicate between the Rover, the DriverStation and any optional Computers.  The WiFi protocol used is primarily UDP over Multicast.  This allows multiple external devices to tap into the Rover, and is an easily scalable network architecture when adding multiple Rovers.

## On-Board
### SPI

### I2C

### Serial

### Ethernet
All devices that are currently installed on the Rover that communicate over Ethernet are assumed to be capable of running ROS.  Therefore, the communication protocols used between these devices use the ROS comm stack, and use its basic features such as the publish/subscribe methodology, as well as the service methodology.

# References