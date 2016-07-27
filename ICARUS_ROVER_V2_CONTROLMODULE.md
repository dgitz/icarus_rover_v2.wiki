# Control Module

The ICARUS System is controlled by multiple _Control Modules_.  Each Control Module consists of:
* Control Board
* GPIO Board

# Control Board

The Control Board is based on a [Raspberry Pi 2 Model B](http://www.makershed.com/products/raspberry-pi-2).  The Control Board communicates over Ethernet to other Control Boards.  

## Requirements

* 4 USB Ports
* Ethernet Port

# GPIO Board

For more info on the GPIO Board visit: [ICARUS GPIO Board Wiki](https://github.com/dgitz/icarus_gpio_board/wiki)
## References
http://www.robotshop.com/en/16-channel-servo-controller-hat-kit-raspberry-pi.html
http://www.robotshop.com/en/raspberry-pi-gpio-shield.html
https://www.sparkfun.com/products/11772
https://www.adafruit.com/products/2327
https://www.sparkfun.com/products/11773
https://www.adafruit.com/products/2711

## Requirements
Note: These Requirements are still under development and are subject to change.

| I/O                 | Drive Base | Power Controller | Lift Controller [1] | Arm Controller [2] |
|---------------------|:----------:|:----------------:|:-------------------:|:------------------:|
|Force Sensor Input   | 0          |        0         |      4              |        2           | 
|Analog Input         | 0          |        0         |      0              |        0           | 
|Analog Output        | 0          |        0         |      0              |        0           | 
|Digital Input        | 0          |        0         |      8              |        0           | 
|Quadrature Input     | 4          |        0         |      8              |        0           |
|Digital Output       | 4          |        0         |      8              |        0           | 
|GPIO                 | 0          |        0         |      0              |        0           | 
|PWM Output           | 12         |        0         |      8              |        6           | 
|UART Ports           |    ?       |        ?         |      ?              |        ?           |
|I2C Ports            |    ?       |        ?         |      ?              |        ?           |
|SPI Ports            |    ?       |        ?         |      ?              |        ?           |

[1] A GPIO Board with all this I/O is probably not feasible.  As such, the Lift Controller can be split into 2 Lift Controllers, or 2 GPIO Boards may be stacked onto 1 Lift Controller Board.

[2] There will eventually be 2 or more Arms on the ICARUS Rover.  Each one will be controlled by an Arm Controller.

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

# References
http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id

