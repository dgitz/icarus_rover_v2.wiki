# Overview
The Lift Controller consists of 2 Boards, the Lift Controller Board (LCB) and Lift GPIO Board (LGB).

# Lift Controller Board (LCB)
Requires:
* Ethernet Port
* Control Bus (to LGB)

# Lift GPIO Board (LGB)
Requires:
* 4 PWM Outputs for Lift Motor's
* 4 PWM Outputs for Lift Servo's
* 4x2 Digital Inputs for Lift Limit Switches
* 4x2 Digital Inputs for 4 Quadrature Encoders
* 4x2 Digital Outputs for Lift Status
* 4 Analog Inputs for Force Pads
* 2 Sensor Inputs for Sonar Sensors
* Control Bus (to LCB)

Total:
* 8 PWM Outputs
* 16 Digital Inputs
* 8 Digital Outputs
* 4 Analog Inputs
* Others...