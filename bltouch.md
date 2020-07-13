# Using a BLTouch

How to connect and configure for a bltouch

## Connecting a BLTouch

### SKR v1.3

![image](https://3dpblog.com/wp-content/uploads/2020/01/bltouch-wiring-1024x576.jpg)
Connect the BLTouch as in the image above.

Your config.g should be modified as below.
```
M558 P9 H6 F120 T8000 X0 Y0 Z1 C"^zstop"       ; disable Z probe but set dive height, probe speed and travel speed
M950 S0 C"servo0"                              ; Setup servo 0 as servo port on SKR
```

You will also need to set up your probe offset using [G31](https://duet3d.dozuki.com/Wiki/Gcode#Section_G31_Set_or_Report_Current_Probe_status) and your [mesh probing grid](https://duet3d.dozuki.com/Wiki/Gcode#Section_M557_Set_Z_probe_point_or_define_probing_grid)

### SKR v1.4

![image](https://3dpblog.com/wp-content/uploads/2020/01/bltouch-skr-v1.4-1024x576.jpg)
Connect the BLTouch as in the image above.

Your config.g should be modified as below.
```
M558 P9 H6 F120 T8000 X0 Y0 Z1 C"^probe"       ; disable Z probe but set dive height, probe speed and travel speed
M950 S0 C"servo0"                              ; Setup servo 0 as servo port on SKR
```

You will also need to set up your probe offset using [G31](https://duet3d.dozuki.com/Wiki/Gcode#Section_G31_Set_or_Report_Current_Probe_status) and your [mesh probing grid](https://duet3d.dozuki.com/Wiki/Gcode#Section_M557_Set_Z_probe_point_or_define_probing_grid)

### MKS SGen L v1.0

![image](https://i.ibb.co/tbZpFXn/MKSSGENLBLTOUCH.jpg)  
Connect the BLTouch as in the image above.

Your config.g should be modified as below.
```
M558 P9 H6 F120 T8000 X0 Y0 Z1 C"^zstop"       ; disable Z probe but set dive height, probe speed and travel speed
M950 S0 C"servo0"                              ; Setup servo 0 as servo port on SKR
```

You will also need to set up your probe offset using [G31](https://duet3d.dozuki.com/Wiki/Gcode#Section_G31_Set_or_Report_Current_Probe_status) and your [mesh probing grid](https://duet3d.dozuki.com/Wiki/Gcode#Section_M557_Set_Z_probe_point_or_define_probing_grid)

## Other files to modify

Create a file in your sys folder called
```
deployprobe.g
```
In it, you could paste the following code
```
M280 P0 S10
```

Create a file in your sys folder called
```
retractprobe.g
```
In it, you could paste the following code
```
M280 P0 S90
```

If you you want to use your probe as your z endstop, you need to modify your homeall.g/homedelta.g and homez.g

For homez.g, you will have need to have something similar to this. Please modify the co-ordinates required for the centre of your bed accordingly.
```
; ################# Home Z Preparation ################

G91 															; Relative mode
G1 H2 Z5 F5000													; Lower the bed
G90																; Back to absolute positioning
G1 X0 Y0 F10000 		 										; Move to the center of the bed. Adjust to the co-ordinates required for the centre of your bed

; ################# Home Z Preparation ################

M558 F250 				 										; Set the probing speed
G30					 											; Probe a single point
M558 F30 				 										; Set a slower probing speed
G30					 											; Probe a single point
```

The homeall.g should have something similar to the above or should call the homez.g file using
```
M98 P"homez.g"
```

## Testing Macros

You could create a number of macros to allow testing of your BLTouch

Create a file in your macros folder called
```
alarm release + pin
```
In it, you could paste the following code
```
M280 P0 S160 ; Alarm Release and Push-Pin UP
```

Create a file in your macros folder called
```
pin up
```
In it, you could paste the following code
```
M280 P0 S90 ; Send PWM channel 0 the s90 (angle) command
```

Create a file in your macros folder called
```
pin down
```
In it, you could paste the following code
```
M280 P0 S10 ; Send PWM channel 0 the S10 (angle) command
```

Create a file in your macros folder called
```
self-test
```
In it, you could paste the following code
```
M280 P0 S120 ; Send PWM channel 7 the S10 (angle) command
```