The purpose of Diagnostics is to report the overall health of the System in a manner that is easily understood and that can point a User to the cause in case of an issue in the System.
This is done by defining key Colors, Sounds and other Indicators that give the health of the System.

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

# Sounds
## Noises

## Voice

# Other Indicators
## UI-DriverStation
## UI-DiagnosticsUI