# Using a BTT EXP-MOT V1.0 with PCR's Wifi/SBC Addon Board

BTT have released the BTT EXP-MOT V1.0 which allows 3 extra drivers to be added to their SKR range of boards.  
RRF requires use of some of the pins on EXP1 and EXP2 to allow DWC to be used either through wifi or an SBC.  
Useage of this addon board is only supported from 3.2 beta 1 onwards.
PCR's wifi adaptor boards (since 01/09/2020) have been shipped with a port to allow the BTT EXP-MOT V1.0 to used (with the addition ah an extra board) to add an additional 2 drivers in UART mode.  
![alt text](https://i.ibb.co/5hb2NHR/IMG-20200824-145438.jpg)  
Older PCR wifi adaptor boards require an extra board in between.  
![alt text](https://i.ibb.co/tKTFfLg/IMG-20200824-145309.jpg)  
An equivalent board has also been released for the SBC adaptor board.  
![alt text](https://i.ibb.co/c3Ztqv7/IMG-20200824-145407.jpg)  

## Connecting the boards

A single 10-pin IDC cable is required between the wifi/adaptor board and the board connected to the BTT EXP-MOT V1.0.  

## SKR 1.3 Board.txt configuration
The defining of the pins is not required on the latest unstable builds (after 3.2 beta 2).  

Please add the following lines to the board.txt.  
```
stepper.enablePins = { 2.1, 2.8, 0.21, 2.12, 0.10, 1.18, 1.23 }
stepper.stepPins = { 2.2, 0.19, 0.22, 2.13, 0.1, 1.21, 1.20 }
stepper.directionPins = { 2.6, 0.20, 2.11, 0.11, 1.14, 1.19, 1.22 }
stepper.TmcUartPins = { 1.10, 1.15, 1.10, 1.8, 1.1, 3.25, 3.26 }
```

Please edit the stepper.numSmartDrivers in the board.txt file to 7 (assuming you have 2208 or 2009 drivers in all other sockets).  
```
stepper.numSmartDrivers = 7
```

## SKR 1.4 Board.txt configuration
The defining of the pins is not required on the latest unstable builds (after 3.2 beta 2).  

Please add the following lines to the board.txt.  
```
stepper.enablePins = { 2.1, 2.8, 0.21, 2.12, 1.16, 1.18, 1.23 }
stepper.stepPins = { 2.2, 0.19, 0.22, 2.13, 1.15, 1.21, 1.20 }
stepper.directionPins = { 2.6, 0.20, 2.11, 0.11, 1.19, 1.22 }
stepper.TmcUartPins = { 1.10, 1.9, 1.8, 1.4, 1.1, 3.25, 3.26 }
```

Please edit the stepper.numSmartDrivers in the board.txt file to 7 (assuming you have 2208 or 2009 drivers in all other sockets).  
```
stepper.numSmartDrivers = 7
```

## Config.g Modification

The two added drivers would become driver 6 and driver 7.  
e.g.
```
M569 P6 S0
M569 P7 S0
```