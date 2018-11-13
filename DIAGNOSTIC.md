# Device Resources
 * Every Device that is capbale of running ROS Nodes will publish information containing the amount of RAM (MB) and CPU Used by the node to the topic nodename/resource

# Colors
Diagnostic Colors are specified in 2 groups: System Operation Colors (SOC) and Item Operation Colors (IOC)
## System Operation Colors (SOC)
SOC's are colors that can be fully controlled by the System, and the following color states are defined:
 * RED: An Error/Fatal State.  This indication means the system did not start correctly, lost comm completely, or crashed.
 * YELLOW: A Warn State:  This indication that the system is either booting, lost comm intermittently, or any other Warn Diagnostic state.
 * GREEN: A Running-Safe State:  This indication means that the System is fully operational and running, but is not Armed.
 * PURPLE: A Running-Unsafe RC State: This indication means that the System is fully operational and running and is Armed.  It also means that the system is under Remote Control.
 * BLUE: A Running-Unsafe Auto State: This indication means that the System is fully operational and running and is Armed.  It also means that the system is under Autonomous Control.

All devices that can support these color combinations and be actively controlled are required to follow this specification.

## Item Operation Colors (IOC)
Individual Devices that have their own color outputs but are not directly controlled by the application are defined here.  These are devices such as Motor Controllers, ControlModules, etc.

# Audio
## Noises

## Voice

# Diagnostic Definition
The ICARUS Rover Diagnostics are Messages defined by 6 Fields and an optional Message.

## Field 1: System

| Field 1 | Description |
| :------:|:-----------------------------------|
| 1| Rover|
| 2| Not Used, Reserved for Future Use: Additional Vehicle |
| 3| Not Used, Reserved for Future Use: Additional Vehicle |
| 4|Not Used, Reserved for Future Use: Additional Vehicle |
|5| Ground Station|
|6| Not Used, Reserved for Future Use: Additional Ground Station|
|7| Remote Control|
|8|  Not Used, Reserved for Future Use |
| 9|  Not Used, Reserved for Future Use|

## Field 2: SubSystem
| Field 1 | Field 2 | Description |
| :------:|:-------:|:-----------------------------------|
|X|0|Entire System|
|1|1| Robot Controller|
|1|2| Motion Controller|
|1|3|Sonic Controller|

## Field 3: Component
| Field 1 | Field 2 | Field 3| Description|
|:-------:|:-------:|:------:|:----------|
|X|X|0|Entire Subsystem|
|1|1|1|Diagnostic Node|
|1|1|2|Navigation Node|
|1|1|3|Motion Controller Node|
|1|1|4|Sonic Controller Node|
|1|1|5|Evolution Node|
|1|1|6|Targeting Node|
|1|1|7|Mapping Node|

## Field 4: Diagnostic_Type
| Field 4 | Description |
| :------:|:-----------------------------------|
|0|No Error|
|1|Electrical|
|2|Software|
|3|Communications|
|4|Sensors|
|5|Actuators|
|6|Data Storage|
|9|General Error|

## Field 5: Level
| Field 5| Description |
| :------:|:-----------------------------------|
|0|No Error|
|1|Debug|
|2|Information|
|3|Notice|
|4|Warning|
|5|Error|
|6|Fatal|

## Field 6: Diagnostic_Message
| Field 6| Description |
| :------:|:-----------------------------------|
|0|No Error, Normal Operation|
|1|Initializing|
|2|Initialization Error|
|3|General Error|
|4|Dropping Packets |
|5|Missing Heartbeats |
|6|Device not Present or Available|

## Optional Field: Description
For human readable.
