# ControlModule

The ICARUS System is controlled by multiple _ControlModules_.
The ControlModule is based on a [Raspberry Pi 2 Model B](http://www.makershed.com/products/raspberry-pi-2).  The ControlModule communicates over Ethernet to other ControlModules and ComputeModules.  

The purpose of the ControlModule is to communicate and direct the ArduinoBoards that are connected to it, which are the primary source of all Input/Output for the Robot.  More information about the ArduinoBoards used can be found here: [link](https://github.com/dgitz/arduino_board/wiki)  Additionally standard Raspberry Pi Hats/Capes may be connected to the ControlModule as well.



## Requirements

* 4 USB Ports
* Ethernet Port

As the ControlModules are the primary connection to all I/O on the Robot, here are the current I/O requirements.  These Requirements are still under development and are subject to change.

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

