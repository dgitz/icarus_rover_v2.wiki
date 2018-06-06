# Summary
The rover uses as its primary source of power a 3S LiPo battery when running.  It is also capable of using a standard ATX Power Supply for development purposes (no high current loads though, like the Drive motors).

The Power Subsystem consists of the following components:
 * 1 LiPo 3S 4Ah Battery
 * 1 6V Voltage Converters @ 15A Max Continuous Load
 * 2 5V Voltage Converters @ 2A Max Continuous Load
 * 5, 10 and 30A Circuit Breakers
 * Power distribution board with integrated LED's
 * Terminal Blocks

# Comments
* Use at least 2 LiPo batteries with a temporary supply (Super-Cap?) for switching between batteries.
* While one is charging, Rover would operate on the other.
* Have discharge protection on batteries
* Outputs that indicate battery voltage, current, capacity, activity status, etc.
* On-board LCD display with voltage status

# Overview
The Power Controller consists of 2 Boards, the Power Controller Board (PCB) and Power GPIO Board (PGB).


# Inspiration

# Suggested Components