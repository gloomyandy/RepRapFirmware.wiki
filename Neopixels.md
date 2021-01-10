# Connecting Neopixels

The maximum number of supported neopixels is 60.  
Only RGB versions are supported, so no RGBW neopixels. 
An external power supply should be used when more than 10 are being used.  

For configuring them, use this [documentation](https://duet3d.dozuki.com/Wiki/Gcode#Section_M150_Set_LED_colours) for reference. 

## Notes

Do not try to update the neopixels during motion or a momentary pause in movement would be caused.  
It is ok to change their status at the start and end of a print.  
Don't be tempted to use daemon.g unless you are able to arrange it to take place at a layer change.  