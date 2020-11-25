# Connecting a PanelDue

It is possible to connect a PanelDue to any of the boards with a TFT header (either 4 pin or 5 pin).

To do so, 4 pins of the 5 pin TFT header are to be used. 
Pinouts of both boards have been included below.

## SKR v1.3 pinout

Use pins +5V, GND, TX0 and RX0. These should be connected to +5V, GND, TX and RX on the PanelDue, making sure that TX and RX are swapped.

![alt text](https://i.ibb.co/3C1H3KZ/skrv1-3.png)

## SKR v1.4 pinout

Use pins NPWR, GND, TX0 and RX0. These should be connected to +5V, GND, TX and RX on the PanelDue, making sure that TX and RX are swapped.
Also make sure that the jumper on the NPWR header is between NPWR and +5V.

![image](https://i.ibb.co/smwBGKF/skr-1-4.png)

## BTT GTR

Add the following to the board.txt file.  
```
serial.aux.rxTxPins = {PD_9, PD_8}
```  

# Connecting a TFT24, TFT28, TFT32 or TFT35

There are two options about how to connect a TFT display.

## Option 1

Use the original firmware on the screen.  
In the config file for the screen, change the baudrate to 57600.  
In the config.g file for RRF, add the following.  
```
M575 P1 S3 B57600
```

## Option 2

User jimmymaddness has modified the firmware (originaly modified by bcmob [here](https://github.com/bcmob/BIGTREETECH-TouchScreenFirmware)) on the above screens to allow them to work with the RRF3.  
User thro42 has forked jimmymaddness's fork to also allow access to the macros. It is available [here](https://github.com/Thro42/BTT-SOVOL-TouchScreenFirmware-Duet).  

This would work with both the LPC version and original Duets (to be confirmed).

The firmware files can be found [here](https://github.com/JimmymaDdness/Mks-TouchScreenFirmware-Duet)

Connection to the board is the same as above and would use either the AUX1 port or TFT port on the screen depending on model.

The following code must now be added to get them to function.
```
M575 P1 S3 B57600
```

# Board.txt Configuration

Make sure you have the following  
```
serial.aux.rxTxPins = {0.3, 0.2}
```

*This cannot be used in conjunction with DWC based updating of the ESP firmware on the SKR v1.3*

# Connecting a flymaker 4.3" or 7" reprap screen.

![image](https://i.ibb.co/r2jNKS0/20201001-181455.jpg)  
Please note the pinout of 5v (connected to NC), TX, RX and 0v.  
The cable that is supplied is equipped with the correct connection for a duet board, so the plug will need changing to fit these boards. Remember to make sure that TX and RX are swapped.  
Make sure you have the following in your board.txt for an LPC based board.  
```
serial.aux.rxTxPins = {0.3, 0.2}
```  
Add the following for your config.g  
```
M575 P1 S0 B57600
```