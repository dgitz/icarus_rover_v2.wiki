#OPERATION
## Arming/Disarming
Every Module (Control, Compute) is connected to an Arm Pin. One Module is required to drive the Arm Signal.  All other Modules will read this Arm Signal.  

This is controlled by the Pin Funtion: ArmCommandInput and ArmCommandOutput.  For more info see:

[Arming and Disarming](https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/DOCUMENTATION/Arm_Disarm.pdf)