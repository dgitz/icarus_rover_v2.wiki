# Control Module

The ICARUS System is controlled by multiple _Control Modules_.  Each Control Module consists of:
* Control Board
* GPIO Board

# Control Board

The Control Board is based on a [Raspberry Pi 2 Model B](http://www.makershed.com/products/raspberry-pi-2).  The Control Board communicates over Ethernet to other Control Boards.  

# GPIO Board

## Requirements
Note: These Requirements are still under development and are subject to change.

| I/O           | Drive Base | Power Controller | Lift Controller [1] | Arm Controller |
|---------------|:----------:|:----------------:|:---------------:|:--------------:|
|Analog Input   | 0          |        0         |      4          |        0       | 
|Analog Output  | 0          |        0         |      0          |        0       | 
|Digital Input  | 0          |        0         |      16         |        0       | 
|Digital Output | 4          |        0         |      8          |        0       | 
|GPIO           | 0          |        0         |      0          |        0       | 
|PWM Output     | 12         |        0         |      8          |        0       | 
|UART Ports     |    ?       |        ?         |      ?          |        ?       |
|I2C Ports      |    ?       |        ?         |      ?          |        ?       |
|SPI Ports      |    ?       |        ?         |      ?          |        ?       |


