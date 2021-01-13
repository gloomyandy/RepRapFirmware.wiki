# Connecting Neopixels

The maximum number of supported neopixels is 60.  
Only RGB versions are supported, so no RGBW neopixels. 
An external power supply should be used when more than 8 are being used.  

Ensure that you have the pin correctly defined in your board.txt file. Here is an example.  
```
led.neopixelPin = {1.24}
```

For configuring them, use this [documentation](https://duet3d.dozuki.com/Wiki/Gcode#Section_M150_Set_LED_colours) for reference. 

## Notes

Do not try to update the neopixels during motion or a momentary pause in movement would be caused.  
It is ok to change their status at the start and end of a print.  
Don't be tempted to use daemon.g unless you are able to arrange it to take place at a layer change.  