# Connecting a PanelDue to an SKR v1.3 and v1.4

It is possible to connect a PanelDue to an SKR board.

To do so, 4 pins of the 5 pin TFT header are to be used. 
Pinouts of both boards have been included below.

## SKR v1.3 pinout

Use pins +5V, GND, TX0 and RX0. These should be connected to +5V, GND, TX and RX on the PanelDue, making sure that TX and RX are swapped.

![alt text](https://i.ibb.co/3C1H3KZ/skrv1-3.png)

## SKR v1.4 pinout

Use pins NPWR, GND, TX0 and RX0. These should be connected to +5V, GND, TX and RX on the PanelDue, making sure that TX and RX are swapped.
Also make sure that the jumper on the NPWR header is between NPWR and +5V.

![image](https://i.ibb.co/smwBGKF/skr-1-4.png)

# Connecting a TFT24, TFT28, TFT32 or TFT35

There are two options about how to connect a TFT display.

## Option 1

Use the original firmware on the screen.  
In the config file for the screen, change the baudrate to 57600.  
In the config.g file for RRF, modify the M575 to change S1 to S3. If that line is not in your config.g file, see below.  

## Option 2

User bcmob has modified the firmware on the above boards to allow them to work with the RRF3.

This would work with both the LPC version and original Duets (to be confirmed).

The firmware files can be found [here](https://github.com/bcmob/BIGTREETECH-TouchScreenFirmware/tree/master/Copy%20to%20SD%20Card%20root%20directory%20to%20update%20-%20Unified%20Menu%20Material%20theme)

Connection to the board is the same as above and would use either the AUX1 port or TFT port on the screen depending on model.

# Firmware Configuration (RRF3.01-RC12 Onwards)

The functionality in the firmware has been modified for PanelDue's

The following code must now be added to get them to function.

```
M575 P1 S1 B57600
```

# Board.txt Configuration

Make sure you have the following  
```
serial.aux.rxTxPins = {0.3, 0.2}
```

*This cannot be used in conjunction with DWC based updating of the ESP firmware on the SKR v1.3*