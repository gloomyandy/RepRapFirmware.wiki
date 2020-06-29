## Sensorless Homing and Stall Detection

Sensorless homing and stall detection is now functional for the TMC2209's. This is supported on the following boards.
*SKR 1.3
*SKR 1.4
*MKS SGen L

Getting stall detection working can be tricky and sensorless homing will almost certainly require some tuning.  
**One thing to note is that the TMC2209 only supports stall detection when using Stealthchop mode so take care to make sure that is enabled and that the stealthchop/spreadcycle threshold is not set to too low a speed.**  
As always the Duet help pages provide a lot of information that may also be of [help](https://duet3d.dozuki.com/Wiki/Stall_detection_and_sensorless_homing).

### board.txt Changes

To use the new TMC2209 features requires an addition to the board.txt file (to specify the pins used for the DIAG signals from the drivers) and obviously requires that the DIAG pins are routed to those pins (either directly by the board or via jumper wires).  

`stepper.TmcDiagPins = {(pin 0), (pin 1), ...}`
where (pin 0) is the DIAG pin for drive 0. By default no pins are defined and if you do not want to use stall detection for a drive set the pin to NoPin. 

### Config.g Changes

The only modification required in config.g is to add the following to each M569 command where sensorless homing is to be used.
`D3 V40`
D3 sets the driver into stealthchop mode. V40 sets the speed at which the driver switches over to spreadcycle. 

### Homing file changes

This is where the main setup of sensorless homing takes place.  

Example files can be found below
*[cartesian](https://drive.google.com/drive/folders/1WnLpNlcJDQvxbuI_45OOlouHLRHWYFNu)
*[corexy](https://drive.google.com/file/d/13wBrTU-znwl0BmK4Yl2o9nwEww_Cc6zg/view?usp=sharing)

The S, H and R values will probably need tweaking for your system.  
H is typically 200 for 1.8 degree motors and 400 for 0.9 degree motors.
S is the stall detection threshold which should be between -64 and +64.  
R is the action to take on detecting a stall. 0 = no action (default), 1 = just report it, 2 = pause print, 3 = pause print, execute /sys/rehome/.g, and resume print